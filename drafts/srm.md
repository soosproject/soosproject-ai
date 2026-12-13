---
title: SRM — Structural Remediation Mechanism (Class B)
description: SRM-00, the SOOS profile for finding and fixing defects in the specification text itself — stale citations, drift between documents, missing cases. Self-published companion to GRP.
---

# SRM — Structural Remediation Mechanism

`draft-sato-soos-srm-00` · **Class B (self-published, not submitted to the Datatracker)** · Informational · 10 September 2026

[Full text](https://github.com/soosproject/soos-drafts/blob/main/srm/draft-sato-soos-srm-00.txt) · Cited by [GRP-03](/drafts/grp) as `[SOOS-SRM]`

## In one sentence

GRP governs how an agent session recovers when something fails during live execution; **SRM governs defects in the specifications themselves**, such as a stale citation, two drafts drifting apart on a shared mechanism, or a case nobody defined.

## Why it exists

A kernel that behaves strangely is not always badly implemented. It may be implementing a specification correctly, and the specification is what's wrong. In a suite of 20+ interdependent drafts, that happens: citations go stale, a mechanism changes in one draft but not in another, a section is lost between revisions. SRM gives editors and reviewers a repeatable way to find these defects, decide how serious each one is, fix it at the right level of authorization, and leave a record.

## How it works

SRM has no runtime component. It runs whenever someone, or an automated sweep, examines the text.

| Stage | What happens |
|---|---|
| **Detect** | Four techniques: citation and version sweep; content-diff and provenance check; pairwise cross-section and cross-document consistency check; checklist-style completeness scan (reusing the WIMSE Security Review checklist). Each finding is tagged with a defect type. |
| **Analyze** | The editor scopes the impact across the document graph and assigns a fix class. |
| **Fix** | Six fix classes, from the lightest to the heaviest: PATCH, CLARIFY, RECONCILE, RESTORE, EXTEND, RESTRUCTURE. Heavier classes need more authorization. |
| **Test** | Light classes: a mechanical sweep. The rest: the normal IETF pipeline (idnits, working-group review, last call). |

The **Remediation Record** is the draft's own version note and Changes appendix, so the Datatracker's append-only revision history is the audit trail. SRM adds no new cryptographic, identity or logging primitive.

## What it is not

- Not GRP. SRM uses no session, Sovereign Object, Cedar evaluation or kernel.
- Not guidance for writing new drafts. That is the WIMSE Security Review Process; SRM starts where it stops, with documents that already exist.
- Not a replacement for idnits or IETF review. It routes fixes into them.
- Not a tool for finding bugs in kernel code. If the specification is right and the implementation still misbehaves, SRM finds nothing, by design.

## Worked example

SRM-00 Appendix A walks through restoring GRP's Section 9.4 (Artifact-Level Impact Refinement), which was lost from an uploaded revision. Left undetected, it would have shown up as a kernel that silently under-scoped impact assessment, not as an obviously broken document.

## Status

SRM is a profile of a more general remediation framework, AI-Enabled Remediation (AIR), which is being prepared separately. SRM stays Class B and is published here so that Datatracker drafts can cite it.
