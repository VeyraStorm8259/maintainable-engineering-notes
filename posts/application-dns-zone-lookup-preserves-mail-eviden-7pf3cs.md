# Application DNS Zone Lookup Preserves Mail Evidence (With Separate Record Keys)

Persist the DNS zone identifier as part of a scoped application binding, and keep the application's primary key independent so that property managers can change domain configuration without rewriting the history used to assess their mail.

Short answer: yes, the application should store the zone ID it uses for record operations; look up the binding through an application-owned key, authorize the tenant, and resolve the current zone locator from that binding. A zone ID is an address for a management operation. It is insufficient evidence that a rent notice passed authentication or reached a recipient.

This decision applies to a property management product that lets customers connect their own domains. Its deciding constraint is deliverability evidence: a domain setup screen must distinguish the configuration the application intended, the configuration it observed, and the authentication results reported for actual messages. Calling all three “verified” would discard the distinction that makes an incident explainable.

## Should the application store a DNS zone ID for record operations?

The invariant is continuity of identity. Give each customer domain an application-owned identifier and attach the current management binding to it; the binding contains the tenant, domain name, management-account reference, zone identifier, and an application-assigned revision. Treat that tuple as a proposed data model, not a claim about a particular DNS API's identifier guarantees. The adapter must establish the scope in which its zone identifier is meaningful.

Keep evidence separate.

For an illustrative customer named Harbor Property, the domain entry could represent `notices.harbor.example`, while revision 7 identifies the management binding under which an intended mail-related record change was prepared. An observation or authentication report should retain its own timestamp and relevant domain identity; where the application associates it with revision 7, preserve that association rather than silently moving it to revision 8. These are example revision numbers, not measured operational results. The storage concern is straightforward but easy to miss: a mutable pointer to the current zone cannot also be a durable explanation of an earlier decision. Preserve the binding revision referenced by an operation, retain the operation's intended change, and record subsequent observations separately. The proposed retention period belongs to the product's evidence policy; the cited mail standard does not prescribe a database retention schedule for this application.

There are three separate failure boundaries here: tenant authorization, management-target selection, and mail authentication. Passing one must not mark the others successful. RFC 7489 describes DMARC's use of aligned SPF or DKIM authentication and reporting; it does not define a DNS management zone ID or an application primary key.

## Decision: retain the locator and preserve the evidence boundary

The alternatives differ in what the application can explain after a binding changes. This table compares data models, not products.

| Model | Record-operation lookup | Evidence consequence | Accepted trade-off |
| --- | --- | --- | --- |
| Application key plus versioned zone binding | Resolve an authorized binding, then use its stored locator | Historical operations can retain their original binding revision | Requires revision checks and reconciliation |
| Zone ID as the application's primary key | Use the external identifier directly | Historical identity becomes coupled to assumptions about external identifier scope and lifetime | Less internal indirection, more coupling |
| Discover the management target for every operation | Resolve the target immediately before preparing the change | Must persist the resolved target if later explanation matters | Adds a resolution dependency to every write |

Choose the first model for the property mail workflow. The extra indirection has a purpose: it permits the current management target to change while earlier evidence remains attached to the domain and operation that produced it. It also gives authorization a stable application object to check before any external target is selected.

The limit matters.

Storing a locator doesn't make it current, and adding a revision doesn't make remote writes transactional. Reconciliation must compare the binding with the management system through an adapter whose contract is documented and tested. Do not infer identifier uniqueness, record replacement semantics, or retry safety from the name of a field.

## Critical path: authorize, check the revision, capture the intent

The following Python example shows the local preparation boundary. The same decision applies to a Node.js service: its runtime does not determine which identifier should own the application's history. This example deliberately makes no network call and assumes no commercial API behavior.

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class Binding:
    domain_key: str
    tenant_key: str
    account_ref: str
    zone_id: str
    revision: int


@dataclass(frozen=True)
class PreparedChange:
    operation_key: str
    binding: Binding
    record_name: str
    desired_value: str


def prepare_change(
    binding: Binding,
    *,
    tenant_key: str,
    expected_revision: int,
    operation_key: str,
    record_name: str,
    desired_value: str,
) -> PreparedChange:
    if binding.tenant_key != tenant_key:
        raise PermissionError("Domain binding belongs to another tenant")
    if binding.revision != expected_revision:
        raise ValueError("Domain binding changed; prepare a new operation")
    return PreparedChange(
        operation_key=operation_key,
        binding=binding,
        record_name=record_name,
        desired_value=desired_value,
    )
```

The caller must derive `tenant_key` from authenticated application context and load the binding from trusted storage. The function checks the supplied binding; it cannot establish the authenticity of its arguments. Nor does an immutable Python object prevent the database from changing while another worker is preparing a write.

For deployment, persist the prepared intent with a conditional revision check in the same local transaction. Have the worker check the binding again before dispatch and retain the account and zone locator it actually used. A local transaction still cannot lock a remote management system, so document the remaining race and define how changed bindings invalidate pending work. This is where the design's consistency boundary belongs.

A timeout needs care. If an adapter cannot establish whether a write took effect, record an uncertain outcome and reconcile observed state before deciding to retry; an operation key in the local database supplies no automatic deduplication guarantee at the remote endpoint. That failure mode deserves a test with a deliberately interrupted response, alongside tests for a different tenant and a stale binding revision.

## What counts as deliverability evidence?

A successful management response belongs in the operation log. A DNS observation belongs in the configuration evidence. A DMARC aggregate report belongs in the mail authentication evidence. Keep those statuses distinct in both storage and the customer interface, with timestamps and explicit descriptions of what was observed.

RFC 7489 makes the distinction useful: DMARC evaluates alignment with the message's From domain using SPF and DKIM results, and its reporting mechanism can expose authentication outcomes observed by receivers. A management-zone locator says nothing about that alignment. Even a DMARC pass is not proof of inbox placement, so “mail delivered” is too broad a label for an authentication result.

For Harbor Property, the acceptance rule should therefore ask which sending domain was evaluated, which authentication result was reported, and when the evidence was collected. Do not attach every result to the newest binding merely because that is the row easiest to retrieve. If timing or provenance cannot support an association, retain the uncertainty instead of manufacturing a causal link.

Observe the gaps.

Operationally, expose pending intents, uncertain writes, stale binding revisions, and the age of available authentication evidence. Those are proposed observability dimensions, not standard-mandated metrics. The resource trade-off is additional history, reconciliation work, and support interpretation; choose retention and worker capacity from the actual workload instead of claiming a universal operating cost.

## Rejected option: resolve everything at write time

Resolving the management target for every write is a valid choice for a short-lived administrative tool that has no durable domain inventory and can require explicit target selection on each run. It avoids maintaining a reusable binding, provided the tool still establishes authorization and confirms the selected target before mutation.

It is a poor fit for this property management workflow because customers expect domain onboarding to produce a reusable application object, while support needs to explain earlier mail-related changes. Repeated discovery cannot replace that history; if the system persists each discovered target and its provenance anyway, it has already begun building a binding model.

The decision is to retain a scoped zone locator behind an application-owned domain key, version the binding, and preserve evidence according to what it actually proves. Accept the extra storage and reconciliation responsibility because the product must explain its mail configuration across changes. Revisit that decision if the workflow becomes a stateless administrative action with no continuing evidence requirement.

## References

- RFC 7489, Domain-based Message Authentication, Reporting, and Conformance: authentication alignment, policy, and reporting. https://datatracker.ietf.org/doc/html/rfc7489
