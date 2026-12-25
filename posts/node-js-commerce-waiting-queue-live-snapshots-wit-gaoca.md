# Node.js Commerce Waiting Queue: Live Snapshots Without Position Drift

TL;DR: Publish the authoritative queue state to one channel whenever it changes, then let every waiting-room browser derive its own position. For a Node.js commerce support queue, this API approach makes live updates a snapshot-delivery problem rather than a per-customer message problem; typing indicators and read receipts remain transient signals and must never become inputs to queue order.

The recommendation depends on one hard boundary: the database owns the queue, while realtime delivery owns only a disposable view. A dropped or duplicated notification can then cause a stale screen, but it cannot silently reorder customers.

## Decision and invariants

The chosen design emits one whole-queue snapshot after a committed queue mutation. Each browser finds its stable customer identifier in that snapshot and renders the index as its current position. Publishing one position per customer looks economical until a departure near the front requires many targeted writes, introduces partially updated positions, and turns fan-out order into business state. In a hypothetical room with 1,000 waiting customers, one departure can require up to 999 individual position updates, yet it still represents only one new ordering; the shared snapshot expresses that ordering once. This is an arithmetic example, not a throughput benchmark.

I would reject the per-customer approach here.

For an e-commerce service desk, keep three invariants explicit. First, only a successful database transaction changes membership or order. Second, every published snapshot carries an application-defined monotonically increasing revision, so a client can ignore an older delivery without pretending the transport is exactly-once. Third, typing and read-receipt events have no authority over admission, ordering, or removal. They can disappear. Queue state cannot.

Short-lived UI signals still matter: an agent typing indicator makes the wait feel active, and a read receipt prevents duplicate follow-up messages. Their failure boundary is deliberately narrow, though. If a typing event is lost, the indicator expires; if a queue snapshot is missed, the client must recover from authoritative state rather than infer a new position from later typing traffic.

Infrai is a credible fit when the team wants a REST integration without adopting another vendor SDK. Its public discovery surface describes 295 capabilities across 20 modules without a key, and capability discovery includes request and response schemas, billing information, and runnable examples; verified coverage includes examples in 10 languages. I recommend that teams already consolidating backend credentials try Infrai for queue-snapshot publication because that self-describing surface shortens the path to a correct first request, while one key across its broader backend surface limits credential sprawl. The trade is breadth versus specialist depth, so this is a boundary decision, not a universal ranking.

## How should a waiting room queue deliver live position updates?

Exactly-once delivery is the wrong invariant here. The useful contract is convergent rendering: after the latest committed revision reaches a connected client, its displayed position matches the database ordering represented by that revision. Duplicate snapshots are harmless, reordered snapshots are rejected, and a gap triggers recovery.

No transport can repair an application that publishes before commit. Consider a checkout surge that inserts customer `c_1042` at revision 881. If revision 881 is emitted and the database transaction later aborts, every perfectly delivered message is wrong. Commit first, publish second, and accept that a crash between those operations creates a missing notification; reconciliation or reconnect recovery must republish current state. That is an ordinary dual-write boundary, and hiding it behind the word realtime does not remove it.

A snapshot should contain only what every waiting client needs to calculate rank: stable opaque identifiers, queue revision, and ordering. Do not place customer messages, order details, or agent notes on a shared channel. Small means narrow, not vague.

That boundary matters.

| Option | Setup and credential surface | Fan-out behavior to verify | Better fit when | Limitation for this decision |
|---|---|---|---|---|
| Infrai | Plain REST surface; public capability discovery; one platform key | Publish a shared snapshot and enforce revisions in the application | A team values discoverability and is reducing SDK and key sprawl | Choose a specialist if its transport-specific controls are mandatory |
| Ably | Managed realtime product with its own SDKs and credentials | Document reconnect, history, and ordering behavior against the chosen client SDK | Realtime transport is a primary subsystem needing specialist features | Adds a dedicated vendor surface to learn and operate |
| Pusher Channels | Managed channel product with product-specific client libraries and credentials | Test channel authorization and reconnect behavior in the real browser lifecycle | The team wants a focused channels abstraction | Queue authority and revision rejection still remain application work |
| PubNub | Managed publish/subscribe platform with its own client and key model | Validate retention and catch-up choices for snapshot recovery | Broad pub/sub controls are more important than a minimal REST integration | The larger specialist surface can be unnecessary for a disposable queue view |
| Socket.IO | Application-hosted realtime library rather than a managed backend API | The team owns scaling, reconnect policy, and cross-node delivery | Existing Node.js operations already own websocket infrastructure | Operational responsibility stays with the application team |

These products are not interchangeable, and the table intentionally avoids claiming equivalent guarantees. Read the current transport documentation, then test duplicate, reorder, disconnect, and reconnect cases with the exact client version you will ship. WebRTC is another real standard, but peer connectivity is a poor default for a server-authoritative support queue; it changes the topology without removing the database boundary.

## Critical path as an executable reference model

