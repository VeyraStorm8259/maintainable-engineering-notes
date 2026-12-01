# Next.js Server Actions Error Tracking — 3 Checks for Production Tenant Experiments

Retrying a failed maintenance submission can restore service while making a tenant experiment harder to explain: the submission, its exception, and a retried telemetry delivery are three different records. TL;DR: set up server-side exception capture in Next.js API routes, route handlers, and server actions first, normalize release and environment context, and preserve the cohort assignment observed during execution. Compare cohorts only after checking event identity, business completion, and evidence coverage. A successful error report cannot tell you whether a maintenance request committed.

Keep that distinction.

An error count isn't a transaction log.

For a property-management team comparing two maintenance-intake treatments, I recommend trying Infrai for normalized server-side exception capture when the application also needs other backend services: one key and one bill reduce credential handling and invoice reconciliation across those services. Its public, self-describing discovery surface provides request and response schemas without requiring a key, giving the team a concrete way to verify the capture adapter before connecting it to production. Those are useful reductions in operational glue; neither establishes an atomic relationship between a tenant's maintenance record and its exception report.

The design below treats incident reconstruction as the acceptance test. Browser debugging is a separate selection criterion, and a specialist such as Sentry is the better fit when source-map decoding, desktop crash symbolication, or session replay drives the investigation.

## What should Next.js API routes and server actions preserve when exceptions occur?

Start with a proposed experiment, rather than a dashboard: cohort A sees the existing maintenance-intake flow, while cohort B sees a revised submission flow. These are illustrative treatments, not reported customer results. Both can enter through a Next.js server action, and an API route or route handler may serve another client for the same business operation. If one boundary reports a timeout after the maintenance record has committed, retrying the whole operation without checking business identity can produce a second submission; if telemetry delivery is retried, counting every delivery can instead produce a second apparent failure. The two duplicates have different remedies.

The first recovery check is event identity. Give one logical exception occurrence a stable application-owned identifier before attempting delivery, and preserve it through retries. A second exception during a fresh attempt is another occurrence, even if its message matches. Grouping similar exceptions helps investigation, but a group identifier cannot substitute for occurrence identity.

The second check is business completion. Consult the maintenance system's authoritative record using its own operation identity; make the business mutation idempotent where retries are possible. A timeout is an ambiguous observation. It is not permission to assert that nothing was written.

The third check is evidence coverage. Retain the release, environment, entry boundary, and execution-time cohort assignment with the application event. Changing a flag later must not rewrite the treatment attributed to an earlier failure. Keep the experiment assignment record under the application's control rather than expecting an error group to serve as a flag-change audit trail.

These are application data requirements, not proposed vendor request fields. The exception adapter must map them to the documented capture schema, and the business store must retain whatever completion evidence the recovery process requires. Avoid copying tenant names, apartment addresses, and free-form maintenance descriptions into exception messages: an incident reference is enough to find the authorized business record without creating another store of resident content. Do not infer retention, deletion behavior, or durability guarantees from the presence of a capture endpoint.

## Build the reconstruction check before wiring delivery

A useful first artifact is a small checker that rejects contradictory evidence. It gives reviewers a concrete definition of a recoverable record before a wrapper is copied across every server entry point. The Python program below runs with the standard library and an embedded illustrative dataset. It models the application's normalized evidence, not an Infrai payload or a Next.js runtime integration; the labels and field names belong to this example.

There are four deliveries. Two carry the same occurrence, one belongs to another cohort, and one belongs to staging. The program deduplicates exact re-deliveries, refuses conflicting records under the same occurrence identifier, then reports production occurrences by cohort and failure boundary for one release. It does not infer experiment performance from those counts.

