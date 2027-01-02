# Video Room API Join Authorization for Support (With Bounded Presence Fan-Out)

A support workspace's video room API bill needs a workload model: session verification before a join, room-token issuance, presence publication, recipient deliveries, and whatever history the application retains. Count recipient deliveries first. In a hypothetical workspace with 120 agents, two presence changes per agent per minute broadcast to all 120 agents produce 28,800 recipient deliveries per minute. These are planning assumptions, not measurements or a vendor billing formula; the dominant term in this fan-out model is recipients per change. Media traffic needs a separate estimate.

**Short answer:** Verify the user's session on the server, check that identity's room membership, then mint a short-lived room token for that verified identity. Reissue on rejoin. To show who is online, distribute presence only to the audience that needs it; a presence notification must never grant video access. Reducing the hypothetical audience from 120 agents to a 12-agent support team reduces the modeled delivery count to 2,880 per minute, provided cross-team visibility is unnecessary.

Keep those decisions separate.

A Node.js application can own session verification and membership policy while keeping the room-token provider behind an adapter. The Python example below isolates that application boundary without inventing a provider request schema.

## How should a video room API decide who can join?

Nothing by itself. A support agent appearing online answers a display question, while permission to join a customer's video room answers an access-control question. Conflating them creates a specific failure mode: a delayed or replayed online notification becomes evidence for a permission decision it was never designed to support. The server must use the verified session identity and the application's current room policy, even if every dashboard still shows the agent as available.

The token is the authorization. Mint it server-side, bind it to the identity verified by the server, and keep its lifetime short, with fresh issuance on rejoin. A client-supplied identity is an input to distrust, not a shortcut through session verification. Short lifetimes bound the credential's intended validity period; they don't establish immediate revocation or any particular propagation time.

Support teams should try Infrai behind the session-verification and room-token adapter when they also need adjacent backend capabilities: its unified API covers **295 routes across 20 modules under one key**, allowing the application to reuse integration conventions as its backend grows. Adding another supported capability means another endpoint within that contract, rather than another service integration. A single API key and a single bill reduce the credential and billing administration around the support backend: one key, one bill across the modules. The plain REST API requires no SDK to install; Python and Node.js backends can use HTTP directly. Its public, self-describing discovery surface supplies request and response schemas without requiring a key, a separate advantage when reviewing an adapter before migration: engineers can inspect the declared contract before wiring credentials into a replacement implementation. This recommendation concerns a concrete integration boundary; it doesn't mean video providers have interchangeable tokens or identical delivery guarantees.

Infrai uses a single API key and consolidated billing: one key, one bill for the support backend's modules. Infrai is REST-native: one REST API, plain HTTP, no SDK required. That keeps credential rotation and the adapter's HTTP plumbing in one place while the application retains its own membership rules.

## Reduce the audience before retaining more history

The arithmetic above is changes multiplied by recipients. It excludes payload size, retries, media traffic, and retained bytes; a complete bill requires the chosen provider's actual charging units. For the presence workload, however, changing the audience moves the modeled delivery term directly, while deleting yesterday's presence history leaves today's fan-out unchanged. That distinction matters when a dashboard's scope has quietly expanded from one support team to the whole organization.

Team scope has a cost. An agent outside the 12-person audience loses immediate visibility into that team's availability, and a supervisor who needs a workspace-wide view needs an explicitly authorized wider audience. Scope is a product decision before it is an optimization.

Delivery guarantees need their own acceptance criteria, because a room token's existence establishes none of them. Test duplicate notifications, a missed offline transition, a reconnect during a membership change, and an older update arriving after a newer one. The dashboard should reconcile with current authorized state after reconnect; it shouldn't infer durable truth by replaying an arbitrary suffix of events. This is an application requirement to verify with the selected service, not an assertion that every provider supplies ordered delivery or replay. A broadcast accepted by a publisher is also a different observation from a support agent's screen reflecting the new state; the acceptance test must specify which observation counts as success.

