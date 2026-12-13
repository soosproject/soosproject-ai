# Party Registry (PR)

Layer 1 — Identity & Execution
**draft-sato-soos-pr-00** · first version, submitted 13 December 2026
[IETF Datatracker](https://datatracker.ietf.org/doc/draft-sato-soos-pr/) · [SOOS Stack](/stack)

---

## The problem

Almost every SOOS draft — KIA, MAD, AEP, IDP, ACD, HEM, GAR, PT — refers to "the
Party Registry" as the place an agent's or a person's identity is derived from,
checked against and revoked in. Until this document, none of them defined it:
the entry format, how entries are enrolled, who may change them, and what
security properties the registry itself must have were all assumed.

PR defines the party side of the trust chain. [KIA](/drafts/kia) remains the
identity and attestation layer for the kernel (the GEC) itself; PR is the
identity and enrollment layer for the principals the kernel governs. KIA consumes
Party Registry entries, for XPID derivation and for the keys checked in its Bound
Attestation Exchange; it does not own them.

---

## Messages to key audiences

### IETF participants

PR's Principal Identifier is a URI, `soos-party://<deployment-domain>/<principal-uuid>`,
where the deployment domain plays the role of a trust domain in the WIMSE
workload identifier. Appendix A relates PR to WIMSE. Enrollment of the first
entry follows WIMSE's "direct provisioning" pattern, and key rotation follows the
two-phase model that separates a long-lived registry entry from short-lived
credentials issued against it.

### App builders

Every agent and every human who acts in a SOOS deployment has one registry
entry, with a `principal_type` of `AGENT` or `HUMAN_HELD`. The distinction
matters: only human-held principals can enroll others, grant standing rights or
revoke entries. Your agent's identifier is assigned at enrollment and survives
key rotation, so rotate keys freely; the identifier and the agent's XPID stay
the same.

### Security and identity teams

Two design choices are deliberate. Identifiers are **not derived from keys**,
because an identifier anchored to rotatable key material breaks silently on
routine rotation (the same defect KIA-08 fixed for XPID). And **automated
signals can suspend an entry but never revoke it**: revocation needs a human
decision, because automatic revocation on a compromise signal would let an
attacker weaponize detection against a legitimate principal, and a revoked
identifier is never reused.

### Agentic AI and coding assistants

> You are integrating with a SOOS Party Registry (draft-sato-soos-pr-00). Each
> principal has a `principal_id` of the form `soos-party://<domain>/<uuid-v4>`,
> assigned at enrollment and never derived from a key. Only an `ACTIVE` principal
> may act, open a session or be the subject of a mandate; if you cannot read the
> entry's state, fail closed. Treat `REVOKED` and `TERMINATED` as final. Never
> let an `AGENT` principal enroll another entry. A key rotation changes
> `public_key` but not `principal_id` or the XPID.

---

## Core concepts

**Principal types.** An **Agent Principal** may hold standing rights granted by a
human and may issue mandates, but may never act as Enrolling Authority. A
**Human-Held Principal** is an entry whose private key is held by a natural
person; only these may enroll entries, grant standing rights, revoke entries, or
exercise the PRINCIPAL revocation authority defined in [MJWT](/drafts/mjwt) §7.6.

**Entry states.**

| State | Meaning |
|---|---|
| `PENDING` | Enrolled, awaiting approval by its Enrolling Authority |
| `ACTIVE` | Approved and in good standing; the only state that may act |
| `SUSPENDED` | Temporarily stopped, for example on a suspected compromise |
| `REVOKED` | No longer recognized, for cause; final |
| `TERMINATED` | Planned end (a person leaving, an agent retired); final |

Revoked and terminated entries are kept as tombstones; their identifiers are
never reassigned.

**Enrollment.** Each registry starts with exactly one human-held entry,
provisioned out of band under the deployment's Operator Root Keypair, which is
itself never a registry entry. Every later entry is created by an `ACTIVE`
human-held principal acting as Enrolling Authority (CONF-PR-01).

**Standing rights.** A human can grant rights that last beyond one mandate:
`MANDATE_ISSUANCE` (which actions a human may authorize in a Root Mandate),
`MANDATE_REVOCATION` (revoke another principal's mandates) and
`ENTRY_REVOCATION` (revoke, terminate, suspend or restore an entry one did not
enroll).

**Revocation and suspension (CONF-PR-02).** Only a human-held entry-revocation
authority may revoke or terminate an entry. An automated signal may move an
entry to `SUSPENDED` and nothing else. When an entry is revoked or terminated,
the GEC should cascade-revoke the principal's outstanding mandates (class R-9);
when it is suspended, the GEC should place a hold on them. An agent key seen in
two sessions at once may suspend the entry (`KEY_COPY`).

**XPID.** KIA derives an agent's XPID from a fixed projection of the entry
(`principal_id`, `principal_type`, `enrolling_authority`, `created_at`), so the
XPID survives key rotation, suspension and new standing rights. Takeover of an
entry is detected through the signed registry mutation log, not through a
change of XPID.

---

## Open issues

- **OQ-PR-01:** federated Party Registries across deployments (§7.2). The single-deployment registry is the default.

---

## SOOS stack context

PR sits beside [KIA](/drafts/kia) at Layer 1: KIA is the kernel's identity, PR
is the identity of the parties the kernel governs. It is used by
[MJWT](/drafts/mjwt) (who may issue and revoke mandates), [MAD](/drafts/mad)
(cascades, R-9), [AEP](/drafts/aep) (designated reviewer for repeated denials),
[HEM](/drafts/hem) (office holders and designation chains) and
[GAR](/drafts/gar).

---

## Contribute

- [IETF Datatracker](https://datatracker.ietf.org/doc/draft-sato-soos-pr/)
- [File an issue on GitHub](https://github.com/soosproject/soos-drafts/issues)
- Contact: [tomsato@myauberge.jp](mailto:tomsato@myauberge.jp)
