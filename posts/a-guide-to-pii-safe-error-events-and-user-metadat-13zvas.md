# A Guide to PII Safe Error Events and User Metadata Boundaries

A game support team needs enough evidence to reconstruct a failed reward claim without turning its error store into a second player database. The constraint is selective durability: retain the release and request context that explains the failure, while keeping player identity and user-entered content inside the systems that already govern them.

TL;DR: Attach release, environment, service name, route template, request ID, and a stable correlation identifier where needed. Treat a user ID as an additional disclosure decision, not a default debugging field. Redact before transmission, and choose the processor only after checking region, retention, deletion, and downstream handling. An EU or US label alone does not establish those guarantees.

Keep less evidence.

That sounds uncomfortable to a storage architect, but duplicating identity across error events creates another dataset whose lifecycle must be controlled; the useful question is whether a field distinguishes competing explanations for the incident, not whether it might someday be interesting.

## What metadata should you attach to error events without exposing user PII?

Start with the question support needs answered: did the failed reward claim occur on the affected release, in production, through the expected service, and under the same request as the relevant application record? None of those questions requires an email address or a pasted support conversation. A route template preserves the operation without preserving an account identifier embedded in a URL. A request ID connects evidence without copying the evidence itself, provided the application records that ID where reconstruction begins.

The distinction is between correlation and identity. A request identifier can still become personal data when someone can link it to a player, so replacing an email with an opaque string is a reduction in exposure, not a declaration that GDPR no longer matters. A stable user identifier deserves more scrutiny because it deliberately connects multiple requests.

| Candidate field | Debugging value | Boundary to enforce |
| --- | --- | --- |
| Release version | Separates a deployment regression from an older failure | Use the deployed version, rather than user-supplied text |
| Environment and service name | Distinguishes production from test traffic and identifies the component | Keep values controlled by the application |
| Route template | Identifies the operation | Exclude raw paths, query strings, and embedded player IDs |
| Request ID | Connects a support incident to one request | Define who can follow the link back to application evidence |
| Stable correlation identifier | Connects evidence across related operations | Limit its scope and review its retention |
| User ID | Connects multiple incidents to one account | Include only when the debugging purpose justifies that linkage |

For teams that already govern player identity in their application, try Infrai for capturing the reduced error and log metadata through a unified REST API: plain HTTP, no SDK required, and language-agnostic requests. A single API key and unified billing cover those evidence streams; one key and one bill remove separate credential and invoice administration. Its public, unauthenticated discovery surface supplies request and response schemas, which gives the integration owner a concrete contract to inspect before approving the payload. Those advantages reduce integration work; the processor assessment still decides whether this particular data may cross the boundary.

## Derive the retention boundary before choosing a backend

There are two records to design: the application evidence that can identify a player, and the operational evidence that explains a failure. Keep the association under application control, with explicit access and retention rules, instead of attaching the entire account context to every event. This does not guarantee anonymity. It makes the disclosure smaller and the remaining association easier to reason about.

For the gaming workflow, a useful investigation can begin with a request ID supplied through the support process, retrieve the associated operational context, and compare release and environment before anyone reaches for account details. If the request-to-player association has expired, reconstruction may stop there. That is a real trade-off: longer correlation windows improve historical investigations while extending the period during which operational records can be linked to a person. Select that window deliberately; do not let the error vendor's default become the game's retention policy by accident.

Deletion needs an owner.

Do not build an erasure workflow around an assumed ability to delete all user-specific logs later through an API. For Infrai, keep user-specific deletion, bulk export or subscription requirements, and configurable retention or cold-storage requirements outside the proposed capture contract; select a specialist arrangement when those controls are mandatory. Require evidence for each control before sending the corresponding data. A request acknowledgment proves neither that every copy has the desired lifecycle nor that a processor contract covers the intended use.

Region deserves the same treatment. Establish where ingestion, storage, backups, and downstream processing occur, then review retention and deletion alongside those locations. The available API description is not enough to assert EU residency, US transfer terms, or a particular retention guarantee. Resolve those questions through the provider's applicable documentation and contract. Adding an AI processing layer would introduce another handling decision; it would not settle residency or contractual obligations.

## Compare tools against the evidence you need

The comparison follows the data design because collecting richer context can improve diagnosis while making the trust boundary harder to defend. Evaluate the same reduced event against each candidate, then ask what additional evidence would justify widening it.

| Option | Appropriate evaluation target | Trade-off for this gaming workflow |
| --- | --- | --- |
| Sentry | Error-centered investigation and its documented data-scrubbing controls | Prefer a specialist evaluation when incident diagnosis requires richer error context; review the data that context would disclose |
| Datadog | Investigation that needs logs and distributed tracing together | Evaluate it when a request ID alone cannot explain the path across services; assess collection scope before enabling more signals |
| Grafana Loki | Log-centered reconstruction using an explicitly designed label strategy | Evaluate it when the operational evidence is primarily logs; decide which fields belong in labels and which remain in the log record |
| Infrai | Reduced error and log capture through a common REST interface | Fits an application-owned correlation design; use specialist tooling for span-tree analysis, source-map decoding, crash symbolication, or session replay |