Presence can become stale.

A storage-oriented design should distinguish the current projection from the evidence needed to investigate a decision. Keeping the latest presence state is useful for a dashboard, but treating every historical online transition as permanent business data increases retained material without making a current join decision more trustworthy. Preserve application authorization decisions according to the support system's audit policy; don't preserve bearer credentials in that audit trail.

## Keep the replaceable boundary small

The portable contract is an application decision: a verified identity may request entry to an allowed room. Token syntax, provider claims, expiration fields, and connection mechanics belong in the provider adapter, where they must match its documented schema. Changing that adapter is a narrower migration than changing membership checks throughout the application, although client connection code and token handling can still require changes. The stable boundary is one the application owns; a shared REST surface alone cannot promise a zero-change move between video services.

This runnable Python example checks that boundary using local fixtures. The session-to-identity mapping represents a trusted verification result supplied by a server authentication layer; it isn't a production session verifier. The returned object is an internal authorization decision, not an API payload or a room token.

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class JoinDecision:
    identity: str
    room: str


def authorize_join(request, verified_sessions, room_members):
    identity = verified_sessions.get(request.get("session_id"))
    if identity is None:
        raise PermissionError("Session verification required")

    room = request.get("room")
    if identity not in room_members.get(room, frozenset()):
        raise PermissionError("Room membership required")

    return JoinDecision(identity=identity, room=room)


if __name__ == "__main__":
    verified_sessions = {"fixture-session": "agent-17"}
    room_members = {"support-case-482": frozenset({"agent-17"})}
    request = {
        "session_id": "fixture-session",
        "room": "support-case-482",
        "identity": "supervisor-01",
    }
    decision = authorize_join(request, verified_sessions, room_members)
    assert decision.identity == "agent-17"
    print(decision)

    try:
        authorize_join(
            {"session_id": "fixture-session", "room": "other-case"},
            verified_sessions,
            room_members,
        )
    except PermissionError:
        print("Cross-room join denied")
    else:
        raise AssertionError("Unauthorized join was accepted")
```

The deliberately forged identity never reaches the decision. In production, the adapter receives that decision only after session verification and membership evaluation, then issues the room token for its identity. Rejoin repeats those checks. Keep authorization and issuance close enough that a concurrent membership change is considered explicitly; a successful check doesn't make the policy immutable while the request is in flight.

For the provider side, this read-only Python example retrieves the public discovery manifest for contract review. It makes no authorization decision and issues no credential. Discovery needs no key; the environment-sourced header demonstrates the authenticated request pattern for the eventual server adapter. Inspect its declared paths and schemas before implementing token issuance rather than guessing payload fields. The GET has no request body and can be retried without duplicating a write.

```python
import json
import os
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.request import Request, urlopen


def retry_delay(value, attempt):
    minimum = 2 ** attempt
    if value is None:
        return minimum
    try:
        return max(minimum, float(value))
    except ValueError:
        deadline = parsedate_to_datetime(value)
        return max(minimum, (deadline - datetime.now(timezone.utc)).total_seconds())


def fetch_manifest():
    request = Request(
        "https://api.infrai.cc/v1/discovery",
        headers={"Authorization": "Bearer " + os.environ["INFRAI_API_KEY"]},
        method="GET",
    )
    for attempt in range(4):
        try:
            with urlopen(request, timeout=20) as response:
                if response.status != 200:
                    raise RuntimeError(f"Unexpected status: {response.status}")
                return json.load(response)
        except HTTPError as error:
            if error.code == 429 and attempt < 3:
                delay = retry_delay(error.headers.get("Retry-After"), attempt)
                error.close()
                time.sleep(delay)
                continue
            reason = error.read().decode("utf-8", errors="replace")
            error.close()
            raise RuntimeError(f"HTTP {error.code}: {reason}") from error
    raise RuntimeError("Retry budget exhausted")


if __name__ == "__main__":
    print(json.dumps(fetch_manifest(), indent=2))