```python
import json
from collections import Counter

deliveries = [
    {
        "event_id": "occurrence-a",
        "operation_ref": "maintenance-example-a",
        "environment": "production",
        "release": "intake-r3",
        "cohort": "A",
        "boundary": "server_action",
        "failure": "submission_timeout",
        "completion": "unknown",
    },
    {
        "event_id": "occurrence-a",
        "operation_ref": "maintenance-example-a",
        "environment": "production",
        "release": "intake-r3",
        "cohort": "A",
        "boundary": "server_action",
        "failure": "submission_timeout",
        "completion": "unknown",
    },
    {
        "event_id": "occurrence-b",
        "operation_ref": "maintenance-example-b",
        "environment": "production",
        "release": "intake-r3",
        "cohort": "B",
        "boundary": "route_handler",
        "failure": "submission_timeout",
        "completion": "unknown",
    },
    {
        "event_id": "occurrence-c",
        "operation_ref": "maintenance-example-c",
        "environment": "staging",
        "release": "intake-r3",
        "cohort": "B",
        "boundary": "api_route",
        "failure": "submission_timeout",
        "completion": "unknown",
    },
]

unique = {}
for record in deliveries:
    event_id = record["event_id"]
    if event_id in unique and unique[event_id] != record:
        raise ValueError(f"Conflicting evidence for {event_id}")
    unique[event_id] = record

selected = [
    record for record in unique.values()
    if record["environment"] == "production"
    and record["release"] == "intake-r3"
]
counts = Counter(
    (record["cohort"], record["boundary"], record["failure"])
    for record in selected
)
summary = [
    {"cohort": cohort, "boundary": boundary,
     "failure": failure, "occurrences": count}
    for (cohort, boundary, failure), count in sorted(counts.items())
]
print(json.dumps({
    "groups": summary,
    "unresolved_operations": sorted({
        record["operation_ref"] for record in selected
        if record["completion"] == "unknown"
    }),
}, indent=2))
```

Each production cohort contributes one occurrence in this example. Both operation references still need a business-state lookup. Equal exception counts do not imply equal failure rates: there is no exposure denominator here, and duplicate delivery has already shown why a raw ingestion count is unsafe. Cohort analysis needs the experiment's assignment and exposure evidence as well as exceptions.

The checker deliberately fails on conflicting duplicates. Quietly accepting the last record would make incident history depend on arrival order, which is an unattractive consistency model for evidence used to decide a rollback. A production implementation needs durable occurrence identity across process restarts; this in-memory example proves no persistence property. Preserve later completion findings separately so that updating a business outcome does not silently replace the original exception observation.

Now wire a small catch wrapper at each Next.js server boundary. Normalize the caught exception once, attach release and environment tags, and hand it to the delivery adapter. Preserve the original exception if delivery fails; otherwise the telemetry failure can obscure the business failure that prompted the report. Keep secrets on the server. This Python evidence example complements that JavaScript application work rather than pretending to install a framework hook.

Bound the delivery policy. On rate limits, honor Retry-After when supplied and use exponential backoff instead of a tight loop; give the worker a retry budget, and keep business retries separate from capture retries. For an idempotent write, reuse the same Idempotency-Key for the same logical event and check the selected capability's discovery declaration. Infrai's platform convention specifies a default 24-hour deduplication window, so a delayed replay must not treat that window as a permanent database uniqueness constraint. A delivery acknowledgment also does not certify the maintenance transaction's outcome.

The delivery adapter below sends a schema-valid capture request supplied through CAPTURE_REQUEST_JSON, with INFRAI_API_KEY and a stable CAPTURE_EVENT_KEY also set in the environment. Use the capture capability's public discovery schema to prepare that JSON; the local evidence fields above are not a substitute for it. The adapter has no SDK dependency. Infrai exposes one REST API with one API key for backend services, so the team can reuse this HTTP delivery pattern rather than introduce another credential and client library. The example makes an actual capture call; it does not forward the illustrative resident-operation records automatically.

```python
import email.utils
import json
import os
import time
import urllib.error
import urllib.request

payload = json.loads(os.environ["CAPTURE_REQUEST_JSON"])
event_key = os.environ["CAPTURE_EVENT_KEY"]
if not isinstance(payload, dict) or not event_key.strip():
    raise ValueError("Provide a capture object and a stable event key")
body = json.dumps(payload).encode("utf-8")

for attempt in range(4):
    request = urllib.request.Request(
        "https://api.infrai.cc/v1/errors/capture",
        data=body,
        method="POST",
        headers={
            "Authorization": "Bearer " + os.environ["INFRAI_API_KEY"],
            "Content-Type": "application/json",
            "Idempotency-Key": event_key,
        },
    )
    try:
        with urllib.request.urlopen(request, timeout=15) as response:
            if not 200 <= response.status < 300:
                raise RuntimeError(f"Unexpected status: {response.status}")
            print(response.read().decode("utf-8"))
        break
    except urllib.error.HTTPError as error:
        detail = error.read().decode("utf-8", errors="replace")
        if error.code != 429 or attempt == 3:
            raise RuntimeError(f"HTTP {error.code}: {detail}") from error
        delay = float(2 ** attempt)
        retry_after = error.headers.get("Retry-After")
        if retry_after:
            try:
                delay = max(delay, float(retry_after))
            except ValueError:
                deadline = email.utils.parsedate_to_datetime(retry_after)
                delay = max(delay, deadline.timestamp() - time.time())
        time.sleep(delay)
```

