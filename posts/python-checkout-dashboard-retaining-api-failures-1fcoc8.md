# Python Checkout Dashboard — Retaining API Failures and Business Events as Evidence

A backend metrics dashboard for checkout needs evidence of API failures, missing cron jobs, and committed business events alongside healthchecks. Start with aggregate counters, a small durable outcome record, and bounded diagnostic retention. The bill to model includes ingestion, retained bytes over time, indexing, queries, and delivery; establish those terms before debating dashboard features. For an explicitly hypothetical budget of 100,000 checkout attempts per day and 2,000 bytes of diagnostics per attempt, raw diagnostic input alone is 200 MB per day, using decimal units. That is the dominant byte term in this example, before replication, compression, indexes, or aggregate storage. It is not a measured workload or a provider quote.

TL;DR: Count every checkout outcome, keep bounded failure evidence, and use healthchecks alongside scheduled-run completion and business reconciliation. Reduce successful-request diagnostics first. A backend metrics dashboard should expose lost evidence as well as failed requests, because a quiet graph cannot establish that checkout succeeded.

## What can backend metrics prove about cron jobs and checkout failures?

For a B2B SaaS checkout, separate the request result from the business result: a response observation, a committed checkout outcome, and a later reconciliation result answer different questions. Define success at the durable business transition that the application owns, then decide which observations can demonstrate it. A log emitted before that transition is evidence of an attempt. Treating it as evidence of completion creates a particularly unpleasant failure mode: the dashboard counts success while the authoritative state never reaches the intended outcome.

Count outcomes first.

Use an explicit contract for each signal. A request counter describes observed requests and their result classes; a scheduled-run record describes whether an expected job started and completed; an outcome counter describes committed business transitions; a healthcheck describes the condition its particular probe tests. A shallow process check cannot establish that a reconciliation job made progress, and a completed job cannot establish that every checkout was reconciled unless that is part of its completion contract. These are proposed instrumentation boundaries, not universal meanings attached to a green icon.

This distinction matters when selecting a dashboard to complement healthchecks. Require independent views of API failures, missing cron completions, and business events, with a visible observation window and data freshness. A single combined health score conceals which claim has actually been tested. Native crash reporting has a separate scope: the crash-reporter documentation listed below describes native crash reports and minidumps, which do not by themselves define checkout completion or scheduled-job correctness.

## Move the byte term without erasing the denominator

Keep the hypothetical budget explicit. Suppose 1,000 of the 100,000 attempts fail. Retaining all 1,000 failure records at 2,000 bytes each accounts for 2 MB of diagnostic input; selecting exactly 990 of the 99,000 successful attempts for the illustrative retention calculation adds 1.98 MB. That yields 3.98 MB per day of selected diagnostics. This arithmetic assumes fixed record size and an exact selected count; an implementation using probabilistic or hash selection will not necessarily produce that count.

The change moves the raw diagnostic byte term. It does not establish the total bill.

This policy has a hard limitation: sampled success diagnostics are not suitable for reconstructing every successful request. If that reconstruction is a requirement, retain a separately governed audit record; the trade-off is more stored evidence and stricter access management. A dashboard cannot substitute for that record.

Aggregate counters must still receive all observed outcomes before diagnostic selection, or the apparent failure ratio becomes a property of the retention policy. Define the denominator as observed checkout attempts, and keep retries distinguishable from distinct business checkouts in the durable record. A request-attempt failure ratio and a failed-checkout ratio can both be useful, but mixing their denominators gives a number whose meaning changes with retry behavior. State the chosen definition next to the graph.

For retained detail, begin with a compact schema: event time, observation time, checkout reference, outcome class, deployment identifier, and a reference to restricted diagnostic evidence if it exists. Keep high-cardinality checkout references in records, rather than adding them as metric dimensions. The metrics data-model specification describes attribute-based stream identity; the practical design consequence is that adding an identifier can multiply the number of distinct streams. Use bounded dimensions such as workflow stage and outcome class for the aggregate view.

| Retention decision | Signal preserved | Investigation cost |
| --- | --- | --- |
| Count all observed attempts before selection | A defined request denominator | Counters cannot reconstruct individual requests |
| Keep compact committed outcome records | Business-state reconciliation | Additional storage and access controls |
| Retain bounded failure diagnostics | Context for observed failures | A failure storm can exhaust the diagnostic budget |
| Select a small success sample | Examples of ordinary execution | Rare successful paths may have no retained detail |
| Expire verbose diagnostics early | Less accumulated detail | Older incidents require narrower conclusions |

