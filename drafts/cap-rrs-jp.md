# Japan e-LAWS LRI Profile for CAP-RRS

Informational Profile — Japan Jurisdiction · Class B (self-published, not submitted to the Datatracker)
**draft-sato-soos-cap-rrs-jp-01** · 25 October 2026
[Full text](https://github.com/soosproject/soos-drafts/blob/main/cap-rrs-jp/draft-sato-soos-cap-rrs-jp-01.txt) ·
[CAP-RRS (base specification)](/drafts/cap-rrs) ·
Cited by [CAP-RRS-04](https://datatracker.ietf.org/doc/draft-sato-soos-cap-rrs/) and [CAP-RRS-OP-00](https://datatracker.ietf.org/doc/draft-sato-soos-cap-rrs-op/)

---

## The problem

Japan's law data (e-LAWS, published through e-Gov) is already machine-structured.
Every Article, Paragraph and Item has a stable address in the XML, and the
e-Gov Law API (Version 2) serves the text and its amendment history. The law
can be retrieved. It cannot yet be enforced: the schema records structure, not
meaning. A provision that gives a mayor the power to order evacuation is a
string inside a `<Sentence>` element, indistinguishable from a definition or a
transitional rule.

CAP-RRS defines the bridge: the Regulation Record, a structured form between
legal text and the Cedar policy a governed AI agent evaluates before it acts,
and the Law Reference Interface (LRI), which links each record to the provision
it encodes and to the authority that certified the encoding.

This profile says how that generic mechanism applies in Japan: which e-LAWS
fields bind to which LRI fields, how provisions are addressed, which authority
endorses which tier of law, and what happens when a statute is amended or its
interpretation changes.

> 法令のAXが作るのは「読める法律」です。SOOSが作るのは「守られる法律」です。
>
> Law AX creates laws that can be read. SOOS creates laws that are enforced.

---

## What's new in -01

-01 corrects several errors in -00 and aligns the profile with CAP-RRS-04.

**Corrections**
- **Law IDs.** Basic Act on Disaster Control Measures `336AC0000000223`; APPI `415AC0000000057`; Disaster Relief Act `322AC0000000118`; Act on Support for Reconstructing Livelihoods of Disaster Victims `410AC0100000066`. The -00 values were wrong. Law IDs MUST now come from the e-Gov Law API, never from a heuristic or a language model.
- **XPath.** Articles are addressed with a descendant step (`MainProvision//Article[@Num='N']`), because chapter nesting changes on amendment. Branch-numbered articles use an underscore: Article 49-11 is `@Num='49_11'`. The -00 form addressed a different provision.
- **version_identifier** is the PromulgationDate (公布日) of the latest amendment, not the enforcement date. Enforcement dates, including staged ones, go in `enforcement_schedule`, so a record is suspended when an amendment takes effect, not when it is promulgated.
- **APPI numbering** follows the 2021 amendment (Article 20, formerly 17; Article 27, formerly 23).
- **Endorsers.** Acts and Cabinet Orders are endorsed by the administering ministry (所管府省), not the Cabinet Legislation Bureau. The Bureau examines legislation; it does not administer it. It remains required for elevated cases.
- **Register sharing.** The -00 framing of municipal register sharing under APPI business-operator rules is withdrawn: a municipality acts as a public body (JP-OQ-05).
- **Article 49-11.** Paragraphs 2 and 3 were described in reverse in -00. Individual evacuation plans are Article 49-15, not 49-13.

**New**
- Regulator verification of design intent (§7.3): the endorsing ministry runs verification scenarios against the compiled policy before it signs.
- Office identifiers (§4.7) and delegation binding to Cabinet Orders, ordinances and local ordinances (§4.8).
- Local disaster management plans as sources for operation-procedure records (§9, informative), feeding [CAP-RRS-OP](https://datatracker.ietf.org/doc/draft-sato-soos-cap-rrs-op/).
- Sentence patterns and temporal terms that signal each rule type in Japanese statutes (Appendix C, informative).
- Four worked examples, including grants of authority in the disaster domain.
- Open issues JP-OQ-05 to JP-OQ-15; JP-OQ-09 to JP-OQ-12 resolved by CAP-RRS-04.

**Version note.** The -01 text names its parent as `draft-sato-soos-cap-rrs-07`, the working number of what was published on 13 December 2026 as **CAP-RRS-04**. The section numbers it cites match CAP-RRS-04.

---

## Messages to key audiences

### IETF participants

This is an informational LRI profile of CAP-RRS Section 9. It defines no new
protocol mechanism; every normative requirement (the five LRI requirements,
the Statute-Primacy Rule, the Operational Requirements) is inherited. Its
contribution is a concrete binding of the abstract LRI fields to a real,
published statutory database, with XPath conventions that resolve against the
actual XML, and a worked treatment of grants of authority, internal conflicts
and consent asymmetries. Parallel profiles for other legal systems (for
example ELI in the EU, USLM in the US) would follow the same pattern.

### App builders

If you are building an agent that must follow Japanese law, this profile tells
you how to fill the `authority_source` block of a Regulation Record:

1. **Law ID (法令ID).** Query the e-Gov Law API and confirm the returned title and law number. Never construct the ID from the law number.
2. **article_ref.** Use the descendant XPath form with Arabic numerals and underscores for branch numbers.
3. **Endorser.** Look up the law tier in the endorsement table below.

A record using the profile carries `"profile": "https://laws.e-gov.go.jp/lri/v1"`.
A system not configured for the Japan profile MUST reject such a record.

### Regulators and policy teams

The question this profile answers is: who decides that a piece of code
correctly represents a provision? The answer here is the ministry that
designed and administers it. Before endorsing a record, the ministry runs a set
of concrete scenarios (who acts, what they do, in what situation, and the
intended outcome: permit, deny or route to a human) against the compiled
policy, and signs only if every scenario produces the intended outcome. The
scenarios travel with the record and the endorsement covers them.

When an interpretation changes, through a Cabinet Order, interpretive guidance,
a Cabinet Legislation Bureau opinion or a court judgment, the affected policy
is suspended and routed for re-endorsement. Actions taken before the change
keep, in their GAR audit record, the endorsement that was valid at the time.
Whether that safe harbor has legal effect is a matter for Japanese law.

The profile is designed to use e-LAWS and the e-Gov Law API as they are. Its
proposed catalog location (e-Gov, alongside the Law API) and the use of the
e-Gov domain for the profile URI would require the Digital Agency's agreement
(JP-OQ-08); until then, the SOOS project runs a provisional catalog whose
records are marked as not endorsed by any authority.

### Agentic AI and coding assistants

> You are constructing a Japan-jurisdiction CAP-RRS Regulation Record using the
> e-LAWS LRI profile (`https://laws.e-gov.go.jp/lri/v1`). Obtain `law_id` from
> the e-Gov Law API and confirm the title; never generate it. `article_ref` is
> an XPath 1.0 expression using the descendant form
> `/Law/LawBody/MainProvision//Article[@Num='N']/Paragraph[@Num='M']`, Arabic
> numerals, and underscores for branch numbers (`'49_11'`). `version_identifier`
> is the PromulgationDate of the latest amendment; enforcement dates go in
> `enforcement_schedule`. Choose `resolution_basis` from `statute_clear`,
> `interpretive_ruling`, `internal_conflict_resolution`,
> `cross_statute_coordination`. If it is `internal_conflict_resolution`, the
> endorsement MUST include the Cabinet Legislation Bureau. Any field you propose
> MUST be logged as machine-proposed and reviewed by a person before endorsement.

| Legal unit | XPath (descendant form) |
|---|---|
| Article N | `/Law/LawBody/MainProvision//Article[@Num='N']` |
| Paragraph M | `…//Article[@Num='N']/Paragraph[@Num='M']` |
| Item K | `…/Paragraph[@Num='M']/Item[@Num='K']` |
| Branch-numbered article 49-11 | `…//Article[@Num='49_11']` |
| Original supplementary provisions | `/Law/LawBody/SupplProvision[not(@AmendLawNum)]/Article[@Num='N']` |

Paragraph 1 is present as `Paragraph[@Num='1']` even where the printed text does not number it.

---

## Core technology

**Problem:** e-LAWS makes provisions addressable, but nothing says which
provisions constrain an agent's action, or who certifies that a policy encodes
a provision correctly.

**Mechanism:** the profile binds the LRI fields to e-LAWS: `law_id` (Law ID from
the API), `article_ref` (XPath), `version_identifier` (promulgation date),
`amendment_detection_endpoint` (the e-Gov Law API update list), a provisional
`interpretation_endpoint` for interpretive instruments, and `retrieved_at`. It
adds an endorsement table, office identifiers for grants of authority, and a
binding for delegations to subordinate instruments.

**Output:** a Regulation Record with a complete `authority_source` block and a
signed endorsement that a GEC can compile to an active Cedar policy.

**Who verifies it:** every governed action's GAR record carries the endorsement
and `resolution_basis` in force at the time, so anyone can check which version
of which provision governed it.

---

## The endorsement authority table

| Law tier | e-LAWS LawType | Designated endorser |
|---|---|---|
| Constitution | Constitution | Cabinet Legislation Bureau (内閣法制局) |
| Act (法律) | Act | Administering ministry (所管府省) |
| Cabinet Order (政令) | CabinetOrder | Administering ministry |
| Ministerial Ordinance (省令) | MinisterialOrdinance | Ministry legal unit |
| Prefectural ordinance (条例) | not in e-LAWS | Prefectural legal affairs unit |
| Municipal ordinance or rule | not in e-LAWS | Municipal legal unit, prefectural co-endorsement (JP-OQ-01) |

**Elevated cases.** `internal_conflict_resolution` (resolving a conflict within
one statute) requires the Cabinet Legislation Bureau as endorser or co-endorser.
`cross_statute_coordination` requires co-endorsement by the administering
ministry of every statute in scope, with quorum "all", and every co-endorser's
signature must be verified before the record is active. The Information-technology
Promotion Agency (IPA) may co-endorse records whose obligations need technical
implementation, certifying that the compiled policy enforces them.

Local ordinances are not in e-LAWS, so a sub-profile for them is future work.
Mapping every law to its administering ministry needs data the e-Gov Law API
does not yet provide (JP-OQ-15).

---

## Worked examples

The examples show encoding mechanics. They are not legal opinions, and the
endorsements in them are illustrative.

**1. APPI Article 20(1): no improper acquisition.** A clear prohibition
(`statute_clear`). `law_id` `415AC0000000057`; `article_ref`
`/Law/LawBody/MainProvision//Article[@Num='20']/Paragraph[@Num='1']`. Endorsed by
the Personal Information Protection Commission, which administers APPI.

**2. Basic Act Article 60(1): evacuation instruction.** A grant of authority
(`rule_type: authority_grant`). The municipal mayor may instruct residents to
evacuate; every other principal, including any AI agent, is routed to the mayor
through HEM. The mayor's judgment that evacuation is necessary is a human
judgment: an agent cannot assert it. It comes from the mayor's decision or from
a standing determination made in advance (for example, for tsunami warnings).
The holder is named with the office identifier `jp.municipal.mayor`.

**3. Basic Act Article 49-11: evacuation support register.** Paragraph 2 makes
advance provision of register information a duty conditioned on the person's
consent; paragraph 3 gives the mayor a power to provide it without consent when
a disaster has occurred or is likely and the mayor deems it particularly
necessary. The statute does not say when one regime gives way to the other. Two
records encode the provision; the paragraph 3 record resolves that transition,
so it is `internal_conflict_resolution` and needs the Cabinet Legislation Bureau
until an instrument fixes the transition point.

**4. Basic Act Article 49-15: individual evacuation plans.** Advance provision
of plan information needs two consents (the person and the support implementer),
whereas the register needs one. Each provision is encoded as written; a record
that reconciles them is an interpretive act with its own endorsement
requirements (§6.5).

---

## Use cases

**Disaster response.** A municipality's disaster agent prepares an evacuation
instruction. The GEC evaluates the Article 60 record: the agent may draft and
recommend, but issuing is routed to the mayor. When the Basic Act is amended,
amendment detection raises `CATALOG_VERSION_CONFLICT` and the policy is
suspended when the amendment takes effect, until it is re-endorsed.

**Local disaster management plans.** Municipal plans (地域防災計画) are required
by statute and must not conflict with the prefectural plan. Encoded as
operation-procedure records, each step that exercises a statutory power links to
the Regulation Record for that power: a step with no linked authority is flagged
as a possible gap, and a step whose authority is amended is flagged for review
with the law.

**Personal information compliance.** An enterprise agent imports APPI records
from the catalog; no Cedar is written by hand. When interpretive guidance
changes the reading of a provision, `INTERPRETATION_SUPERSEDED` suspends the
affected policy, while earlier actions keep their record of the endorsement then
in force.

**Law as Code tooling.** A converter such as C-Law-ed Code retrieves the text,
Law ID, XPath and version from the e-Gov Law API, proposes the operative clause
and checks, logs every machine-proposed field, and routes the draft through
publisher review and regulator verification before endorsement.

---

## How this builds on existing work

**CAP-RRS ([-04](https://datatracker.ietf.org/doc/draft-sato-soos-cap-rrs/))** is
the normative base: the LRI generic schema (§9), the Statute-Primacy Rule (§10)
and the Operational Requirements (§11). This profile adds only Japan-specific
bindings. Where the two conflict, CAP-RRS governs.

**e-LAWS and the e-Gov Law API** are the data source, used as they are.

**CAP ([-06](https://datatracker.ietf.org/doc/draft-sato-soos-cap/))** is the
enforcement layer. The chain: CAP (enforcement) → CAP-RRS (records and
compilation) → this profile (Japanese statutory sources) →
[CAP-RRS-OP](https://datatracker.ietf.org/doc/draft-sato-soos-cap-rrs-op/)
(operation procedures that exercise statutory powers).

---

## Related work

**AI臨調 discussion paper (Themes 21 and 22).** The paper asks who has authority
to fix the interpretation when legal text is converted to code, and how
retroactivity and trust protection apply when interpretations change. The
endorsement model, `INTERPRETATION_SUPERSEDED` and the GAR record are this
profile's answers.

**Other LRI profiles.** CAP-RRS-04 also defines LRI profiles for the EU (ELI) and
the US (USLM), and a generic profile for jurisdictions publishing in Akoma Ntoso.
The Japan profile is one of these bindings of the same generic schema.

---

## Security

- Endorsements are signed; forging one requires the authority's key. Key compromise affects every record that key endorsed, so catalogs must support key rotation and GECs must pin keys.
- `law_id`, `article_ref` and `version_identifier` must come from the e-Gov Law API, never from a language model. Machine-proposed content is logged and reviewed by a person before endorsement.
- Every `article_ref` is re-resolved at each amendment check. A reference that no longer resolves to exactly one element is treated as an amendment.
- Responses from the provisional interpretation registry must be signed. A government-operated endpoint would remove the SOOS project from that trust chain.

---

## Open issues

Fifteen open issues are listed in §10 of the text. The main ones: prefectural
co-endorsement (JP-OQ-01); APPI rules for public bodies (JP-OQ-05); XPath
stability across the corpus (JP-OQ-06); references to the Disaster Management
Agency once it is established (JP-OQ-07); catalog hosting on e-Gov (JP-OQ-08);
who records that an office holder cannot act (JP-OQ-14); and a mapping from
each law to its administering ministry (JP-OQ-15).

---

## SOOS stack context

An informational profile of CAP-RRS (Layer 3, Policy). It adds no layer to the
stack. Related drafts: [CAP](/drafts/cap) · [CAP-RRS](/drafts/cap-rrs) ·
[GAR](/drafts/gar) · [HEM](/drafts/hem)

---

## Contribute

- [Full text of -01](https://github.com/soosproject/soos-drafts/blob/main/cap-rrs-jp/draft-sato-soos-cap-rrs-jp-01.txt)
- [File an issue](https://github.com/soosproject/soos-drafts/issues)
- Contact: [tomsato@myauberge.jp](mailto:tomsato@myauberge.jp)