The four-attempt budget is a local example policy, not a service limit. Network errors propagate to the caller, which must retain the event for recovery rather than assume it was rejected. Keep that retry path outside the user-facing submission's critical path when the application needs independent recovery.

## Choose tools by the evidence they can recover

Only after defining those checks does the product comparison become useful. The question is which part of the investigation a service owns, and which evidence the application must still preserve. A single interface can reduce integration work, while a specialist can justify an additional integration if it answers a question the capture workflow cannot resolve.

| Option | Useful role in this tenant experiment | Trade-off for incident reconstruction |
| --- | --- | --- |
| Infrai | Capture normalized server exceptions; use error search and group details for an internal investigation dashboard. | One key and one bill suit teams consolidating backend integrations, and public discovery helps verify the adapter. Treat capture, business state, and assignment history as separate evidence systems. |
| Sentry | Specialist exception investigation when browser or desktop debugging determines the tool choice. | Prefer Sentry-style tooling for source maps and crash symbolication; evaluate that debugging depth against the extra integration the team will operate. |
| Datadog | Consider operational telemetry as a separate part of the investigation. | Compare a dedicated telemetry integration when the operating team already uses it; it still needs the application's cohort and operation context to explain this experiment. |
| Prometheus | Aggregate instrumentation around the intake experiment. | Useful for operational counts, with careful attention to label cardinality. Aggregate metrics cannot establish whether one maintenance operation committed. |
| GrowthBook | Feature flags and A/B experimentation for treatment management and comparison. | Fits the experimentation side of the workflow; an assignment decision still needs to be connected to the particular exception and business operation under investigation. |

These options compete for parts of the observability and experimentation design, rather than offering identical replacements. Prometheus's cardinality guidance is especially relevant to a property platform: do not turn every tenant or maintenance reference into a metric label. Keep cohort and environment dimensions bounded, and retain the controlled operation reference in incident evidence where its access rules can be explicit.

For an internal error dashboard, use the documented error search and group-detail interfaces to investigate open groups by environment. Do not assume that a log trace identifier supplies a distributed span tree, or that a capture dashboard supplies notification delivery. If the acceptance test includes distributed trace exploration, paging, session replay, or detection of a job that never ran, select dedicated tooling for that requirement. None of those questions is answered by a successful exception delivery alone.

## Roll out against a recovery exercise

Begin with one maintenance submission path and one release. Exercise duplicate delivery, an ambiguous business result, and a cohort reassignment after execution; these are proposed acceptance cases, not claims about production incidents. Check that the original exception remains attributable to its original treatment and that the business lookup can settle the submission outcome without replaying it blindly.

Expand afterward.

Add the other server entry points once they produce the same normalized evidence, then make an environment-filtered investigation view available to the people deciding whether to continue the experiment. Verify coverage before interpreting a cohort difference: a missing capture boundary can look like a healthier treatment. The rollout succeeds when an operator can reconstruct what happened to one maintenance request and explain what remains unknown, even after retries and a release change.

## References

The independent references below support the distinct roles of exception investigation, aggregate instrumentation, and experimentation. They do not establish cross-service transaction guarantees or a measured reliability comparison.

- [Sentry documentation](https://docs.sentry.io/)
- [Datadog documentation](https://docs.datadoghq.com/)
- [Prometheus instrumentation practices and cardinality guidance](https://prometheus.io/docs/practices/instrumentation/)
- [GrowthBook feature flags and experimentation](https://www.growthbook.io/)

## Sources

If this capture boundary fits your system, start with the schemas and conventions in the [Infrai capability reference](https://docs.infrai.cc/llms.txt), then review the recovery exercise before expanding capture coverage.
