---
title: SOOS Draft Suite
description: The SOOS Internet-Draft suite, organised by stack layer, with Datatracker versions and current editor's copies.
---

# SOOS draft suite

Interdependent protocol specifications defining what agentic AI systems need to operate reliably at scale. Each draft addresses a distinct layer. Each stands alone and can be adopted independently.

| | | |
|---|---|---|
| **18** on the IETF Datatracker | **3** self-published (Class B) | **2** in preparation (PR, CAP-RRS-OP) |

::: tip Which version should I read?
The **Datatracker** version is the citable one. In the Version column, the first link is the Datatracker version. Revisions are submitted in batches, so many drafts also have a newer **editor's copy** on GitHub with the current working text. Editor's copies use working revision numbers, which are reassigned when submitted (for example, editor's copy GAR-14 will be submitted as GAR-09). Each page below describes the Datatracker version unless it says otherwise. All texts: [github.com/soosproject/soos-drafts](https://github.com/soosproject/soos-drafts).
:::

---

## Design philosophy

*Drafts that stand alone and work together.*

The SOOS draft suite fills gaps the IETF community needed filled. Each draft is useful on its own. All of them are stronger together. Neither fact cancels the other.

**01 — Each draft is self-contained**
No draft requires SOOS or the kernel to be useful. Every specification can be adopted independently — at the application layer, in existing systems, alongside other IETF standards. The stack is an option, not a prerequisite.

**02 — Gaps first, not stack first**
These drafts were written gap-first. We surveyed the IETF landscape, identified what was missing for agentic AI systems, and wrote specifications to fill exactly those gaps — not to promote a framework.

**03 — Core technology, not invented wheels**
Every draft builds on what already exists — JWT, SCITT, VDAF, CAEP, SSF, Cedar. Where a proven technology fits the problem, we use it. Where the gap is real, we specify new behavior as narrowly as possible.

**04 — Performance, not just compliance**
Governance is a byproduct of good engineering, not a tax on it. The specifications in this suite improve what agents can do, not just what they are permitted to do.

**05 — Human authority is never delegated away**
Every agent acts under a mandate that traces to a human principal. Revocation is immediate, propagation is complete, and human authority always remains reachable.

**06 — Law and regulation are machine-readable inputs**
Compliance with applicable law is a configuration, not a consulting engagement. Operators declare their jurisdiction. The system enforces it.

**07 — Enterprise-grade privacy and security**
Hardware-attested execution environments, audience-bound tokens, verifiable differential privacy. The baseline, not add-ons.

**08 — This work is a human-AI collaboration**
The protocol architecture, standards strategy, gap analysis, and governing design decisions are the work of the human authors. The drafting and text production were done in close partnership with AI. We say this plainly because transparency about how this work was made is part of what the work argues for.

**09 — Open specifications, open reference code**
The drafts are published as IETF Internet-Drafts under the IETF Trust provisions, and the reference code is open source. Nothing in a specification depends on any product, including the SOOS operating system and the managed service MyAuberge K.K. builds on it.

---

## Layer 0 — Execution Infrastructure

| Draft | Title | What it does | Version |
|---|---|---|---|
| [KEE-1](/drafts/kee) | Kernel Execution Environment | Eight properties (P1–P8) every GEC must satisfy: TEE boundary, FROST signing, XPID derivation, Cedar evaluation, WAL tamper evidence, CAEP revocation, Merkle session blocks, audit non-suppressibility | editor: [kee-02](https://github.com/soosproject/soos-drafts/blob/main/editors-copy/draft-sato-soos-kee-02.txt) |
| [KEE-2/DIST](/drafts/kee2) *(Class B)* | Distributed Governance Runtime | Five distributed properties (D1–D5) enabling SOOS at national-mandate scale: Cedar cluster consensus, FROST signing cluster, Session Block GAR, catalog distribution, ACD session inheritance | editor: [dist-01](https://github.com/soosproject/soos-drafts/blob/main/editors-copy/draft-sato-soos-dist-01.txt) |

## Layer 1 — Identity & Execution

| Draft | Title | What it does | Version |
|---|---|---|---|
| [KIA](/drafts/kia) | Kernel Identity and Attestation | Hardware-rooted identity for the GEC — three-level attestation hierarchy (L1/L2/L3), FROST threshold signing, XPID cross-principal correlation | [-07](https://datatracker.ietf.org/doc/draft-sato-soos-kia/)<br>editor: [kia-10](https://github.com/soosproject/soos-drafts/blob/main/editors-copy/draft-sato-soos-kia-10.txt) |
| [SOV](/drafts/sov) | Sovereign Object | The universal binding target for agent authority — causally ordered, policy-governed, stateful, with tamper-evident event stream | [-04](https://datatracker.ietf.org/doc/draft-sato-soos-sov/)<br>editor: [sov-06](https://github.com/soosproject/soos-drafts/blob/main/editors-copy/draft-sato-soos-sov-06.txt) |
| [MJWT](/drafts/mjwt) | Mandate JWT | Signed credential establishing agent authority ceiling — SO-scoped claims, consent_scope, eight-dimensional narrowing property | [-06](https://datatracker.ietf.org/doc/draft-sato-soos-mjwt/)<br>editor: [mjwt-09](https://github.com/soosproject/soos-drafts/blob/main/editors-copy/draft-sato-soos-mjwt-09.txt) |
| [IDP](/drafts/idp) | Intent Declaration Primitive | Cryptographically committed pre-action declaration — intake_endorsement, PD-EOD, confidence calibration, RETRY_CONTINUATION | [-06](https://datatracker.ietf.org/doc/draft-sato-soos-idp/) |
| [HEM](/drafts/hem) | Human Escalation Mechanism | When and how an agent escalates to a human — ten interaction classes, Human Readiness Score, INV-HEM-01 Surfacing Obligation | [-07](https://datatracker.ietf.org/doc/draft-sato-soos-hem/)<br>editor: [hem-08](https://github.com/soosproject/soos-drafts/blob/main/editors-copy/draft-sato-soos-hem-08.txt) |
| [AEP](/drafts/aep) | Agent Execution Protocol | The governed execution loop: SENSE, REASON, PLAN, ACT, OBSERVE — XPID binding, EOD, STALLED state, OTel mapping | [-04](https://datatracker.ietf.org/doc/draft-sato-soos-aep/)<br>editor: [aep-05](https://github.com/soosproject/soos-drafts/blob/main/editors-copy/draft-sato-soos-aep-05.txt) |

### Party Registry

**PR — Party Registry** *(in preparation, editor's copy [pr-02](https://github.com/soosproject/soos-drafts/blob/main/editors-copy/draft-sato-soos-pr-02.txt))*. Identity of agents and principals, separate from KIA, which covers the kernel's own identity. Not yet submitted to the Datatracker.

## Layer 2 — Delegation & Audit

| Draft | Title | What it does | Version |
|---|---|---|---|
| [MAD](/drafts/mad) | Multi-Agent Delegation | Kernel-enforced delegation and cluster governance — SACR, hub-only constraint, XPID chaining, R-1 through R-7 revocation triggers | [-05](https://datatracker.ietf.org/doc/draft-sato-soos-mad/)<br>editor: [mad-07](https://github.com/soosproject/soos-drafts/blob/main/editors-copy/draft-sato-soos-mad-07.txt) |
| [GAR](/drafts/gar) | Governance Audit Record | Complete tamper-evident audit record — Session Block, OTel soos.governance.* namespace, mandatory provenance fields, SCITT anchoring | [-08](https://datatracker.ietf.org/doc/draft-sato-soos-gar/)<br>editor: [gar-14](https://github.com/soosproject/soos-drafts/blob/main/editors-copy/draft-sato-soos-gar-14.txt) |

## Layer 3 — Policy, Trust & Privacy

| Draft | Title | What it does | Version |
|---|---|---|---|
| [CAP](/drafts/cap) | Constitutional AI Protocol | Three-tier prohibition model (Tier 0/1/2) — Cedar enforcement, ten interaction classes, MANIPULATION, PERFORMED_EMOTION and BIOMETRIC prohibitions | [-05](https://datatracker.ietf.org/doc/draft-sato-soos-cap/)<br>editor: [cap-07](https://github.com/soosproject/soos-drafts/blob/main/editors-copy/draft-sato-soos-cap-07.txt) |
| [CAP-RRS](/drafts/cap-rrs) | CAP Regulation Record Schema | Regulation-to-Cedar compiler — Regulation Record format, Constitutional Mandate Registry, LRI mechanism, INTERPRETATION_SUPERSEDED | [-03](https://datatracker.ietf.org/doc/draft-sato-soos-cap-rrs/)<br>editor: [cap-rrs-07](https://github.com/soosproject/soos-drafts/blob/main/editors-copy/draft-sato-soos-cap-rrs-07.txt) |
| [CAP-RRS-JP](/drafts/cap-rrs-jp) *(Class B)* | Japan e-LAWS LRI Profile | Japan-specific LRI binding — e-LAWS database, XMLSchemaForJapaneseLaw v3, APPI worked examples, endorsement authority table | editor: [cap-rrs-jp-01](https://github.com/soosproject/soos-drafts/blob/main/editors-copy/draft-sato-soos-cap-rrs-jp-01.txt) |
| [PT](/drafts/pt) | Progressive Trust | Behavioral trust accumulation — five scoring dimensions, signed policy tokens, session-level authorization scope expansion | [-04](https://datatracker.ietf.org/doc/draft-sato-soos-pt/) |
| [FAIP](/drafts/faip) | Federated Agent Intelligence Protocol | Privacy-preserving signal aggregation — k-anonymity, VDAFs, cross-operator behavioral intelligence without raw data exposure | [-02](https://datatracker.ietf.org/doc/draft-sato-soos-faip/)<br>editor: [faip-03](https://github.com/soosproject/soos-drafts/blob/main/editors-copy/draft-sato-soos-faip-03.txt) |

### CAP-RRS-OP

**CAP-RRS-OP — Operation Procedure Records** *(in preparation)*. Extends CAP-RRS from law and regulation to operational procedures and manuals, as a governance layer over BPMN 2.0 and DMN. The text is being prepared for first submission.

## Layer 4 — Governance Protocols

| Draft | Title | What it does | Version |
|---|---|---|---|
| [ACD](/drafts/acd) | Agent Compliance Disclosure | Pre-session compliance handshake — three-layer ACD Record, jurisdiction/regulatory regime, KIA-signed, GAR-anchored | [-03](https://datatracker.ietf.org/doc/draft-sato-soos-acd/) |
| [PEER](/drafts/peer) | Cross-Principal Agent Communication | Cross-principal transaction governance — PEER Transaction Record, ptxn_id, mutual attestation handshake, cross-GAR audit correlation | [-02](https://datatracker.ietf.org/doc/draft-sato-soos-peer/) |
| [RGP](/drafts/rgp) | Resource Governance Protocol | Pre-session resource discovery — two-stage discovery, eight capability classes, four trust levels, DEC-RGP-08 autonomous fallback test | [-02](https://datatracker.ietf.org/doc/draft-sato-soos-rgp/) |
| [GRP](/drafts/grp) | Governed Remediation Protocol | Normative failure response — FALLBACK/RETRY/ESCALATE/ROLLBACK action classes, publisher identity model, ALE-064 through ALE-070 | [-02](https://datatracker.ietf.org/doc/draft-sato-soos-grp/) |
| [AOP](/drafts/aop) | Agent Orchestration Protocol | Multi-agent mission governance — Mission Plan SO, Mission Status SO, Assignment Primitive, 14 mission lifecycle ALEs | [-03](https://datatracker.ietf.org/doc/draft-sato-soos-aop/) |
| [DAM](/drafts/dam) | Data Artifact Management | Data governance layer — KGA/AGA/EIA taxonomy, three-tier write authority model, GAR provenance interface | [-01](https://datatracker.ietf.org/doc/draft-sato-soos-dam/) |

---

## Related documents

These are separate, vendor-neutral documents. They do not depend on SOOS. See [Frameworks](https://soosproject.com/frameworks/).

| Document | Status |
|---|---|
| AI Audit Reference Architecture | [`draft-sato-agent-accountability-refarch-03`](https://datatracker.ietf.org/doc/draft-sato-agent-accountability-refarch/) · [GitHub](https://github.com/TomSatoGH/agent-audit-refarch) · [overview](/audit) |
| Silicon-to-Action Trust Chain | [`draft-sato-s2a-trust-chain-00`](https://datatracker.ietf.org/doc/draft-sato-s2a-trust-chain/) |
| Mandate Lifecycle Events (OpenID SSF profile) | [github.com/soosproject/MLE](https://github.com/soosproject/MLE) |
| Cross-Domain Agent Suspension and Revocation Framework | pre-00 · [GitHub](https://github.com/TomSatoGH/agent-suspension-framework) |

For the full stack architecture, see [/stack](/stack). For the IETF gap analysis, see [/gaps](/gaps).