A per-day storage target is insufficient if one noisy failure class consumes it before the incident of interest occurs. Allocate bounded diagnostic capacity by failure class or workflow stage, document the policy, and expose discarded-record counts. That makes the loss inspectable. It does not make the evidence complete.

## Make the retention decision reproducible

The following Python example is a proposed diagnostic-selection function, not a checkout implementation or a delivery guarantee. The caller must update aggregate counters and handle the business transition independently. Its inputs describe an already classified observation; the selection key identifies an attempt and should contain no raw customer payload.

```python
from hashlib import sha256


def retain_diagnostic(selection_key: str, failed: bool) -> bool:
    if failed:
        return True
    digest = sha256(selection_key.encode("utf-8")).digest()
    bucket = int.from_bytes(digest[:8], "big") % 100
    return bucket == 0
```

The function consistently selects the same key and preserves every observation classified as failed at this decision point. It does not enforce a byte budget, redact payloads, persist records, or ensure an exact one-in-100 count for a finite population. Those boundaries matter: silently turning a selection predicate into a storage guarantee would reproduce the very mistake the dashboard is supposed to uncover. A downstream capacity limit can still discard selected records, so record selection and delivery loss separately.

Hashing a reference is also not a general privacy guarantee. Keep access control, field minimization, and retention enforcement at the storage boundary; do not use this digest as justification for copying secrets or payment payloads into telemetry.

Test the behavior that changes interpretation: a failed observation is selected, the same success key gets the same decision, counters remain independent of selection, and the delivery path reports rejection. A deployment should carry a policy version with retained records so an investigator can explain why detail exists for one observation and is absent for another.

## Test the gaps between observation and durability

The hardest failures sit between state transitions. If business state commits and telemetry delivery fails, the checkout can be correct while the graph is incomplete; if telemetry announces completion before the commit, the graph can be reassuring while the checkout is incomplete. Anchor reconciliation in authoritative business records, and make the telemetry pipeline's own loss observable. An exporter acknowledgment is useful evidence about that pipeline, but its durability meaning needs an explicit contract before it can support a stronger claim.

For scheduled work, define an expected completion deadline and a tolerated delay as policy values. Missing completion should remain visible even when the process healthcheck succeeds. Record a run identifier and the interval the job actually examined, then distinguish a completed empty interval from a run that never executed. Without that distinction, an empty business-event graph can mean no demand, a stalled job, or missing telemetry.

Exercise these cases before relying on the dashboard: suppress a completion signal, reject diagnostic delivery, replay an outcome observation, and make business completion occur after request observation. The intended assertions are semantic: missing work remains visible, replay does not silently inflate distinct-checkout counts, and lost diagnostics do not masquerade as an absence of failures. Choose replay handling in the outcome layer deliberately; a short-lived in-memory set cannot support an unspecified durable deduplication promise.

During rollout, compare aggregate outcomes with reconciled business records over the same interval and explain discrepancies. Include the person who owns checkout correctness and the person who handles alerts, since a technically valid signal can still create noise if nobody knows what action follows from it. Query cost and operator attention belong in the budget alongside bytes. Neither is improved by an alert that cannot distinguish a missing job from an empty interval.

## Decide what an older incident will lose

Set separate retention windows for aggregate series, compact outcome records, and verbose diagnostics. Choose actual durations from investigation needs, privacy obligations, available capacity, and the observed delay before failures are reported; the hypothetical ingestion arithmetic above cannot determine them. Verify expiry in the storage system, including any separately retained copies covered by the policy. A configured lifetime is a policy statement until deletion behavior has been checked.

Keep less deliberately.

The proposed policy stops keeping most successful-request diagnostics and expires verbose context before the compact outcome record. When an older checkout is disputed, reconciliation may still establish whether the business transition occurred, while the request body, detailed execution path, and transient dependency context are unavailable. That is the investigation cost accepted here. Preserve the distinction in the dashboard: an outcome can be known even when its explanation has expired, and missing evidence should never be presented as proof of success.

## References

The metrics and logs data-model specifications provide the terminology for aggregate streams, attributes, event timestamps, and observation timestamps. The Python hashing reference supports the selection example. The crash-reporter reference establishes the narrower native-crash scope discussed above. Retention windows, budget allocations, and completion contracts in this note are design choices to validate against the actual checkout workflow.

## Further reading

- https://opentelemetry.io/docs/specs/otel/metrics/data-model/
- https://opentelemetry.io/docs/specs/otel/logs/data-model/
- https://docs.python.org/3/library/hashlib.html
- https://www.electronjs.org/docs/latest/api/crash-reporter