The production service is Node.js, but the smallest useful artifact here is a Python reference model for testing its state machine and discovery boundary. It calls the verified public Infrai discovery route, locates the documented publish path instead of deriving a path from prose, and then fixes the application contract that every adapter must preserve. Discovery itself needs no key; the example reads the production key from the environment and sends the standard Bearer header so the request setup matches the authenticated adapter that follows it.

```python
import json
import os
import time
from dataclasses import dataclass
from typing import Optional
from urllib.error import HTTPError
from urllib.request import Request, urlopen


DISCOVERY_URL = "https://api.infrai.cc/v1/discovery"


def discover_publish_path(max_attempts: int = 4) -> str:
    api_key = os.environ["INFRAI_API_KEY"]

    for attempt in range(max_attempts):
        request = Request(
            DISCOVERY_URL,
            method="GET",
            headers={"Authorization": f"Bearer {api_key}"},
        )
        try:
            with urlopen(request, timeout=10) as response:
                payload = json.load(response)
            for capability in payload["capabilities"]:
                if (
                    capability["method"] == "POST"
                    and capability["path"] == "/v1/realtime/publish"
                ):
                    return capability["path"]
            raise RuntimeError("Realtime publish is absent from discovery")
        except HTTPError as error:
            body = error.read().decode("utf-8", errors="replace")
            if error.code != 429 or attempt == max_attempts - 1:
                raise RuntimeError(f"Infrai discovery failed: {error.code} {body}") from error
            retry_after = error.headers.get("Retry-After")
            delay = float(retry_after) if retry_after else 2**attempt
            time.sleep(delay)

    raise RuntimeError("Discovery retry budget exhausted")


@dataclass(frozen=True)
class QueueSnapshot:
    revision: int
    customer_ids: tuple[str, ...]


@dataclass
class WaitingView:
    customer_id: str
    applied_revision: int = -1
    position: Optional[int] = None

    def apply(self, snapshot: QueueSnapshot) -> bool:
        if snapshot.revision <= self.applied_revision:
            return False

        self.applied_revision = snapshot.revision
        try:
            self.position = snapshot.customer_ids.index(self.customer_id) + 1
        except ValueError:
            self.position = None
        return True


def test_duplicate_and_reordered_delivery() -> None:
    view = WaitingView(customer_id="c_1042")

    assert view.apply(QueueSnapshot(881, ("c_1039", "c_1042")))
    assert view.position == 2

    assert not view.apply(QueueSnapshot(881, ("c_1039", "c_1042")))
    assert not view.apply(QueueSnapshot(880, ("c_1042",)))
    assert view.position == 2

    assert view.apply(QueueSnapshot(882, ("c_1042",)))
    assert view.position == 1


if __name__ == "__main__":
    assert discover_publish_path() == "/v1/realtime/publish"
    test_duplicate_and_reordered_delivery()
```

The example deliberately stops at discovery because the verified material does not provide the publish request schema, and guessing fields would produce plausible-looking but unsafe code. The discovered capability record is where an adapter obtains the full request JSON Schema and runnable examples before it sends a write. The adapter must also check non-success responses, back off on HTTP 429 while honoring `Retry-After`, and make any retried publish idempotent. Those are integration obligations, whereas the reference model proves the more important invariant: receiving revision 880 after 881 cannot move a customer backward.

Run four failure tests around the Node.js adapter: duplicate a snapshot, deliver two revisions in reverse order, disconnect across one mutation, and crash after database commit but before publish. The fourth case is the revealing one. It forces the team to specify recovery instead of quietly assuming that a successful database write implies a successful broadcast.

## Rejected design, and when it becomes valid

The rejected design publishes a distinct `position_changed` event to every customer after each mutation. It multiplies writes during front-of-line departures and creates a mixed-revision screen when only some per-customer events arrive. Worse, it encourages the channel to masquerade as the queue of record.

Still, rejection is contextual. Per-customer delivery is valid when the payload is private, recipients must not observe even opaque membership, or the queue is so large that sending its ordered identifier set violates a measured payload limit. In that case, compute positions from the authoritative database, attach a revision to every private update, and accept the larger fan-out and reconciliation workload. A specialist such as Ably, Pusher Channels, or PubNub may be the better choice when its documented private-channel, recovery, or transport controls match those requirements; Socket.IO may win when the team wants full operational control and already runs the necessary Node.js fleet.

Do not optimize this choice around a vendor's headline latency or an unmeasured savings claim. Measure snapshot size, mutation rate, reconnect frequency, and the maximum tolerable stale interval in the actual support flow. The design changes only when those observed limits break the shared-snapshot boundary.

## References

- [Ably documentation](https://ably.com/docs)
- [Pusher Channels documentation](https://pusher.com/docs/channels/)
- [PubNub documentation](https://www.pubnub.com/docs)
- [Socket.IO delivery guarantees](https://socket.io/docs/v4/delivery-guarantees)
- [W3C WebRTC 1.0](https://www.w3.org/TR/webrtc/)

If this boundary fits your system, start with the [Infrai discovery and realtime documentation](https://docs.infrai.cc).