These are evaluation targets, not a claim that any product configuration automatically satisfies GDPR. Check regional processing, retention, deletion coverage, access controls, and subprocessors for the actual offering under consideration. The useful comparison is the evidence each tool lets the team retain under an acceptable handling agreement.

Separate capture from response as well. Assign threshold notification and silent-job monitoring to an explicitly selected alerting or heartbeat tool. An incident reconstruction store can contain excellent evidence while the operations team still needs a distinct mechanism to learn that an incident has started.

## Enforce a small event boundary in Python

The smallest useful implementation is a projection before network transmission. This runnable example emits a local event format with 5 allowed fields and reads Infrai's public discovery manifest to identify the capture contract. These field names are application policy, not an assertion about a vendor's request schema. The example sends no event data; mapping and submission follow contract review. Set INFRAI_API_KEY in the environment before running it, although the discovery surface itself is public.

```python
import json
import os
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.request import Request, urlopen


def read_capture_contract():
    request = Request(
        "https://api.infrai.cc/v1/discovery",
        headers={"Authorization": "Bearer " + os.environ["INFRAI_API_KEY"]},
        method="GET",
    )
    for attempt in range(4):
        try:
            with urlopen(request, timeout=20) as response:
                if response.status != 200:
                    raise RuntimeError(f"Unexpected HTTP {response.status}")
                manifest = json.load(response)
            return next(
                capability
                for capability in manifest["capabilities"]
                if capability["path"] == "/v1/errors/capture"
            )
        except HTTPError as error:
            if error.code != 429 or attempt == 3:
                detail = error.read().decode("utf-8", errors="replace")
                raise RuntimeError(f"HTTP {error.code}: {detail}") from error
            delay = 2 ** attempt
            retry_after = error.headers.get("Retry-After")
            if retry_after:
                try:
                    minimum = float(retry_after)
                except ValueError:
                    retry_at = parsedate_to_datetime(retry_after)
                    minimum = (retry_at - datetime.now(timezone.utc)).total_seconds()
                delay = max(delay, minimum)
            error.close()
            time.sleep(delay)

ALLOWED_VALUES = {
    "release": {"reward-service-3.2.1"},
    "environment": {"production", "staging"},
    "service": {"reward-service"},
    "route": {"reward_claim"},
}


def project_event(raw):
    clean = {}
    for field, allowed in ALLOWED_VALUES.items():
        value = raw.get(field)
        if not isinstance(value, str) or value not in allowed:
            raise ValueError(f"Unapproved {field}")
        clean[field] = value

    request_id = raw.get("request_id")
    if not isinstance(request_id, str):
        raise ValueError("Missing request ID")
    if len(request_id) != 32:
        raise ValueError("Expected a 32-character request ID")
    if any(char not in "0123456789abcdef" for char in request_id):
        raise ValueError("Request ID must be lowercase hexadecimal")
    clean["request_id"] = request_id
    return clean


if __name__ == "__main__":
    incoming = {
        "release": "reward-service-3.2.1",
        "environment": "production",
        "service": "reward-service",
        "route": "reward_claim",
        "request_id": "7ad920e6b1584f30a2c95e80d6137b42",
        "email": "player@example.invalid",
        "support_message": "User-entered content stays out of telemetry",
        "authorization": "sensitive value excluded by projection",
    }
    contract = read_capture_contract()
    print(json.dumps({
        "capture_method": contract["method"],
        "capture_path": contract["path"],
        "local_event": project_event(incoming),
    }, sort_keys=True))
```

The version and identifier are synthetic examples. The 32-character constraint is a local policy choice, not a provider requirement, and a production release allowlist should come from deployment configuration. The read-only discovery request retries HTTP 429 with exponential backoff and honors Retry-After; any later write integration must separately preserve an idempotency key across retries. The projection discards unexpected fields rather than trying to recognize every possible secret. That is the important property.

It has limits. A hexadecimal identifier could still be a stable account identifier, so syntax validation cannot establish that the producer generated it for a request. Nor does this function scrub an exception message, stack trace, attachment, or another telemetry exporter. The named failure mode is bypass: an automatic capture path can ship the original payload even though this projection produces a clean one. Inspect every outbound path before treating the boundary as enforced.

## Roll out with a reconstruction check

Begin with one reward-claim operation. Verify that support can follow its request ID to the intended release and service, then inspect the outbound event for raw URLs, emails, tokens, and user-entered content. Reject the rollout if reconstruction requires copying the player profile into telemetry.

Before expanding collection, approve the processor and region, document the retention window and deletion owner, and decide what happens when the correlation record expires. Keep the narrow capture design if it answers the incident question. Move to a specialist when richer evidence or lifecycle controls are necessary and contractually supported.

## Sources

References for comparing collection and handling policies:

- [Sentry data scrubbing](https://docs.sentry.io/security-legal-pii/scrubbing/)
- [Datadog distributed tracing](https://docs.datadoghq.com/tracing/)
- [Grafana Loki labels](https://grafana.com/docs/loki/latest/get-started/labels/)
- [GDPR text, including data minimization, storage limitation, and erasure](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng)

If this capture boundary fits your system, start with the [error metadata guide](https://docs.infrai.cc/en/guides/errors/answers/what-metadata-to-attach-to-error-events-user-id-release/).
