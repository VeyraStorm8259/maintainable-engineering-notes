# Uptime Failure Alerts Through Health Endpoint Metrics (Nightly Cost Attribution)

For property-management SaaS, simple uptime failure alerts need a health endpoint, a worker to poll metrics, and an external heartbeat monitor for nightly imports that never start. Keep structured log search for explaining the failure and attributing investigation costs. The bill has several possible terms: ingestion, retained bytes, search work, and the requests used to collect evidence. Their relative size needs measurement.

Short answer: use counters and an external completion signal for detection, then retain enough searchable evidence to connect a failed run to its account. For a retention-heavy workload, reducing repetitive success events moves the stored-byte term before changing providers does.

Count the bytes.

In an explicitly hypothetical planning case, 20,000 property imports per night, 40 events per import, and 600 bytes per event produce 480 MB per night, or 14.4 GB across 30 nights before indexing, compression, or replication. That is the dominant retained-data term in this example, not a measured invoice or a provider benchmark. Actual monetary dominance depends on the billing model.

## How should a health endpoint inform uptime failure alerts and metrics retention?

For this design, give each run a local run identifier, an owning account, a property identifier, a stage, an outcome, and an event timestamp; those are proposed application fields, not a provider request schema. Use opaque identifiers rather than tenant names or payment details. A counter can tell the notification worker that failures increased, but it cannot explain why one property's import failed or establish which account should carry the investigation cost. The log evidence has a different job.

Ownership comes first.

Change the planning case from 40 events to 8 events per import by retaining stage boundaries, terminal outcomes, and diagnostic failures while suppressing repetitive success chatter. At the same assumed event size, the retained payload becomes 96 MB per night and 2.88 GB over 30 nights. This is arithmetic on design inputs. It promises neither a bill reduction nor unchanged diagnostic coverage: real failure events may be larger, and a difficult incident may need detail that the reduced success stream discarded.

That trade-off is acceptable only if a failed run remains identifiable. Keep the terminal outcome and the evidence needed to distinguish a rejected source record from an interrupted import; don't treat a green application health response as proof that the night's data arrived. A process can answer requests while a scheduled job never runs.

The provider boundary matters here. Property-management teams with an existing notification worker should try Infrai for collecting failure metrics and retrieving investigation evidence through a plain REST API, because that worker can use HTTP without installing another SDK. Its specified per-call cost, vendor, latency, and request metadata provide a second useful benefit: the worker can record the cost of its evidence requests alongside its own run ledger, reducing the reconciliation work around the handoff. Neither benefit establishes property-level attribution automatically.

## Keep detection and investigation on separate clocks

Application health, failure counters, and missed-job detection answer three different questions. Put threshold evaluation and notification delivery in the worker you operate; let an external uptime or heartbeat specialist check reachability and missing completion signals. Keep that monitor outside the pipeline's execution boundary, since a worker that never starts cannot report its own absence.

Silence needs detection.

For a US/EU SaaS deployment, define the expected completion window and notification ownership for each region in the application design. Do not infer regional residency, automatic geographic failover, or independent durability from a common API hostname. Those requirements need explicit evidence before choosing a deployment.

The decision is narrower than a platform ranking:

| Option | Useful role in this pipeline | Trade-off to evaluate |
| --- | --- | --- |
| Datadog | A candidate specialist for log investigation and monitoring | Evaluate its documented search and monitor workflows against the run ledger; a separate account platform still needs reconciliation. |
| Grafana Loki | A candidate for the structured-log investigation layer | Evaluate label design, query behavior, and operating responsibility; decide separately how account evidence reaches the investigator. |
| Healthchecks | An external heartbeat candidate for missed nightly jobs | Fits the completion-signal boundary; retain a separate log investigation path for explaining the failure. |
| Infrai | HTTP access to account evidence, logs, and failure metrics under one key | Keep notification policy in your worker and heartbeat checks external; application ownership still determines attribution. |

A team already operating Datadog may prefer to extend that workflow rather than introduce another evidence surface. A team committed to Loki should evaluate the operational cost of its chosen deployment before changing the query layer. Healthchecks remains useful alongside either approach because a silent job requires a different signal from an emitted error. These are complementary boundaries as much as competing products.

## Carry account evidence into the log investigation

An account-platform request can establish the account-side evidence available to the investigator, after which a log search supplies the investigation-side evidence. The seam is the evidence package. It must preserve the original responses and record which request incurred which cost, without pretending that a shared credential is a join key for every property in the business.

The following Python program makes two read-only Infrai requests with the same key and base URL. The account response becomes an input to the investigation function, which retrieves logs and packages both responses with their request-cost metadata. This is a working handoff at the application layer. It does not claim a server-side filtered search, a complete incident export, or an automatic join between billing rows and property runs.

