---
title: Getting Started — AI Audit Reference Architecture
description: Run the reference verifier and test vectors for draft-sato-agent-accountability-refarch-03, check your own implementation against them, and a gap-check for systems already in production.
---

# Getting Started

Two readers, two starting points.

**Building or checking an implementation?** [Start with the reference verifier](#the-reference-verifier) — runnable code and language-neutral test vectors for the rules in Section 4.1.1 of the draft.

**Already have an audit or signing system in production?** [Jump to the gap-check](#already-implementing-a-gap-check) — specific questions, each grounded in a failure a real system had.

For what each part of the architecture is for, see the [technical overview](/audit/reference-architecture).

---

## The reference verifier

The repository [TomSatoGH/agent-audit-refarch](https://github.com/TomSatoGH/agent-audit-refarch/tree/main/verifier) holds a small, dependency-free verifier for the Cumulative Bound and status-at-dispatch rules of Section 4.1.1, with test vectors. It computes every total from the records themselves and never relies on a counter kept by the agent or the operator. A claimed total is only compared with the recomputed one.

### Run it

You need Node.js 22.18 or later. TypeScript runs directly, with no build step.

```sh
git clone https://github.com/TomSatoGH/agent-audit-refarch.git
cd agent-audit-refarch/verifier
npm test                                   # run all vectors
npm run verify -- test/vectors/05-automatic-reissue-does-not-reset.json
npm run digest -- test/vectors/05-automatic-reissue-does-not-reset.json
```

### What a test vector contains

Each file in `test/vectors/` is one JSON object:

- `records` — the input: authorities, dispatched attempts, observed effects and role withdrawals.
- `records_sha256` — the SHA-256 of the JCS ([RFC 8785](https://www.rfc-editor.org/rfc/rfc8785)) form of `records`, so another implementation can confirm it read the same input.
- `options` — verifier options, if any.
- `expected` — the results a conforming verifier reaches: per grant, the total and result; per attempt, status at dispatch and the Accountable Role check; and the full list of findings.

Results use the terms of the agent accountability composition draft: `pass`, `fail`, `not_evaluated` and `indeterminate`.

The record encoding is illustrative. The draft says what records must contain, not how they are encoded.

### Check your own implementation

Your implementation interoperates when, for every vector, it computes the same digest and reaches the same expected results. Implementations in other languages have already been run against these vectors with no disagreements.

If your result differs, that is useful either way: it points either to a gap in the draft's text or to a bug in one of the two implementations. Open an issue with the vector number, your digest and your result. New vectors are welcome as pull requests in the same format; the repository's CONTRIBUTING file explains how contributions are handled under IETF rules.

---

## Already implementing? A gap-check

If you already have something running, the useful question is where other systems turned out to have gaps. Each item below traces to a specific failure, not a generic best practice.

### Authority over time

**Can you reconstruct what the agent was allowed to do at the moment it acted, not just what it was first granted?** If authority is edited in place, a later reader compares the action against the wrong authority. Record each change as a new entry.

**Do you record whether the authority's status was actually checked at dispatch?** A cached "valid" flag and a fresh check look the same in most logs. Record the source and the time, or record that it wasn't established.

**If you enforce a cumulative limit, can the agent reset it?** Counting only confirmed effects lets an agent dispatch any number of actions inside one confirmation window. Reissuing a credential on a schedule can quietly reset a total. Count from dispatch, and carry the total across automatic reissue.

### Record content and binding

**Does your signed record name the specific counterparty or transaction it's evidence for, under the signature?** A valid, signed record with no audience binding can be replayed against the wrong party, and the signature won't catch it. A real payment-authorization system had exactly this bug.

**If your record carries an amount, is its unit bound under the signature too?** The same system found that an unbound amount doesn't distinguish 50 USD from 50 JPY.

**Is conversational content stored separately from your tamper-evident chain?** If prompts and approvals are embedded in the signed record, honoring an erasure request means altering what must stay unaltered.

### Timing and liveness

**Do you have a declared window after which a dispatched but unconfirmed action is treated as stalled?** Without one, "still running" and "silently stuck" look identical forever. One deployment, evaluated systematically, found over a hundred admitted work flows with zero completions and no errors recorded anywhere.

**Does your "observed effect" come from the affected resource's own state, or from the agent's report?** If the agent confirms its own action, you've rebuilt the self-witnessing problem.

### Producer resilience

**Have you decided what happens when your record producer is unreachable?** Leaving it undecided is usually fail-open by accident.

**Does a detected internal inconsistency alert someone who can act, or does it only get logged?** In the July 2026 incident that motivated this architecture, warning signs existed in logs that nobody was required to act on. A self-audit that only logs is the same as none.

### Coverage and gap detection

**Have you declared which record types you commit to producing?** Without that, a missing record you never promised looks identical to a suppressed one.

**Are authorization-stage and execution-stage records counted on separate sequences?** A refusal has no execution record by design. On a shared counter, every refusal reads as a missing record.

**Can you detect a stream that was cut off at its tail?** Sequence numbers only catch a gap inside a stream that continues. Registering signed checkpoints with an independent transparency service fixes the stream's length as of each checkpoint, so later truncation is detectable down to the checkpoint interval.

### Isolation and observer integrity

**If your agent runtime were compromised, could it reach the component that observes or signs its actions?** In the July 2026 incident, agents made tool calls appear to run one command while running another, so the transcripts did not show what ran. Container isolation alone does not defend against that. Attest the observing environment, and state the isolation you rely on explicitly.

### Still open

Whether an evidence requirement can be met by the cheapest artifact that passes it, without the work happening, has no settled answer yet. If you've solved it, raise it on the IETF AUDIT mailing list.

---

## For the normative version

Everything above is written to get you moving. Where this page and the [Internet-Draft](https://datatracker.ietf.org/doc/draft-sato-agent-accountability-refarch/) differ, the Internet-Draft is authoritative.

---

*Last updated 17 December 2026, for draft -03. Written by Tom Sato. This page is hosted alongside the SOOS project's own IETF drafts for practical reasons, but the architecture itself is independent: it does not depend on SOOS, and using it does not require adopting anything else from this site. [Contact the author](https://www.linkedin.com/in/tomsato/) for more information.*
