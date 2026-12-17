---
title: Technical Overview — AI Audit Reference Architecture
description: The seven stages and two branch conditions of draft-sato-agent-accountability-refarch-03, what each is for, what is still open, and a minimum checklist for implementers.
---

# Technical Overview

A short guide to [draft-sato-agent-accountability-refarch-03](https://datatracker.ietf.org/doc/draft-sato-agent-accountability-refarch/) for engineers building agent runtimes. It says what each part of the architecture is for. The Internet-Draft says exactly what each part requires; where the two differ, the draft is authoritative.

## The problem in one paragraph

An agent's own log is the agent's account of itself. When the agent is the thing under question, that account cannot settle anything. The architecture therefore produces records that someone who trusts neither the agent nor its operator can still check: who authorized the action, what the agent was allowed to do at that moment, what it dispatched, and what was independently observed to happen. Evidence is captured before, during and after the action, but judged afterwards. Deciding in real time whether an action may proceed is enforcement, and enforcement is out of scope.

## Four reasons agents need this

1. **Their behavior is non-deterministic.** The same input can legitimately produce different actions. So "did it do the right thing" is checked against an intent and expected outcome declared in advance, not against a fixed expected trace.
2. **The actor is not a reliable witness to itself.** Records come from a component distinct from the agent, and tool calls are recorded as observed at the tool's boundary, not as the agent reports them.
3. **Delegation is recursive, fast, and can cross organizations.** Sub-agents act under narrower authority, and counterparties may share no trust root with you.
4. **The reader may trust no participant.** A regulator or counterparty has to rely on what was committed, tamper-evidently, at the time.

## The seven stages

| Stage | Draft section | What it is for |
|---|---|---|
| 1. Intent and Mandate | 4.1 | Capture before acting: the authority and its purpose, the specific resource, the agent's declared intent, and the expected outcome with a confirmation window. |
| 2. Agent | 4.2 | Treat the agent as untrusted. Stable identity separate from signing keys, every delegation hop recorded, tool calls recorded at the boundary. |
| 3. Record Producer | 4.3 | A recording component distinct from the agent and the operator. A session is never reported closed before its record is committed. |
| 4. Event Log and Anchored Block | 4.4 | Keep "dispatched" and "observed to have happened" as two separate facts. Group entries into signed, tamper-evident blocks. |
| 5. Trust Fabric | 4.5 | Attest the producer's environment, sign, commit locally, then register to a transparency service on a declared cadence. |
| 6. Audit Record | 4.6 | One compact signed record per session, disclosed by purpose and tier, with conversation content held separately so it can be erased. |
| 7. Third-Party Verification | 4.7 | Six checks a skeptical reader runs, each reported separately: Verified, Accepted, Bound, Existence, Coverage, Ordering. |

**Two branch conditions** apply when the agent calls something outside itself:

- **Another agent (4.2.1).** If both trace to the same principal, one record chain continues. If not, each party keeps its own full record and the two are joined by a correlation artifact neither could produce alone. That second, independently held half is what makes Coverage checkable.
- **A passive resource (4.2.2).** Before the agent acts on retrieved data, the resource's current trust level is re-checked and the result recorded. Searches and existence checks are gated the same way as reads.

## Authorization over time (Section 4.1.1)

Most of what is new in -03 is here. Authority is never changed in place. Every change is recorded as its own Authorization Transition, so a verifier can reconstruct the authority in force at the moment each action was dispatched.

- **Accountable Role.** For an organizational principal, the role that answers for a mandate is recorded separately from the person who confirmed it. Withdrawing the role before dispatch is a transition in its own right, even if no credential changes.
- **Status at dispatch.** Each action records whether the status of its authority was established at dispatch, from which source, and when. A cached "valid" flag is not evidence that status was checked.
- **Cumulative Bounds.** A limit on the total done under one grant (a count, a spend) is computed by the verifier from the records, never taken from a stored counter. An attempt counts from dispatch until it is confirmed to have had no effect. Sub-agents and parallel sessions share the same total. Automatic reissue carries the total forward; only a new grant from the principal starts a new one. Exceeding the bound is a finding; preventing it is enforcement.

These rules come with a [reference verifier and test vectors](/audit/developer-guide).

## Privacy is part of the construction

Records serve two purposes only: giving the principal evidence of what was done in its name, and resolving disputes between the parties. Reads and browsing never leave the producer. The principal's own words appear only as salted commitments that only the principal can open. Every release of a record is itself recorded and visible to the principal, and every flow of records is bound to a signed, purpose-limited Use-Limitation Declaration (Section 5). No third-party audit service is required: each party keeps the records that protect it.

## What this architecture does not yet solve

Named plainly, so nobody builds on an assumption that they are solved. The draft's Open Issues appendix has the full list.

- **Coordination among agents with no declared relationship.** Each session's record can look unremarkable while many unrelated sessions coordinate. Checking one session at a time cannot see this.
- **Undeclared channels.** The architecture records the boundaries an agent is known to cross. A channel nobody declared, such as shared writable storage, is not observed.
- **Evidence that passes without the work happening.** A gate defined as "a non-empty output exists" can be met by a trivial artifact.
- **Declared intent as an attack surface.** An agent can misstate its goal as easily as misreport an effect. Where a human confirms intent, bind the confirmation to a digest of what the human was actually shown.
- **Cumulative totals across trust domains.** Which party holds the authoritative total when delegations cross organizations is open. One proposal: the party that recorded the grant holds it, and other domains report verifiable records to it.
- **Denial of service, and formal verification.** Neither is addressed yet. No model checking has been run against the architecture.

## If you're starting today: a minimum checklist

1. Keep your agent's identity separate from its signing key.
2. Record every action as two facts, dispatched and observed, and make sure the observation reads the actual result, not the agent's report.
3. Never let the agent sign its own audit record. Use a separate producer, and commit locally before confirming anything closed.
4. Record every change of authority as a new entry. Never edit authority in place.
5. Record status at dispatch explicitly, including "not established".
6. If you have cumulative limits, let the verifier compute the total from records, count from dispatch, and never reset it on automatic reissue.
7. Declare which record types you commit to producing, and a confirmation window for expected effects.
8. Decide and document what happens when the producer is unreachable: fail-open, fail-closed, or buffer.
9. Make self-audit alerts mandatory and non-suppressible.
10. Put audience and units under the signature when a record will be checked against a specific counterparty or amount.
11. State your isolation and key-management assumptions explicitly.
12. Do not claim to have solved multi-agent emergent coordination.

---

*Last updated 17 December 2026, for draft -03. Written by Tom Sato. This page is hosted alongside the SOOS project's own IETF drafts for practical reasons, but the architecture itself is independent: it does not depend on SOOS, and using it does not require adopting anything else from this site. [Contact the author](https://www.linkedin.com/in/tomsato/) for more information.*
