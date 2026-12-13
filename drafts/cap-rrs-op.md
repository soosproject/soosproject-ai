# CAP-RRS-OP — Operation Procedure Records

Layer 3 — Policy · companion to [CAP-RRS](/drafts/cap-rrs)
**draft-sato-soos-cap-rrs-op-00** · first version, submitted 13 December 2026
[IETF Datatracker](https://datatracker.ietf.org/doc/draft-sato-soos-cap-rrs-op/) · [SOOS Stack](/stack)

---

## The problem

Organizations run on operational content as well as on law: disaster management
plans, standard operating procedures, incident playbooks, factory work rules.
Agents working inside those organizations have to follow that content, and must
do so without acquiring powers or discharging duties that belong to people.

[CAP-RRS](/drafts/cap-rrs) compiles statutes into enforceable policy.
Operational content is different in shape (it assigns roles, sets postures in
response to triggers, specifies official acts and restates law far more often
than it prescribes step sequences), in authority (an organization issues it, not
a legislature), in parties (one plan can bind many organizations and address the
public) and in how it changes (when upstream law changes, when drills or real
events show a procedure is not working, and on the owner's review cycle).

The work began with a question from a systems integrator deploying agents in
manufacturing and disaster response: how is an agent's intent judged correct,
and how is the result judged correct, when escalating to a human is not always
practical?

---

## What it defines

A **Plan Record** with a family of linked elements:

| Element | What it carries |
|---|---|
| Activation Posture | Trigger-to-posture tables (what state the organization enters on which trigger) |
| Role Assignment | Who is responsible for what |
| Procedure | Step sequences, where they exist |
| Standing Constraints | Hard boundaries and escalation for unscripted work (investigations, agent-to-agent interaction) |
| Inter-org Request | Requests between organizations, with their gates |
| Act Specification | Templates for official acts |
| Authority Restatement | Restatements of statutory powers |
| Public Guidance | Content addressed to the public |
| Reference | Agreements, lists, forms, separate manuals |

A single element can also stand alone, for example one factory SOP published as
a Procedure.

**Operational records do not create legal authority.** Where an element
exercises a power or carries a duty that exists in law, it links to the
Regulation Record, and the law governs: a requester who is not the office holder
is routed to the holder whatever the plan says, and a legal duty is discharged by
its bearer, never by an agent. Links run one way, from operational elements to
Regulation Records.

---

## How it runs

**Compilation.** Cedar evaluates one request at a time and cannot express a
sequence, a posture or a duty. Postures, role assignments and procedures
therefore compile to GEC-side structures (a posture monitor, the obligation
monitor and Transition Graph annotations); hard constraints, standing constraints
and inter-organization gates compile to Cedar.

**Revision from evidence.** Each execution of a procedure is scored MATCHED,
PARTIAL or UNMATCHED against recorded evidence (outcomes, drills, after-action
reviews) over a sliding window. Crossing a warning threshold raises
`HEM_PROCEDURE_DIVERGENCE_WARNING` (proposed Class 14); crossing a hard threshold
raises `HEM_PROCEDURE_REVISION_REQUIRED` (proposed Class 15) and suspends new
invocations of the element until its owner revises it. Upstream changes to law or
to a parent plan raise a non-blocking `PLAN_UPSTREAM_CHANGED` notice; the plan
stays in force until revised.

**Agent discharge of operational duties (§7).** Duties from law are never
discharged by agents. Duties from operational content may be, but only inside a
deterministic envelope: the owner role opts in per item and can withdraw at any
time; the act is fixed in advance by an Act Specification and the agent supplies
field values only; the payload is validated and must receive a Cedar PERMIT;
every value's source is logged; the bearer is notified at once and can correct
or retract; at most one discharge per duty instance, within a rate limit; and if
any escalation condition holds, the duty goes to its bearer.

**Decided in advance.** For time-critical cases, an office holder can make a
standing determination in advance, which
operational elements may rely on (§4).

---

## BPMN and DMN

CAP-RRS-OP is a governance layer for processes and decisions, not a process
notation. BPMN says what happens in what order; DMN models decision logic and
lets a decision cite the documents it must be consistent with. Neither carries
the legal basis of an act and who holds it, the strength of a duty (MUST, SHOULD,
MAY, CONSIDER, DELIBERATE), human judgment as a legal condition, the basis of a
deadline, prohibitions enforced at decision time, rules for execution by agents,
or a revision lifecycle that reacts when the law changes. §11 specifies a
normative mapping and a BPMN extension, `soos:Governance`, so organizations that
already model in BPMN and DMN can add governance without remodelling.

---

## Worked examples

- **Appendix B:** emergency-response parts of a prefectural local disaster management plan (Toyama Prefecture), encoded for illustration; not reviewed or endorsed by the prefecture.
- **Appendix C:** a manufacturer's SOP template.
- **Appendix D:** a process plant operating manual.

Japan-specific bindings, including local disaster management plans as procedure
sources, are in the [Japan LRI profile](/drafts/cap-rrs-jp) §9.

---

## SOOS stack context

A companion to [CAP-RRS](/drafts/cap-rrs), sharing its modality set, rule types,
human-judgment conditions, substitution entries, standing records, verification
suite and extraction provenance. It uses [CAP](/drafts/cap)'s obligation monitor,
[HEM](/drafts/hem)'s duty instances and notices, [AEP](/drafts/aep)'s acceptance
envelopes and [GAR](/drafts/gar) for every event.

---

## Contribute

- [IETF Datatracker](https://datatracker.ietf.org/doc/draft-sato-soos-cap-rrs-op/)
- [File an issue on GitHub](https://github.com/soosproject/soos-drafts/issues)
- Contact: [tomsato@myauberge.jp](mailto:tomsato@myauberge.jp)