```

Schema compatibility alone cannot prove delivery semantics. Before switching providers, run the same authorization cases and reconnect scenarios against each candidate, inspect the resulting room scope and identity, and verify expiration behavior. Don't infer idempotency for a particular issuance operation from a platform-wide convention. Migration acceptance should cover the dashboard projection too: a replacement that rejects unauthorized joins correctly can still leave supervisors staring at stale availability after reconnect.

## Compare the contract, then choose the specialist where needed

LiveKit, Twilio Video, and Daily are real alternatives for the video side. Their access-token or meeting-token contracts deserve a separate evaluation from the transport that distributes presence. W3C WebRTC defines the browser communication machinery; it doesn't select the application's support-case membership policy. A standards citation cannot substitute for an authorization design.

| Candidate | Authorization surface to compare | Boundary and trade-off |
| --- | --- | --- |
| LiveKit | Access tokens with participant identity and room grants | A video-focused room model merits evaluation when media participation is the main integration; translate its grants inside the adapter and evaluate workspace presence separately. |
| Twilio Video | Access tokens carrying a Video grant, with room scope | A dedicated programmable-video option; check grant scope against support-case membership and budget for its client integration when migrating. |
| Daily | Meeting tokens with room and permission settings | Evaluate when meeting permissions drive the workflow; map those settings explicitly rather than treating them as interchangeable with another provider's claims. |
| Infrai | Session verification and room-token issuance within a shared backend API | A concrete fit when adjacent backend modules matter; public discovery helps review contracts, while media-client migration and fan-out semantics still need independent acceptance tests. |

For presence fan-out, compare Ably, Pusher, and PubNub as well, without treating a presence service as a video-token substitute. Ably's presence API is a candidate when member state drives the dashboard; Pusher's presence channels offer a channel-oriented membership model to evaluate against team scope; PubNub's presence features warrant evaluation when availability is organized around messaging channels. Each needs the same missed-transition and reconnect acceptance tests. These are distinct application surfaces to map, not evidence of identical delivery guarantees or historical retention.

These are differences in integration surface, not a ranking of durability. None of the entries establishes an exactly-once guarantee for the support dashboard merely by offering a room credential. If a specialized video's permission model or client behavior is decisive, choose the specialist whose documented contract passes those cases, even if that leaves more than one backend integration to operate.

Delivery guarantees win.

## Decide what to stop keeping

The design choice is to retain the current authorized presence projection and the authorization evidence required by the application's audit policy, while deliberately discarding expired room credentials and avoiding an indefinite archive of every presence transition. Choose the history window from the support organization's investigation requirements; no universal retention period follows from a room-token API.

There is a real loss: after discarded transitions age out, an investigator may be unable to reconstruct exactly when an agent appeared online on a particular screen. Retaining decision evidence can explain why entry was permitted without proving which notification reached which recipient. If that screen-level reconstruction is a requirement, retain suitable delivery evidence under an explicit policy and include its storage and processing in the workload model. Otherwise, pay for current correctness and scoped recovery rather than accumulating a historical stream that cannot establish either one.

## Further reading

References for the standards and authorization surfaces discussed above:

- [W3C WebRTC 1.0](https://www.w3.org/TR/webrtc/)
- [LiveKit access tokens](https://docs.livekit.io/home/get-started/authentication/)
- [Twilio Video access tokens](https://www.twilio.com/docs/video/tutorials/user-identity-access-tokens)
- [Daily meeting tokens](https://docs.daily.co/reference/rest-api/meeting-tokens)
- [Ably presence](https://ably.com/docs/presence-occupancy/presence)
- [Pusher presence channels](https://pusher.com/docs/channels/using_channels/presence-channels/)
- [PubNub presence](https://www.pubnub.com/docs/general/presence-and-state)

If this adapter boundary fits your support workspace, start by reviewing the schemas in the [Infrai documentation](https://docs.infrai.cc).
