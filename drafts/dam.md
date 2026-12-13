# Data Artifact Management (DAM)

Layer 4 — Data Governance
**draft-sato-soos-dam-02** · submitted 13 December 2026
[IETF Datatracker](https://datatracker.ietf.org/doc/draft-sato-soos-dam/) · [SOOS Stack](/stack)

---

## What's new

**-01 replaced the -00 placeholder with the full specification.** -00
established the identifier, problem statement and architecture; -01 specified
the artifact classes, the write authority model, the Governance Envelope and
a data location and usage model, including governed retrieval over ingested
documents.

**-02 makes no normative change.** It corrects one cross-document comparison
in the rationale for the data residency rule and updates sibling citations.

---

## The problem

Agentic AI systems produce, consume and transform data continuously. A booking
agent reads availability from a supplier API, produces an itinerary and records
its reasoning. A disaster response agent ingests sensor readings and produces
routing plans and situation reports. That data is not homogeneous: a supplier's
API response, a document the agent wrote, and the kernel's own audit record have
different provenance, different write authority and different retention
obligations.

No existing protocol gives agentic systems a typed taxonomy for those artifacts,
a governance envelope that travels with each one, or a defined link from each
artifact to the audit trail. Without them, a system cannot make machine-readable
claims about what data it produced, under what authority, how long it must be
kept, or what it was built from.

DAM is that governance layer. It does not specify encoding formats or storage
systems; it specifies the artifact types, the envelope fields, who may write
what, and how every artifact connects to the [GAR](/drafts/gar) provenance chain.

---

## Messages to key audiences

### IETF participants

DAM is a data-governance layer between the execution protocols (AEP, AOP, RGP)
and the audit record (GAR). It defines a DA-Type registry (`{CLASS}/{subtype}`),
a Governance Envelope with a hash committed to GAR, an append-only revision model
(a revision is a new artifact that supersedes the old one, never an in-place
change), and a narrowing rule for data residency that the kernel can check at
production time. It reuses existing mechanisms instead of adding parallel ones:
GAR's tamper evidence for kernel artifacts, RGP's trust levels and staleness
bound for ingested data, and CAP's external-classifier rule for content
screening.

### App builders

Every artifact your agent produces carries a Governance Envelope. Three fields
matter most:

- `derived_from` lists what the output was actually built from (`direct_inputs`) and what was only read for context (`context_inputs`). An honest empty `direct_inputs` with non-empty `context_inputs` is valid.
- `eod_ref` links a mission's main deliverable to the Expected Outcome Declaration made before work began, so declared and actual outcomes can be compared.
- `retention_requirement` defaults to `SESSION_SCOPED` for agent outputs. If the output is the deliverable (an itinerary, a purchase order), configure `OPERATOR_DEFINED` retention, or it will not outlive the session.

### Regulators and privacy teams

DAM makes privacy restrictions propagate. If a personal-data-bearing input has a
residency or analytics restriction, every output built directly from it must be
at least as restrictive, and the kernel checks this before the output is
committed. Data read only for context does not propagate the restriction, and
that distinction is recorded.

DAM also records whether ingested content was actually screened by a classifier
(`classifier_evaluated`), so an auditor can tell "screened and passed" from "never
screened". The tension between erasing personal content and keeping its
provenance record is named as open (OQ-DAM-05).

### Agentic AI and coding assistants

> You are producing a Data Artifact under SOOS DAM (draft-sato-soos-dam-02).
> Classify it as KGA (kernel-generated; you never write these), AGA (your own
> output) or EIA (ingested from an external resource; the kernel validates it).
> For an AGA, populate `derived_from.direct_inputs` with the `da_id`s you actually
> incorporated and `context_inputs` with those you only read; if you cannot
> attribute cleanly, leave `direct_inputs` empty rather than guessing. Set
> `eod_ref` if the artifact is a mission's primary output. Never modify an
> existing artifact: produce a new one with `supersedes` set to the old `da_id`.
> Your output's `data_residency` must be at least as restrictive as every direct
> input's.

---

## Artifact classes

| Class | What it is | Write authority | Default retention |
|---|---|---|---|
| **KGA** — Kernel-Generated Artifact | IDP records, GAR records (Session Blocks, SARs, ALEs), AEP session state, SACRs, EOD endorsements, decision rationale records | Tier 1: kernel only. No agent, operator or resource may write or delete one | `KERNEL_PERMANENT`; deletion only by legal order, recorded in GAR |
| **AGA** — Agent-Generated Artifact | Documents, reports, decisions, recommendations, itineraries, routing plans, purchase orders | Tier 2: the agent writes; the kernel logs production to GAR immediately, before the agent can suppress it | `SESSION_SCOPED` unless the operator configures otherwise |
| **EIA** — Externally Ingested Artifact | API responses, query results, file contents, sensor readings | Tier 3: the kernel validates the resource's [RGP](/drafts/rgp) trust level and declaration before the agent may use it | `SESSION_SCOPED`, or `REGULATORY_MINIMUM` where law requires longer |

A KGA's `da_id` is the identifier of the GAR record it represents; DAM does not
mint a second one. An EIA's `not_after` equals the resource's RGP staleness bound
at ingestion. An AGA passed to another agent inside the same mission stays an
AGA, and the consumer lists it in its own `derived_from`; reuse in a different
mission, under a different mandate, is open (OQ-DAM-04).

Lifecycle: `PENDING → (DRAFT) → COMMITTED → VALID → EXPIRED | SUPERSEDED | REVOKED`.
Every transition is its own GAR record. KGA never expires.

---

## The Governance Envelope

Each artifact carries `da_id`, `da_type`, provenance (producing session, agent
XPID, mandate), `access_policy` (a Cedar policy reference), temporal validity,
`retention_requirement`, `lifecycle_state`, and, where applicable, `supersedes`,
`eod_ref`, `classifier_evaluated`, `derived_from`, `retrieval_derivation`,
`external_disclosure` and `data_residency`.

The SHA-256 hash of the envelope is written to GAR when the artifact first
becomes `VALID` and recomputed on every later transition; a mismatch is the
auditor's signal of tampering.

**Data residency narrowing.** An AGA's `data_residency` must be at least as
restrictive as the most restrictive among its `direct_inputs`: analytics
eligibility can only be lost, retention can only shorten, anonymization delay
can only lengthen, and a jurisdiction restriction always carries forward. The
check happens before the producing transition is written (AEP Step 4a).

**External disclosure.** `external_disclosure` distinguishes output delivered
back to the human principal from output sent to a third party outside the
mission's governance chain.

---

## Governed retrieval over documents

DAM's answer to retrieval-augmented generation. When an agent searches within a
large ingested document rather than consuming it whole, each retrieved passage
is itself a governed artifact (`EIA/RETRIEVED_PASSAGE`) with a single parent
document. Unlike a vector store, every passage carries provenance, retention and
lineage. DAM does not specify chunking, embeddings or similarity search; it
governs the result:

1. The parent must exist and be `VALID`.
2. The requester must be authorized to read the parent under its `access_policy`.
3. Each passage is screened by the configured classifier on its own: a document that passed as a whole can still contain a planted clause designed to be retrieved (retrieval poisoning).
4. Only then is the passage minted. Its residency is the parent's, and it cannot outlive the parent.

A request that fails any of steps 1 to 3 leaves nothing written.

---

## Use cases

**Supplier data in a booking mission.** The agent ingests availability from a
supplier API (EIA), builds an itinerary (AGA) listing that EIA as a direct input,
and delivers it to the traveller. If the supplier data carried a residency
restriction, the itinerary carries it too. If a poisoned API response leads to a
denied action, GAR shows which specific EIA was a direct input.

**Contract review with retrieval.** An agent searches a long contract for
termination clauses. Each passage is screened, carries the contract's residency
restriction, and is linked to the summary the agent produces, so an auditor can
see exactly which passages the summary relied on.

---

## Open issues

- **OQ-DAM-01:** sub-type registries for AGA and EIA (the KGA list is registered).
- **OQ-DAM-04:** reuse of an AGA in a different mission, under a different mandate.
- **OQ-DAM-05:** separating purgeable content from permanent provenance for right-to-erasure requests (SOV's Zone A/B split is the likely pattern).
- Resolved in -01: EIA poisoning defense (OQ-DAM-02) and AGA-to-EOD linkage (OQ-DAM-03).

---

## SOOS stack context

DAM sits at Layer 4 — Data Governance, above GAR and below AEP, AOP and RGP. It
depends on GAR (provenance chain, Session Blocks), KEE-1 (enforcement boundary
for kernel-only writes) and RGP (trust levels, staleness bound). AEP Step 4a
enforces DAM's lineage and residency checks at the moment an action produces an
artifact.

Related drafts: [GAR](/drafts/gar) · [AEP](/drafts/aep) · [AOP](/drafts/aop) · [RGP](/drafts/rgp) · [CAP](/drafts/cap) · [SOV](/drafts/sov) · [KEE-1](/drafts/kee)

---

## Contribute

- [File an issue on GitHub](https://github.com/soosproject/soos-drafts/issues)
- [IETF Datatracker](https://datatracker.ietf.org/doc/draft-sato-soos-dam/)
- [Full SOOS stack](/stack)
- Contact: [tomsato@myauberge.jp](mailto:tomsato@myauberge.jp)
