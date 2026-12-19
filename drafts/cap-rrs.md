# CAP Regulation Record Schema

Layer 3 — Governance
**draft-sato-soos-cap-rrs-04** · submitted 13 December 2026
See this URL for full draft protocol [Datatracker](https://datatracker.ietf.org/doc/draft-sato-soos-cap-rrs/)
See [SOOS Stack](/stack) implementation

---

## What's new in -04

-04 extends the Regulation Record beyond prohibitions and permissions, because most operative provisions in public law, and nearly all of disaster-response law, **grant a power to a specific office holder** rather than forbid or permit an action in general.

- **Rule types (§4.9).** An explicit `rule_type`: prohibition, permission, obligation, `authority_grant`, definition, organization or `procedure_ref`, with compilation rules for each (§5.6) and a five-level modality shared with operational records ([CAP-RRS-OP](https://datatracker.ietf.org/doc/draft-sato-soos-cap-rrs-op/)). Human-judgment conditions ("when the mayor deems it necessary") are a field type an agent cannot assert: they come only from a HEM decision or a standing record.
- **Public bodies and offices.** Organization records for provisions that create bodies and offices (§4.9.7); substitution entries for who acts when an office holder cannot (§4.9.8); standing records for determinations an office holder makes in advance (§4.9.9); delegations to subordinate instruments (§4.12).
- **Verification suite (§4.10).** The endorsing authority runs concrete scenarios with intended outcomes against the compiled policy and signs them with the record, so a regulator can confirm the encoding reflects the provision's design intent.
- **Extraction provenance (§4.11).** Records drafted with machine assistance log every machine-proposed field; legal identifiers must come from the official publication interface, **never from a language model**.
- **Statute-Primacy timing corrected (§10.1).** An amendment is detected when promulgated, but the affected policy is suspended **when the amendment takes effect**, so policies encoding law still in force are not switched off in between. The LRI gains an `enforcement_schedule` and per-co-endorser signatures (`co_endorsement_claims`).
- **Pattern and budget conditions.** Tier 1 pattern-before-threshold detection is narrowed (formal verification remains open), and Tier 3 budget accumulation uses an explicit aggregation window and source, closing a request-versus-settlement race. Both use four trajectory operators: `formerly`, `count_within`, `count_distinct_within`, `sum_within`. Matching on allowed actions uses GAR's new `soos.cap.cedar_action` span attribute.
- **Standards alignment.** Vocabulary aligned with OASIS LegalRuleML (Appendix D); a generic Akoma Ntoso LRI profile (§9.8) beside the e-LAWS, ELI and USLM profiles; ECLI for court judgments; a first-cut rule for selecting records across jurisdictions (§13.2). The description of OSCAL is corrected (see below).
- **Corrections.** The APPI example is Article 18 (purpose of use), not 17, with Law ID `415AC0000000057`; Japan examples follow the [CAP-RRS-JP](/drafts/cap-rrs-jp) profile. `cap-rrs-01` records remain valid.

---

## The problem

Constitutional prohibitions encoded by CAP need to come from somewhere. The prohibition tier model is only as useful as the process for turning actual legal text into a Cedar policy that a kernel enforces. Without a standard schema for that encoding, every jurisdiction, operator, and compliance team produces bespoke formats that cannot be verified, composed, or audited across deployments.

CAP-RRS defines the schema for a Regulation Record: the machine-readable artefact that encodes a legal prohibition as a kernel-enforceable Cedar policy. Not as a compliance checklist. As a signed, versioned, SCITT-transparent record that any conforming SOOS implementation can load, verify, and enforce — with a complete provenance chain from statute to Cedar policy to kernel evaluation.

**The design premise:** if law is to govern AI at runtime, it must be expressed in a format that the kernel reads. CAP-RRS is that format.

---

## Messages to key audiences

### IETF Working Groups

CAP-RRS is directly relevant to the SCITT working group. A Regulation Record is a domain-specific application of SCITT transparency principles: the legal prohibition is the claim, the issuing authority is the SCITT issuer, and the inclusion proof anchors the record in the Constitutional Mandate Registry (CMR). CAP-RRS extends the SCITT supply chain transparency model to the legal compliance domain — where the "supply chain artefact" is a statutory prohibition.

Version -03 fixes a defect that matters directly to SCITT: -02's `CATALOG_VERSION_CONFLICT` event schema specified a `resolution` field that started null and was populated later — an in-place mutation of an already-committed GAR entry, inconsistent with any SCITT inclusion proof anchored over it. This was the root specification of a pattern that had already been found and fixed downstream, in both GAR and CAP, without anyone tracing it back to its source. -03 fixes it here, at the schema's origin: resolution of both `CATALOG_VERSION_CONFLICT` and `INTERPRETATION_SUPERSEDED` is now a new event (`CATALOG_VERSION_CONFLICT_RESOLVED` / `INTERPRETATION_SUPERSEDED_RESOLVED`) that references the original via `resolves_event_id`, never a mutation of it.

CAP-RRS is also relevant to the SACM working group, whose security assessment and continuous monitoring frameworks align with the Regulation Record's mandate for version control and audit trail.

To engage on CAP-RRS: [IETF Datatracker](https://datatracker.ietf.org/doc/draft-sato-soos-cap-rrs/) · file issues at [GitHub](https://github.com/soosproject/soos-drafts)

### App builders

If you are building an agentic AI system that operates under legal constraints, the absence of a standard regulation encoding format means your compliance team maintains a bespoke mapping from law to system prompt — a mapping that is invisible to auditors, unverifiable by regulators, and undiscoverable to the kernel.

CAP-RRS closes this gap by specifying the Regulation Record schema: a structured, signed artefact that maps a specific legal provision to a specific Cedar policy, with a version history, an issuing authority, a jurisdiction tag, and a SCITT inclusion proof. The kernel loads the Regulation Record and enforces the Cedar policy. The chain from statute to enforcement is machine-readable end-to-end.

Without CAP-RRS: compliance is a document. With CAP-RRS: compliance is a kernel-loaded, Cedar-evaluated, GAR-audited enforcement record.

CAP-RRS also owns the Tier 3 resource-policy lifecycle: what happens when an agent's mission is going to run over its resource budget. Rather than a hard stop mid-task, the GEC builds an Execution Options Package — the viable Natural Breakpoints the agent could stop at, and the recourse options (scope reduction, a commercial upgrade, waiting for budget reset) — and routes it to the human principal. If the budget is exhausted mid-mission rather than caught in advance, the GEC commits to finishing the next declared Natural Breakpoint before it stops, so your agent never leaves a half-finished result behind. See "Tier 3 resource policies and Natural Breakpoints" below.

[TypeScript example →](https://github.com/soosproject/soos-examples/tree/main/tier2/cap-rrs)

### Regulators and legal teams

CAP-RRS is the technical mechanism by which a legal prohibition becomes an AI enforcement specification. The schema is designed around two worked examples: Japan's APPI Article 18 (purpose limitation for personal information; Article 17 before the 2021 renumbering) and FIEA Article 38 (suitability obligation for financial instruments). These examples were chosen because they represent the two most common regulatory prohibition patterns — data handling restrictions and duty-of-care obligations — and Japan's regulatory framework has moved to provide specific AI governance guidance.

The RFC Only procedure in CAP provides an additional path for regulations that cannot be published in full: the Regulation Record is signed and loaded as a Tier 0-A policy without the rule text appearing in PTD queries. The existence of the prohibition is verifiable; the text is available only to authorised audit parties.

For collaboration on jurisdiction-specific Regulation Record encoding: [tomsato@myauberge.jp](mailto:tomsato@myauberge.jp)

### Government

CAP-RRS is the mechanism by which a jurisdiction's regulatory prohibitions become enforced at the AI kernel layer. The founding period of the Constitutional Mandate Registry (CMR) is the window in which jurisdictions can shape the schema — the fields, the tier assignments, the SCITT profile — before it becomes the de facto standard for regulation encoding across conforming SOOS deployments.

Jurisdictions that encode their regulations in CAP-RRS format gain three things: machine-verifiable enforcement (the Cedar policy is evaluated by the kernel before every action), version-controlled provenance (every change to a Regulation Record is tracked and auditable), and cross-deployment consistency (the same record, loaded in any conforming SOOS kernel, produces the same enforcement result).

For collaboration on jurisdiction-specific regulation encoding: [tomsato@myauberge.jp](mailto:tomsato@myauberge.jp)

### Agentic AI and coding assistants

**What to tell your coding assistant:**

> "I need to implement SOOS CAP-RRS (CAP Regulation Record Schema, draft-sato-soos-cap-rrs-04). This is an IETF protocol that defines the schema for encoding legal prohibitions as machine-readable Regulation Records. A Regulation Record maps a specific legal provision to a Cedar policy, assigned to a CAP prohibition tier, and carries an authority_source block conforming to the Law Reference Interface (LRI) — a jurisdiction-neutral schema with profiles for Japan (e-LAWS), the EU (ELI), and the US (USLM). Records are signed by an issuing authority and optionally anchored in a SCITT transparency log (CMR). The RFC Only procedure allows Tier 0-A encoding without publishing rule text. When a statute is amended or its interpretation is superseded, the GEC raises a CATALOG_VERSION_CONFLICT or INTERPRETATION_SUPERSEDED event, suspends the Cedar policy, and escalates to HEM; resolution is always a new, separate GAR event (CATALOG_VERSION_CONFLICT_RESOLVED / INTERPRETATION_SUPERSEDED_RESOLVED) referencing the original via resolves_event_id — never a mutation of the original entry. CAP-RRS also owns Tier 3 resource-policy escalation: HEM_TIER3_ANTICIPATORY (pre-mission, Class 8) and HEM_TIER3_OBSERVED (mid-mission, Class 9) both hand the human principal an Execution Options Package of viable Natural Breakpoints and recourse options rather than a bare budget warning."

**Key schema fields:**

| Field | Type | Description |
|---|---|---|
| `record_id` | string | Unique Regulation Record identifier |
| `jurisdiction` | string | ISO 3166-1 alpha-2 jurisdiction code |
| `statute_reference` | string | Human-readable citation (e.g. "APPI Art. 17") |
| `statute_uri` | URI | Canonical URI of the statutory text |
| `prohibition_tier` | enum | TIER_0A / TIER_0B / TIER_1 / TIER_2 |
| `cedar_policy_id` | string | ID of the Cedar policy that enforces this record |
| `cedar_policy_text` | string | Full Cedar policy text (omitted under RFC Only) |
| `issuing_authority` | string | Identity of the body that produced this record |
| `record_version` | string | Semantic version of this Regulation Record |
| `effective_date` | string | ISO 8601 date from which the record is enforceable |
| `scitt_inclusion_proof` | object | SCITT CMR inclusion proof (if registered) |
| `rfc_only` | boolean | True if rule text is withheld under RFC Only procedure |
| `authority_source` | object | LRI block: law_id, article_ref, version_identifier, endorsement |
| `resolution_basis` | string | Legal character of an endorsement — statute_clear / interpretive_ruling / internal_conflict_resolution / cross_statute_coordination |
| `resolves_event_id` | string | On a *_RESOLVED event, the entry_id of the conflict event it resolves (never mutates) |

**Worked example — APPI Article 18(1) (purpose limitation), abridged from §4.8.4:**

```json
{
  "record_id": "jp.appi.415AC0000000057.art18.p1",
  "schema_version": "cap-rrs-02",
  "rule_type": "prohibition",
  "tier": "1",
  "jurisdiction_scope": { "territories": ["JP"], "legal_system": "CIVIL" },
  "legal_source": {
    "instrument_code": "APPI",
    "article": "Article 18(1) -- Restriction by Purpose of Use",
    "official_url": "https://laws.e-gov.go.jp/law/415AC0000000057"
  },
  "operative_clause": "A business operator handling personal information must not handle personal information beyond the scope necessary to achieve the specified purpose of use without obtaining the consent of the principal.",
  "agent_check": {
    "trigger": { "action_scope": ["Action::data_processing::*", "Action::data_use::*"] },
    "required_context_fields": [
      { "field_name": "declared_purpose", "source": "IDP_CONTEXT", "required": true },
      { "field_name": "requested_purpose", "source": "IDP_CONTEXT", "required": true },
      { "field_name": "principal_consent_obtained", "source": "IDP_CONTEXT", "required": false }
    ]
  },
  "authority_source": { "law_id": "415AC0000000057", "...": "see the Japan LRI profile" }
}
```

The record is endorsed by the authority the LRI profile designates (for APPI, the Personal Information Protection Commission), not by the publisher.

---

## Core technology

**Problem:** Legal prohibitions are expressed in natural language. AI enforcement is expressed in Cedar policies. There is no standard for the translation artefact that bridges the two — what fields it has, how it is signed, who issues it, how it is versioned, and how a regulator can verify it is what it claims to be.

**Mechanism:** CAP-RRS defines the Regulation Record schema: a signed, versioned JSON document that maps a legal citation to a Cedar policy, assigns it to a CAP prohibition tier, identifies the issuing authority, and optionally anchors it in the SCITT-based Constitutional Mandate Registry (CMR). The kernel loads Regulation Records at deployment; Cedar evaluates the policy on every relevant action.

**Output:** A machine-readable, SCITT-transparent Regulation Record — statute citation, Cedar policy, tier assignment, issuing authority signature, version history — that proves a specific legal prohibition is being enforced by a specific kernel configuration.

**Who verifies it:** Regulators, compliance auditors, and legal teams who need to prove that a specific statutory prohibition was enforced on a specific agent action — not that a policy was in place, but that the specific law was translated faithfully and evaluated correctly.

---

## The Regulation Record lifecycle

| Stage | Action | Artefact |
|---|---|---|
| **Retrieve** | Legal identifiers and text taken from the official publication interface (never a language model) | `authority_source` fields |
| **Draft** | Publisher drafts the record; machine-proposed fields are logged (§4.11) | Draft Regulation Record with extraction provenance |
| **Review** | Publisher's legal review: statute-to-Cedar fidelity | Review record in audit trail |
| **Verify** | Designated authority runs the verification suite against the compiled policy (§4.10) | Scenarios with intended outcomes |
| **Endorse** | Designated authority (and any co-endorsers) signs | Endorsed Regulation Record |
| **Register** | CMR inclusion — SCITT inclusion proof added | SCITT-transparent Regulation Record |
| **Load** | Kernel loads record at deployment or update | Cedar policy active; record_id in kernel manifest |
| **Evaluate** | Kernel evaluates Cedar policy on every relevant action | GAR record references regulation_record_id on DENY |
| **Update** | Statutory change triggers new record version | Prior version retained; new version supersedes |

---

## Worked examples — Japan regulatory encoding

The two worked examples below use Japan's e-LAWS system, but the underlying Law Reference Interface (LRI) is jurisdiction-neutral: this document also defines LRI profiles for the EU (ELI, the European Legislation Identifier) and the US (USLM, United States Legislative Markup), and -04 adds a generic profile for jurisdictions publishing in Akoma Ntoso. A jurisdiction with a stable law-publication system and a versioned law identifier can implement its own LRI profile.

**APPI Article 18 — Purpose Limitation (Tier 1)**

Japan's Act on the Protection of Personal Information (APPI) Article 18(1) (Article 16 before the 2021 renumbering; Article 17 is now the specification of purpose) requires that personal information not be handled beyond the purpose of use without consent. CAP-RRS encodes this as a Tier 1 prohibition: the principal can define the stated_purpose within the mandate, but the Cedar policy enforces that the agent's actual data processing action must match the stated purpose. A CEDAR_DENY on this policy produces a GAR record citing `jp.appi.415AC0000000057.art18.p1`.

**FIEA Article 38 — Suitability Obligation (Tier 0-B)**

Japan's Financial Instruments and Exchange Act Article 38 prohibits solicitation of financial instruments unsuitable for the customer's risk profile and financial situation. CAP-RRS encodes this as a Tier 0-B operator-locked prohibition: the operator defines the suitability parameters at deployment, and the Cedar policy enforces that no recommendation action proceeds without a verified suitability assessment. The prohibition cannot be lifted by principal instruction at runtime.

---

## How this works in practice

A Regulation Record does not enforce itself. It is the artefact that makes enforcement possible — by expressing a legal obligation in a format the kernel reads, versioning it against the statute it encodes, and producing a tamper-evident audit record every time it governs an agent action. The full chain from law to audit record has four stages.

### Stage 1 — From statute to Regulation Record

A legal team identifies a statutory prohibition and translates it into a Cedar policy. The translation is not mechanical — it requires legal judgment about what the provision means and how it applies to AI agent actions. The Regulation Record captures both the translation (the Cedar policy text) and its provenance (the statute citation, the version of the law the policy was certified against, the identity and authority of the body that endorsed it).

The **Law Reference Interface (LRI)** is the schema that makes this provenance machine-readable. Every Regulation Record carries an `authority_source` block that identifies: which law, which article, which statutory version, when the endorsement was made, and who made it. Any jurisdiction with a stable law publication system — a government URI for each statute, a versioned XML schema — can implement the LRI for their legal corpus. The endorsement is signed; the signature is the machine-readable assertion that the Cedar policy correctly encodes the statute.

When a provision is internally ambiguous or conflicts with another provision, the endorsement carries a `resolution_basis` field that records the legal character of the endorsement — whether it is a straightforward encoding, a resolution of an internal conflict, or a coordination rule across statutes. This makes the legal act behind the endorsement auditable, not just the endorsement itself.

### Stage 2 — From Regulation Record to kernel enforcement

The kernel loads Regulation Records at deployment. Cedar evaluates the policy on every relevant agent action. On every `CEDAR_PERMIT` or `CEDAR_DENY`, the GAR audit record carries three mandatory provenance fields:

- `cedar_policy_id` — the specific Cedar policy evaluated
- `cap_rrs_control_id` — the identifier linking back to the Regulation Record
- `authority_source_uri` — the canonical URI of the law article that governs this action

This is the chain from law to runtime decision. A regulator can query the audit record by law article and retrieve every agent action governed by that article, across every deployed kernel, for any time window — with a tamper-evident proof for each.

### Stage 3 — When the law changes

Legal text changes. When a statute is amended, the `amendment_detection_endpoint` in the Regulation Record's LRI is polled automatically (cadence ≤24 hours). On detection of an amendment posterior to the record's endorsement timestamp:

1. A `CATALOG_VERSION_CONFLICT` event is raised in GAR — recording the affected catalog entry, the amendment date, and the delta in days
2. HEM escalation notifies the operator at once, so re-endorsement can start
3. The Cedar policy is **suspended when the amendment takes effect** (corrected in -04: where the enforcement date is known and in the future, the policy keeps encoding the law still in force until then; otherwise suspension is immediate). From then, no new agent action proceeds under the affected record until re-endorsement or explicit human override

When the interpretation of a statute changes — via a court judgment, binding guidance, or administrative ruling — without the statutory text itself being amended, a separate `INTERPRETATION_SUPERSEDED` event fires via the `interpretation_endpoint`. The mechanism is the same: provisional suspension, GAR event, HEM escalation. The distinction matters because interpretive change and statutory amendment have different legal characters and route to different endorsing authorities.

Resolution — re-endorsement of the amended statute, or a human override — is its own GAR event, `CATALOG_VERSION_CONFLICT_RESOLVED` or `INTERPRETATION_SUPERSEDED_RESOLVED`, carrying `resolves_event_id` back to the original conflict entry. As of -03 this is a hard requirement: the original suspension event is never edited, not even to record how it was resolved. GAR is append-only end to end, which matters for anyone anchoring these records in a SCITT transparency log.

**The statute-primacy rule is absolute.** A Cedar policy does not override a statute. A GAR record whose `authority_source` traces to a superseded statutory version is valid as a historical record but does not authorize future actions.

### Stage 4 — Safe harbor for past actions

When a statute or interpretation changes, the question arises: what is the status of agent actions taken *before* the change, under a then-valid endorsement? The GAR audit record is the answer. Every action record carries the `endorsed_at` timestamp of the endorsement that governed it, the version identifier of the statutory text that was current at that time, and — when a subsequent change occurs — the effective date of that change. The audit chain establishes that the action was taken under a valid, non-superseded endorsement at the time. Past actions are protected; future actions require re-endorsement.

### What this means for multi-authority coordination

Some legal obligations span jurisdictions or require coordination between legally distinct authorities. A Regulation Record that encodes a cross-authority coordination rule carries `co_endorsement_required: true` and a `co_endorsers` array identifying each required endorsing authority. The Cedar policy is not active until all required endorsements are present. If any co-endorser's endorsement is withdrawn or superseded, the policy is suspended — even if other co-endorsers' endorsements remain valid.

---

## Tier 3 resource policies and Natural Breakpoints

CAP-RRS also owns the Tier 3 resource and usage policy lifecycle — the schema for what a Regulation Record looks like when the "compliance obligation" is an operator's own resource budget rather than a statute, and the HEM integration that fires when an agent mission threatens to exceed it.

Two escalation classes cover the two ways a budget problem can surface:

- **HEM_TIER3_ANTICIPATORY (Class 8)** — before a multi-step mission begins, the GEC has already determined the estimated cost exceeds the remaining budget. Execution halts before any step starts, and the decision routes to a human at STANDARD urgency.
- **HEM_TIER3_OBSERVED (Class 9)** — mid-mission, consumption crosses the policy's warning threshold. The GEC does *not* stop immediately: it commits to completing the next declared Natural Breakpoint first, and escalates to a human at ELEVATED urgency in parallel.

Both classes hand the human principal an **Execution Options Package** rather than a bare warning: which Natural Breakpoints are reachable and what each one delivers, and which recourse options are viable — scope reduction to a named breakpoint, a commercial budget upgrade, or waiting out a temporal reset — with a recommended option attached. A Natural Breakpoint is deliberately defined as a point where stopping still produces a complete, independently valuable deliverable — the point of the mechanism is that an agent running low on budget never gets cut off mid-sentence; it finishes something coherent and lets a human decide what happens next.

---

## How this builds on existing work

**SCITT (Supply Chain Integrity, Transparency and Trust)** provides the transparency statement model that Regulation Records build on. CAP-RRS applies SCITT to the legal domain: the statute is the supply chain claim, the issuing authority is the SCITT issuer, and the CMR is the transparency log. SCITT provides the cryptographic inclusion proof; CAP-RRS provides the domain-specific schema.

**Cedar (Amazon open source)** is the policy engine that Regulation Records target. CAP-RRS does not define Cedar semantics — it defines how legal text is expressed as Cedar policies, and how those policies are packaged, signed, and versioned for kernel consumption.

**GDPR Article 22 / EU AI Act Article 13** require that individuals be informed of automated decision-making rules. The PTD framework in CAP-05 satisfies this at the kernel level; CAP-RRS Regulation Records provide the structured record of which legal prohibitions are active, available at SUMMARY or FULL disclosure level through the ptd_endpoint.

**OSCAL (NIST Open Security Controls Assessment Language)** is a set of machine-readable formats for security and privacy control frameworks: catalogs (for example NIST SP 800-53), profiles that tailor them into baselines, system security plans, and assessment results. OSCAL does not encode statutes, and CAP-RRS does not consume OSCAL. The two meet at implementation and assessment: an OSCAL implemented-requirement may cite the Regulation Records and Cedar policies that implement a control at agent runtime, and OSCAL assessment results may cite GAR records as evidence. (Corrected in -04; earlier versions said CAP-RRS consumed OSCAL-formatted regulation records.)

**OASIS LegalRuleML and Akoma Ntoso.** -04 aligns its rule vocabulary with LegalRuleML (Appendix D maps obligation, prohibition, strong and weak permission, bearer, and temporal axes) and adds an LRI profile for jurisdictions publishing in Akoma Ntoso.

---

## Related work

**CAP** ([/drafts/cap](/drafts/cap)) is the companion draft. CAP specifies the prohibition tier model and the Cedar evaluation engine; CAP-RRS specifies the Regulation Record schema that populates those tiers with actual legal content. CAP-RRS Regulation Records are the input format; CAP Cedar policies are the output format.

**draft-ietf-scitt-architecture** — CAP-RRS Regulation Records are designed to be SCITT-compatible artefacts. The inclusion proof field in the Regulation Record schema references a SCITT receipt from the CMR transparency log.

**Rules as Code, DMN/BPMN, XACML and ISO 37301** are discussed in Appendix B (B.6, B.9 to B.11).

---

## Security

**Key security properties:** Regulation Records are signed by the issuing authority — an implementation MUST verify the signature before loading a record. SCITT inclusion proofs anchor the record in the CMR; a record that is not in the CMR cannot claim CMR registration status. The record_version field ensures that stale or superseded records are detectable: kernels SHOULD reject records whose record_version is superseded by a newer signed version from the same issuing authority for the same statute_reference.

**RFC Only procedure:** When a regulation cannot be published in full (legally sensitive, national security implications, or commercial confidentiality), the cedar_policy_text field is omitted and rfc_only is set to true. The prohibition is enforced; only the existence of the prohibition (not its content) is disclosed in PTD responses. Authorised audit parties can obtain the full record through a separately governed access process.

**Statute drift:** Legal text changes. When a statute is amended, the Regulation Record must be updated and re-signed. CAP-RRS requires that prior record versions are retained in the CMR; kernels MUST load the current version and MAY retain prior versions for audit purposes.

**Append-only conflict resolution (fixed in -03):** Through -02, resolving a `CATALOG_VERSION_CONFLICT` meant populating a `resolution` field on the original GAR entry after the fact — an in-place mutation of a committed, potentially SCITT-anchored record. -03 fixes this at its source: resolution is now always a separate event (`CATALOG_VERSION_CONFLICT_RESOLVED` or `INTERPRETATION_SUPERSEDED_RESOLVED`) linked to the original via `resolves_event_id`. The original conflict entry is never modified. This was the origin of a pattern independently caught and fixed downstream in both GAR and CAP before being traced back here.

---

## SOOS stack context

CAP-RRS sits at **Level 3 — Governance**, as a direct companion to CAP. It depends on CAP (the prohibition tier model and Cedar evaluation engine that Regulation Records target), HEM (Tier 3 Class 8/9 escalation for resource-policy Natural Breakpoints), SCITT (the transparency infrastructure for the CMR), and KIA (the kernel attestation that confirms which Regulation Records are loaded). It is consumed by GAR (DENY events on CAP-RRS-derived Cedar policies cite the regulation_record_id in the audit record, and both resolution event types are registered in the GAR ALE registry) and the PTD framework (CAP-05 §12a).

Related drafts: [CAP](/drafts/cap) · [HEM](/drafts/hem) · [GAR](/drafts/gar) · [KIA](/drafts/kia) · [IDP](/drafts/idp)

---

## Contribute

- [File an issue on GitHub](https://github.com/soosproject/soos-drafts/tree/main/cap-rrs)
- [IETF Datatracker — full draft text](https://datatracker.ietf.org/doc/draft-sato-soos-cap-rrs/)
- [CAP](/drafts/cap) — the Constitutional AI Protocol companion draft
- [All Drafts](/drafts) — the complete SOOS governance stack
- Contact: [tomsato@myauberge.jp](mailto:tomsato@myauberge.jp)