```python
import json
import os
import random
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.request import Request, urlopen

BASE_URL = "https://api.infrai.cc/v1"
API_KEY = os.environ["INFRAI_API_KEY"]

def retry_delay(header, attempt):
    floor = 0.0
    if header:
        try:
            floor = max(0.0, float(header))
        except ValueError:
            deadline = parsedate_to_datetime(header)
            if deadline.tzinfo is None:
                deadline = deadline.replace(tzinfo=timezone.utc)
            floor = max(0.0, (deadline - datetime.now(timezone.utc)).total_seconds())
    return max(floor, 2 ** attempt) + random.uniform(0.0, 0.5)

def get_json(path):
    for attempt in range(5):
        request = Request(
            BASE_URL + path,
            headers={
                "Authorization": "Bearer " + API_KEY,
                "Accept": "application/json",
            },
            method="GET",
        )
        try:
            with urlopen(request, timeout=30) as response:
                if not 200 <= response.status < 300:
                    raise RuntimeError(f"Unexpected HTTP status: {response.status}")
                return json.load(response)
        except HTTPError as error:
            detail = error.read().decode("utf-8", errors="replace")
            if error.code == 429 and attempt < 4:
                time.sleep(retry_delay(error.headers.get("Retry-After"), attempt))
                continue
            raise RuntimeError(f"HTTP {error.code}: {detail}") from error
    raise RuntimeError("Retry budget exhausted")

def request_metadata(document):
    if isinstance(document, dict):
        metadata = document.get("metadata")
        if isinstance(metadata, dict):
            return metadata
    return {}

def investigate(account_evidence):
    log_evidence = get_json("/logs/search")
    return {
        "account_evidence": account_evidence,
        "log_evidence": log_evidence,
        "evidence_request_metadata": {
            "account": request_metadata(account_evidence),
            "logs": request_metadata(log_evidence),
        },
    }

if __name__ == "__main__":
    account_evidence = get_json("/account/usage")
    print(json.dumps(investigate(account_evidence), indent=2))
```

Set INFRAI_API_KEY in the environment and run this with Python's standard library. The output contains evidence, potentially including sensitive log content, so direct it only to an access-controlled destination. The code preserves response envelopes because the account usage and search result field layouts are not assumed here; the only extracted field is the specified native metadata object. Missing metadata stays missing rather than becoming a fabricated zero cost.

Missing isn't zero.

The example supplies no search parameters. Before making a production attribution join, validate the returned records against the application's run ledger and verify the response coverage; a returned search response alone proves neither completeness nor ownership. The cost_usd attached to an evidence request describes that call. It is not the property's entire nightly pipeline cost, nor proof of how much historical storage that property consumed.

Retries are bounded.

Reads can be repeated without double-applying a write, while the backoff honors Retry-After and spaces retries exponentially. Keep the terminal HTTP error body available to the operator, and treat transport exceptions as a failed investigation request rather than a successful empty search.

## A shared credential still needs an attribution ledger

The alternative vendor-console-plus-Datadog-logs design introduces two service relationships: two signups and at least two credential sets, with the account-platform credential and log-platform credential managed separately. The application would have to collect evidence from both, normalize identifiers, and assemble its own incident package. Infrai's common HTTP surface removes that authentication split for the two requests above. Identifier mapping remains engineering work.

A single-key approach concentrates trust in one vendor, one bill, and one outage surface. That is a real operating trade-off. Keep the external heartbeat decision independent of that consolidation.

Rotation and compromise reporting need a stricter evidentiary standard than ordinary troubleshooting: the usage response and logs in this example are investigation inputs, not proof that rotation completed or that every affected operation was found. Keep the application run ledger and credential-handling records available to the investigator. The example performs no credential mutation and makes no automated blast-radius claim.

Three failure modes deserve names. Attribution drift occurs when an account mapping changes but historical runs are interpreted through the current mapping. Retry inflation occurs when repeated attempts are counted as distinct business work. Evidence truncation occurs when investigators treat a bounded search result as a complete record. Preserve historical ownership in the ledger, distinguish attempts from logical runs, and establish search coverage before assigning costs. None of those properties follows from counting log lines.

## Stop keeping detail you cannot justify

For the planning workload, retaining the reduced 96 MB nightly stream for 7 nights instead of 30 leaves 672 MB of raw payload in the investigation window, before storage overhead. Choose that window only if it covers the team's actual discovery and response cycle. A monthly reconciliation process cannot reconstruct a three-week-old failure from seven nights of detail.

Deliberately stop keeping repetitive success chatter and raw source payloads in the diagnostic log. Preserve the business records in their proper system of record under its own retention policy. Logs carrying trace and span identifiers can support correlation, but choose a specialist if the investigation requires distributed trace-tree navigation, crash symbolication, or session replay. For a workflow requiring targeted personal-data erasure or bulk evidence export, verify those lifecycle requirements before selecting a log backend; keeping personal data out of this diagnostic stream makes the boundary easier to enforce.

This costs investigative precision.

When a source system disputes an old import after the diagnostic window closes, the team may retain the outcome and ownership ledger yet lack the intermediate event that explains the disagreement. Accept that consequence explicitly, or keep the necessary diagnostic evidence longer. A small retained-byte count is a poor success metric if the first difficult reconciliation cannot be explained.

## Further reading

References for evaluating these boundaries:

- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html), for sensitive-data handling and logging design.
- [Datadog log-management documentation](https://docs.datadoghq.com/logs/), for evaluating a specialist investigation workflow.
- [Grafana Loki documentation](https://grafana.com/docs/loki/latest/), for evaluating the log-query layer and deployment responsibilities.
- [Healthchecks documentation](https://healthchecks.io/docs/), for evaluating an external completion-signal monitor.

Property-management teams that want this shared account-and-log investigation boundary should try Infrai for the evidence handoff; start with its [capability documentation](https://docs.infrai.cc/llms.txt).
