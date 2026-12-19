---
title: Define applicability and consistent cross-artifact selection
number: 0008
authors:
  - "@jpower432"
status: provisional  # provisional | implementable | implemented | deferred | rejected | withdrawn | replaced
created: 2026-12-10
last-updated: 2026-12-18
tracking-issue: https://github.com/gemaraproj/enhancements/issues/8
affected-repositories:
  - gemaraproj/gemara
  - gemaraproj/go-gemara
  - gemaraproj/gemara-react
  - gemaraproj/gemara-python
  - gemaraproj/website
replaces: []
replaced-by: []
related-adrs: []
---

# 0008: Define applicability and consistent cross-artifact selection

## Summary

Scope defines who or what a Policy governs. Applicability determines which rules apply to each item
inside that governed group, based on its traits or conditions. Gemara's schema blurs the two, and it
points from one artifact to another's entries in several inconsistent ways. Most of the confusion about
applicability comes from that inconsistency, not from the concept.

This proposal defines the terms, gives every cross-artifact pointer one shape, and makes a Policy's
**profile** the one place that selects requirements by applicability. A control or guidance catalog
declares **applicability groups**, and each entry lists the groups it belongs to. A Policy's profile
selects groups and entries from each catalog it adopts. Logs record that selection and never make one.
The proposal also moves applicability groups off the metadata shared by every artifact type, removes
applicability from vectors and mapping targets, and replaces `scope.groups` with a named dimension.

## Motivation

Applicability is being decided piecemeal in
[gemara#653](https://github.com/gemaraproj/gemara/issues/653),
[gemara#644](https://github.com/gemaraproj/gemara/pull/644),
[gemara#589](https://github.com/gemaraproj/gemara/pull/589),
[gemara#660](https://github.com/gemaraproj/gemara/pull/660),
[gemara#706](https://github.com/gemaraproj/gemara/issues/706), and
[proposal 0005](https://github.com/gemaraproj/enhancements/pull/6). Those threads depend on each other,
and none of them can settle it alone.

### Pointers between artifacts have no single shape

`reference-id` is meant to name an entry in the artifact's own `metadata.mapping-references`. Some
pointers follow that, and some do not:

| Pointer | Today |
|:---|:---|
| `#EntryMapping` (evidence, Policy risks, guideline `extends`) | `reference-id` + `entry-id`. Consistent. |
| MappingDocument source and target | `reference-id` + `entry-id`. Consistent. |
| `#MultiEntryMapping` (catalog `imports`, AuditLog `criteria-reference`) | `reference-id`, then `entries: [{reference-id}]`: an entry id sits in a field named `reference-id`. |
| Policy `imports.catalogs` and `imports.guidance` | `reference-id`, with entry ids as bare strings in `exclusions` and in constraint `target-id`. |
| Assessment plan | `requirement-id` alone: no `reference-id`, so it cannot say which imported catalog the requirement comes from. |

Catalog `imports` and Policy `imports` share a name and do different things: one pulls entries into a
catalog, the other adopts a catalog's requirements. A careful reader who follows these shapes can
arrive at a structure that is valid but means something else. Put plainly (scope is what is governed,
applicability categorizes requirements, groups are like control families), the model is clear. The
schema should say the same thing without needing the explanation.

### The schema defines applicability six ways

Each place that carries `applicability` describes it differently:

| Where | What its comment says |
|:---|:---|
| `metadata.applicability-groups` | "classify within this artifact to specify scope" |
| Assessment requirement | "situations where this text functions as a requirement" |
| Guideline | "contexts in which this guideline applies" |
| Vector | "contexts in which this vector can manifest" |
| Mapping target | "contexts in which this target mapping holds" |
| `#AssessmentLog` | "elevated from the Layer 2 Assessment Requirement to aid in execution and reporting" |

The Policy `#Scope` and `#Dimensions` comments then define scope as "applicability", while the
metadata comment defines applicability as "scope". This is history: early Layer 3 put in-scope and
out-of-scope filters on each imported catalog, so scope did the selecting. Scope later moved to the
Policy as a description of what it governs, and the comments did not change. `scope.groups` has no
comment at all, and its name invites selecting catalog entries through it.

### Frameworks name the two halves differently

A catalog offers named sets of requirements ahead of time, and an organization decides which apply.
Established frameworks use different words for each half:

| | Offered by the catalog | The decision | Reusable decision |
|:---|:---|:---|:---|
| CIS Benchmarks | profile ("Level 1 – Server") | (none) | (none) |
| OSCAL | profile | profile, then the SSP for one system | profile |
| NIST SP 800-53B | baseline | tailoring, giving a tailored baseline | overlay |
| ISO 27001 | (none) | Statement of Applicability | (none) |

Gemara keeps the term it has for the offered half: a catalog declares applicability groups. They are
not baselines: a group is a named category, and membership alone defines it. TLP levels classify data,
and CIS server and workstation profiles are siblings, not steps. For the decision, Gemara uses the
OSCAL term: a Policy's **profile**. Converting a Policy into an OSCAL profile is already requested in
[go-gemara#178](https://github.com/gemaraproj/go-gemara/issues/178). What is still missing is the
justification for exclusions, tracked in
[gemara#641](https://github.com/gemaraproj/gemara/issues/641).

### People use it as a tag

`applicability` is the only multi-valued list on a catalog entry, it is required on assessment
requirements, and its comments read like a general tag. So it collects every tagging need. Of the
published catalogs we found, three use it as groups a Policy selects from and the rest use it as tags:

| Catalog | Type | Values | Used as |
|:---|:---|:---|:---|
| FINOS CCC | ControlCatalog | `tlp-clear` … `tlp-red` | applicability groups by data sensitivity |
| OSPS Baseline | ControlCatalog | `maturity-1` … `maturity-3` | applicability groups by project reach |
| NIST SP 800-53 Rev 5 ([ComplianceAsCode export](https://github.com/ComplianceAsCode/content/blob/master/utils/nist_sync/gemara/guidance.py)) | GuidanceCatalog | `low`, `moderate`, `high` | applicability groups from the 800-53B baselines |
| CIS Fedora (ComplyTime) | ControlCatalog | `fedora-linux` on all 289 requirements | a tag for the asset type |
| ComplyTime branch protection | ControlCatalog | `github-repos`, `gitlab-repos` | a tag for the asset type |
| Agent Threat Rules | ControlCatalog | `at-write`, `request-path`, … | a tag for the pipeline stage |
| CNCF Cloud Native Security Controls | GuidanceCatalog | `CNSWP-v1.0`, `SSCP-v1.0` (declared, never set) | a tag for the source paper |

Gemara's own guidance how-to teaches the tagging use: its example declares `containerized_workloads`,
`ci_cd`, and `github_repositories` as applicability groups.

Contributors want more of it. In #653, tags on risk, threat, and vector catalogs would let an
authoring tool hide desktop threats while someone writes a mobile risk, and check that a risk only cites
threats with matching tags. [gemara#754](https://github.com/gemaraproj/gemara/issues/754) asks for the
same thing through catalog `imports` on every artifact type: tag MITRE ATT&CK vectors `Enterprise` or
`Mobile` and a CRA guidance catalog `PDE` or `Reporting`, show an author only the entries that match,
and reject a document that cites an entry outside them. In
[finos/common-cloud-controls#1321](https://github.com/finos/common-cloud-controls/issues/1321), a tag
would tell a test implementer whether a requirement needs a behavioral test, a policy check, or a human.
These are real needs. They are tagging and filtering, not a decision about what applies. ATT&CK's
Enterprise and Mobile are platforms, which describe the kind of asset; `Reporting` is a domain, which
a catalog group already covers.

They also show the `imports` confusion described above. A threat catalog does not reach vectors
through `imports`: each threat cites vectors in its own `vectors` field, and a risk cites threats in
`threats`. Catalog `imports` pulls entries into the catalog itself. What #754 wants to limit is what a
document may cite, which no `imports` field controls.

### Selection happens outside the schema

The schema has one selection point, `#CatalogImport.applicability`, which is on `main` but not in a
release. No tool reads it. Every tool that selects takes the selection from its own configuration:

- **Privateer** reads `policy.applicability` from its plugin config, per service, and passes it to
  go-gemara's `ControlEvaluation.Evaluate`. An assessment whose applicability matches none of those
  values is recorded `Not Applicable`. The config struct carries a TODO to replace it with a Gemara
  Policy.
- **complypack** takes a `scope` list of applicability groups on its `get_assessment_requirements`
  tool. When it resolves a Policy, it applies the import's `exclusions` but never reads an
  applicability selection from it.
- **complyctl** writes `applicability: ["default"]` on every assessment log
  ([complyctl#1014](https://github.com/complytime/complyctl/issues/1014)).

Because the decision lives in tool configuration, two tools can evaluate the same Policy against
different requirements, and neither log says why.

### A Policy meets evidence from two directions

Evaluation results reach a Policy in two ways, and both are common.

**Top-down.** An organization adopts a Policy and enforces it. The Policy exists before any evaluation,
so tools resolve the requirements in play first and evaluate only those. OpenSSF requiring OSPS
Baseline maturity level 1 on every project it governs is an example.

**Bottom-up.** A supplier evaluates its component against a whole catalog once and publishes the
results as candidate evidence. Each organization that uses the component applies its own Policy to
that evidence. No single Policy drove the evaluation, and each consumer reaches its own decision from
the same results. Due diligence on third-party components under the EU Cyber Resilience Act
(Article 13(5)) works this way: the manufacturer integrating a component decides what applies, not the
supplier.

The bottom-up direction puts two demands on the schema:

- Shared results must say which applicability groups each requirement belongs to, so a consumer can
  apply its Policy without fetching the catalog or running the evaluation again.
- A requirement the supplier did not evaluate stays a gap for every consumer whose Policy selects it.
  Applying a Policy must not hide it.

### Assurance is a different vertical

Catalog `groups` are horizontal: they divide a catalog into domains, such as Access Control and
Governance in the OSPS Baseline. Applicability groups are vertical: they cut across every domain.
Frameworks with tiers often have a second vertical that is easy to mistake for applicability:
assurance, or how rigorously compliance is shown and who verifies it.

FedRAMP keeps the two apart. Its Low, Moderate, and High impact levels come from FIPS 199 and select a
control baseline. Its [Certification Classes](https://www.fedramp.gov/2026/agencies/use/classes/) A to
D describe the "depth, frequency, and quality" of the certification data a provider commits to share,
and FedRAMP says they are not one-for-one replacements for impact levels. The EU Cyber Resilience Act
works the same way. The essential requirements in Annex I apply to every product with digital
elements; an important product's class changes the conformity assessment procedure, meaning who
verifies the product, not which requirements apply.

Assurance does not change which requirements are in play, so it is not part of applicability. In
Gemara it belongs to a Policy's `adherence`: an assessment plan's `frequency`, its `evaluation-methods`
(type, mode, and executor), and its `evidence-requirements`. The two verticals meet at the assessment
plan: the profile says which requirements a plan can cover, and assurance says how hard each one is
checked.

### Goals

- Define scope, applicability, applicability groups, catalog groups, and a Policy's profile in terms
  that match the schema.
- Give every pointer from one artifact to another's entries the same shape.
- Make a Policy's profile the one place that selects requirements, by applicability group and by entry
  id, and require every selection to be explicit.
- Limit applicability groups to the catalogs a Policy selects from, control and guidance catalogs, and
  move their declaration off the shared `#Metadata`.
- Remove applicability from vectors and mapping targets, and replace `scope.groups` with a named,
  documented dimension.
- Define how logs record the selection, and which result a filtered requirement gets.
- Support both directions: a Policy that drives an evaluation (top-down) and a Policy applied to
  results someone else published (bottom-up).
- Say where tagging uses go instead.

### Non-Goals

- **Labels.** A descriptive, multi-valued tag that any catalog could carry, for display and filtering
  in tools. It covers the tagging uses above, the authoring tool described in #653, and the filtering
  and citation checks in #754. A separate proposal should define it, including the shared vocabulary
  that consistency checks between documents would need: a threat tagged `mobile` and a risk tagged
  `Mobile` must match for a check to work. A Policy's profile never selects by label. Assessment
  plans could address requirements by label once labels exist, as CCC needs for assigning evaluation
  methods; that is addressing, not a decision about what applies.
- **Exclusion rationale.** Recording why a Policy excludes a requirement is
  [gemara#641](https://github.com/gemaraproj/gemara/issues/641).
- **Assurance as a selectable vertical.** A Policy can already require an independent executor, a
  tighter frequency, and more evidence, but it cannot vary assurance by class within one Policy, and
  Gemara has no shared vocabulary for assurance levels. That design belongs with assessment plans
  ([proposal 0005](https://github.com/gemaraproj/enhancements/pull/6)) or a follow-up.
- **Capability-based relevance.** Whether a requirement matters to an asset because of the capabilities
  it has is a different axis. A follow-up proposal should design it.
- **How an asset's class is decided.** Rules such as "runs containers, so CRA Class II" are
  classification logic. Making that reasoning recordable belongs with assets and impact
  ([gemara#636](https://github.com/gemaraproj/gemara/issues/636)).
- **Linking evaluation targets to the items they belong to.** A repository's log can say which Policy
  and selection it ran under, but nothing records that the repository belongs to a given project. That
  is asset inventory ([enhancements#3](https://github.com/gemaraproj/enhancements/issues/3)).
- **Requirements that name the kind of target they are about.** Some catalogs mix requirements about
  the governed item with requirements about its parts: the OSPS Baseline has governance and
  documentation requirements about the project, and branch protection requirements about each
  repository. Evaluating every repository against both repeats the project-level ones once per
  repository, with no single authoritative result. Saying which kind of target a requirement is about
  belongs with assets ([enhancements#3](https://github.com/gemaraproj/enhancements/issues/3)).
- **Checking that references resolve.** This proposal defines the shape of a pointer.
  [Proposal 0009](https://github.com/gemaraproj/enhancements/pull/10) checks that each one resolves.
- **Selecting by applicability in catalog `imports`.** A catalog that pulls in another catalog's
  entries names them by id. The request for it
  ([gemara#754](https://github.com/gemaraproj/gemara/issues/754)) is about limiting what an author can
  cite, which is a view in a tool and a consistency check; that belongs to labels and
  [proposal 0009](https://github.com/gemaraproj/enhancements/pull/10). Deciding what applies happens in
  a Policy's profile, not in a catalog. Selecting by group in `imports` would also need a rule for which
  groups the imported entries carry in the importing catalog
  ([gemara#436](https://github.com/gemaraproj/gemara/issues/436)).
- **Named, reusable selections** shared across Policies, like NIST overlays, and policy inheritance.
- **Linking scope dimensions to applicability groups.** A Policy's scope says who is governed, and its
  profile records what applies to them. Checking that the two agree, such as `sensitivity: red`
  against CCC's `tlp-red`, is [gemara#706](https://github.com/gemaraproj/gemara/issues/706).
- **The rest of scope.** How scope dimensions combine (whether `in` lists across dimensions all have to
  match, and whether `out` overrides `in`) and how scope refers to the items it governs depend on a
  model of those items. That belongs with assets
  ([enhancements#3](https://github.com/gemaraproj/enhancements/issues/3)). Until then scope stays
  descriptive, and no tool selects requirements from it.
- **Ordered applicability groups.** Groups are unordered sets. See [Membership](#membership).

## Proposal

### Definitions

> **Scope** defines who or what is governed: the target group, system, or environment.
>
> **Applicability** determines which specific rules apply to each item inside that governed group,
> based on its traits or conditions.

A Policy's scope expresses who or what is governed, and the Policy's owner chooses what applies. The
traits are those of a kind of governed item, not of one instance: a project at maturity level 2, a
storage service that holds TLP-red data. The owner decides what applies to each kind ahead of time,
and the profile records that choice. Scope does not need to express the trait. Whether one particular
repository has made a release is a fact the evaluator finds at run time, and it is recorded as a
result, not as applicability.

The governed item is not always what gets evaluated. An open source project at maturity level 2 is in
a Policy's scope, and it has repositories in its inventory. Each repository is evaluated, and its
evaluation log is evidence about the project. The trait belongs to the project: a repository has no
maturity level of its own, so it is evaluated under the selection made for its project. Whether the
project meets the Policy is concluded from that evidence, for example in an audit of the project; the
schema leaves how results roll up to tools.

The schema carries applicability through three things:

- **Applicability groups.** A control or guidance catalog declares named groups for the traits or
  conditions its requirements depend on, such as a data classification or a maturity level. Each entry
  lists the groups it belongs to.
- **A profile.** A Policy's selection from each catalog it adopts: the groups and entries it takes,
  less the entries it excludes. The profile is the applicability decision for the items the Policy
  governs. In the Gemara model a Policy is a set of rules: the profile selects the guidelines and
  requirements that become the Policy's rules, and the Policy's constraints add to them.
- **Results.** A log records the selection that was applied and what was found on each target.

Two other terms sit beside them:

- **Catalog groups** organize a catalog, like control families. Each entry belongs to exactly one.
- **`#Group`** is a shape (id, title, description). Catalog groups and applicability groups both use
  it; what a group means comes from the field that holds it.

An applicability group is not:

- **A tag.** Asset types (`fedora-linux`), pipeline stages (`at-write`), and sources (`CNSWP-v1.0`)
  describe an entry. They belong to labels. The shape is the same; the difference is purpose. A
  catalog author declares an applicability group so that a Policy can select it, and an entry's
  membership is a commitment.
- **A catalog group.** An entry belongs to one catalog group and to any number of applicability groups.
- **Scope.** Scope says who or what is governed. Applicability says which rules each of them must
  meet.
- **Assurance.** How often a requirement is checked, how, by whom, and with what evidence belongs on
  the assessment plan.

Applicability groups are curated, not computed. A catalog whose requirements vary along more than one
axis declares a group for each combination it supports, as CIS does with "Level 1 – Server". Tools
never combine groups to build a new one.

### Where it lives

| Artifact | Role |
|:---|:---|
| ControlCatalog | Declares applicability groups. Each assessment requirement lists the groups it belongs to. |
| GuidanceCatalog | Declares applicability groups. Each guideline may list the groups it belongs to. |
| Policy | Its scope says who or what is governed. Its profile records the owner's choice of what applies. Its assessment plans address requirements the profile put in play. |
| EvaluationLog | Records the selection once, when one was applied. Each assessment keeps its requirement's own groups. |
| Everything else | No applicability groups. Pointers into other artifacts name entries by id. |

### Addressing

Every pointer from one artifact to another's entries follows one rule:

- `reference-id` always names an entry in the artifact's own `metadata.mapping-references`, and
  nothing else.
- One entry in the referenced artifact is named by `entry-id`. Several are named by `entries`.
- Anything that qualifies the pointer, such as applicability, exclusions, constraints, or remarks, sits
  beside it.

| Pointer | Change |
|:---|:---|
| `#MultiEntryMapping` (catalog `imports`, AuditLog `criteria-reference`) | Each item in `entries` names its entry with `entry-id`, not `reference-id`. |
| Policy `imports.catalogs` and `imports.guidance` | Move to the profile (below). Entry ids go in `entries` and `exclusions`. |
| Policy `imports.policies` | Stays. Policy `imports` keeps only this list. |
| Constraint | `target-id` becomes `entry-id`. |
| Assessment plan | `requirement-id` becomes `reference-id` + `entry-id`, so a plan says which catalog its requirement comes from. How many entries one plan covers is [proposal 0005](https://github.com/gemaraproj/enhancements/pull/6). |
| `#EntryMapping`, MappingDocument | Already follow the rule. |

### Selection

A Policy's profile selects from each catalog or guidance catalog it adopts, by applicability group, by
entry id, or both, and can exclude entries:

```yaml
profile:
  catalogs:
    - reference-id: OSPS-B
      applicability: [maturity-1, maturity-2]
      exclusions: [OSPS-AC-04.01]
  guidance:
    - reference-id: NIST-800-53
      entries: [AC-2, AC-3]
```

The field is `profile`, the OSCAL term for a selection from catalogs. It holds the selection, not the
result: resolving it gives the guidelines and requirements that become the Policy's rules. The schema
does not name the field `rules`, because in ComplianceAsCode, XCCDF, and OSCAL component definitions
a rule is a technical check.

`imports` then means the same thing in every artifact: pull in another artifact's content as it is.
A catalog's `imports` pulls in entries from another catalog, and a Policy's `imports` pulls in other
Policies whole, as settled for policy inheritance in
[website#16](https://github.com/gemaraproj/website/issues/16). Selecting what applies happens only in
the profile.

Each item must select something: `applicability`, `entries`, or both. There is no default that takes
the whole catalog. A Policy that wants all of it lists every group, which records the decision
explicitly, as a Statement of Applicability would.

The fields combine as an intersection:

1. **Entries.** Entry ids name the candidates. A control id stands for all of its requirements. With no
   entry ids, every entry in the catalog is a candidate.
2. **Applicability.** If groups are selected, keep only candidates that belong to at least one of them.
3. **Exclusions.** Remove excluded entries last.

A guideline that lists no applicability groups can be selected only by id.

A profile applies to every item the Policy governs. A Policy whose owner wants different
requirements for different kinds of item splits into one Policy per kind. A manufacturer whose mobile
devices are sold in the EU and elsewhere writes one Policy for the EU-market devices, whose profile
adopts the CRA guidance, and one for the rest, which does not. Being sold in the EU is a trait of the
kind of product, so it is an applicability decision, made by choosing catalogs.

Stacked groups need nothing extra: an entry lists every level it belongs to, so a maturity-2 Policy
selects `maturity-2` alone.

Two examples from the OSPS Baseline show how this works:

- **A floor.** OpenSSF requires every project in its purview to reach maturity level 1 or higher. Its
  Policy's scope covers those projects, and its profile selects `maturity-1`. "Or higher" needs
  nothing more, as long as each level 1 entry also lists the higher levels, as OSPS-AC-01.01 does: a
  project working at level 2 or 3 then meets every level 1 requirement.
- **A self-declared level.** A project writes its own Policy, scoped to itself, whose profile selects
  `maturity-2`. The Policy is the project's declaration of the level it holds itself to; the
  evaluations of its repositories show whether it meets it. A tool can check from the catalog alone
  whether the project's selection contains every requirement in OpenSSF's floor. The project does not
  need to import OpenSSF's Policy.

A project's achieved level is a conclusion from evidence, not an input to either Policy. Finding out
which projects reach level 2 is a full catalog evaluation filtered by `maturity-2` afterwards.

The profile is the only place that selects by applicability. Assessment plans address requirements
the profile put in play and cannot bring back what it left out. Catalog `imports`, mapping references,
entry mappings, and MappingDocument targets name entries by id.

A tool can still filter what it shows a user, for example by label. That filter is a view, not an
applicability decision, and the schema does not record it.

### Membership

Applicability groups are unordered sets: an entry is in play when it belongs to any selected group. An
entry lists every group it belongs to. When a catalog's groups stack, as maturity levels do, an entry
needed at every level lists every level, as the OSPS Baseline does (OSPS-AC-01.01 lists `maturity-1`,
`maturity-2`, and `maturity-3`).

Ordering would force every catalog's groups into a ladder, and not all are one: CIS server and
workstation profiles are siblings. A catalog that lists only the lowest tier relies on an ordering
Gemara does not define. ComplianceAsCode's RHEL9 control catalog lists `accounts_tmout` under only
`rhel9-moderate` ("only required from moderate baseline up"). A Policy that selects `rhel9-moderate`
would get the 22 rules first required at moderate, not the 405 a moderate system needs. That catalog
would need to list every group each rule belongs to.

### Logs reflect the decision

Applicability groups and the profile belong to the definition layers (1 to 3). The measurement layers
(5 to 7) record the selection and never make one. An evaluator applies a selection to a target; it does
not choose its own.

**The selection is recorded once per log.** An EvaluationLog has one target, and that target is
evaluated under the selection made for the item it belongs to, so the selection is the same for every
assessment in the log. When a selection was applied, the log names the Policy and the groups
it selected from each catalog. A log with no selection, such as a full catalog evaluation, leaves this
out: every requirement was in play. Only a Policy selects. A tool that filters requirements by its own
configuration during a run is not making a selection, and what it skips is a run-time result (see
below).

**Each assessment keeps its own groups.** An assessment log's `applicability` lists the groups the
requirement belongs to, as it does today. A consumer can then apply its own Policy to the results
without fetching the catalog.

**Results.** Each outcome answers one question: does anyone claim the requirement does not apply?

| Outcome | Meaning |
|:---|:---|
| Absent from the log | The Policy's selection left it out, before the run or when results were filtered afterwards: not listed, not in a selected group, or excluded. |
| `Not Applicable` | The evaluator found during the run that a precondition of the requirement is false: a condition in its text (a repository with no releases, a host without the service a rule configures), or applicability groups that match none the run was given. The `message` must name the precondition. |
| `Not Run` | The requirement applies and no evaluation was attempted: no check exists, the run stopped, a manual step is pending, or someone skipped it on purpose. The `message` should give the reason. |
| `Unknown` | An evaluation began and reached no verdict. |

A selection is a Policy's decision about a kind of thing. `Not Applicable` is a finding made during one
run.

**What makes a requirement not apply.** A requirement does not apply on a target when a condition it
depends on is false there. The requirement presupposes something the target does not have: a rule
about sshd's configuration presupposes sshd, and a rule about release branches presupposes releases.
The evaluator checks the condition, finds it false, and names it in the `message`.

The condition has to be a precondition of the requirement, not what the requirement asks for. The
same finding can give different results:

- "telnet must not be installed" asks for absence, so a host without telnet is `Passed`.
- "If sshd is installed, root login must be disabled" presupposes sshd, so a host without it is
  `Not Applicable`.

A run can also be given applicability groups, as Privateer is through its plugin config. Only a Policy
selects, so a requirement whose groups match none the run was given is not dropped. The evaluator
records it `Not Applicable`, and the `message` names both lists, as go-gemara does today. Such a
requirement never starts, so `start` stays optional for `Not Applicable`.

A precondition of the check is different from one of the requirement. When a method needs data the
requirement does not ask for, such as a Security Insights file that OSPS does not require, a target
without that data still has to meet the requirement. The result is `Needs Review` when another method
or a person can answer it, and `Unknown` when nothing can. Privateer's GitHub plugin already reports a
missing Security Insights file as `Needs Review`.

`Not Applicable` is a finding, and it is not a failure. It needs a positive answer about the
condition:

- When the evaluator cannot tell whether the condition holds, for example because it cannot read
  the package list, the result is `Unknown`.
- Missing evidence for what the requirement asks is `Failed` or `Unknown`, never `Not Applicable`.

The term means something else in a Statement of Applicability. There, "not applicable" records a
scoping exclusion with a justification, which this proposal calls the selection. Readers from GRC
will bring that meaning with them, so the `#Result` documentation should say that `Not Applicable`
is the evaluator's finding during a run
([gemara#779](https://github.com/gemaraproj/gemara/issues/779)).

A requirement that was in play but has no entry in the log counts as `Not Run`. Absence means
"filtered" only for requirements the recorded selection left out, which is why the selection must be
recorded whenever one was applied.

The rules are the same in both directions. Top-down, a tool resolves the selection first and evaluates
only what is in play. Bottom-up, a consumer applies its Policy to results that cover the whole catalog
and drops what its selection leaves out, even entries that failed. Entries that were `Not Run` and are
in play for the consumer stay, as the consumer's gap. A requirement the supplier never evaluated does
not disappear because a consumer filtered the results.

A deliberate skip that outlasts one run is an exception, not a result. It belongs in the Policy as an
accepted risk, with a justification.

### Adding applicability groups elsewhere later

Another catalog type can declare applicability groups if a proposal shows that a Policy selects its
entries. It declares them the same way, and a profile can select from it. No new concept is needed.

## Design Details

This section records the decisions so far. It will be completed before the proposal moves to
`implementable`.

### Schema changes

Catalogs:

- Add a top-level `applicability-groups` list (`#Group` entries) to `#ControlCatalog` and
  `#GuidanceCatalog`, next to `groups`. Deprecate `metadata.applicability-groups`.
- Keep the per-entry `applicability` field as it is: required on assessment requirements, optional on
  guidelines.
- Remove `applicability` from `#Vector` and `#MappingTarget`, along with the VectorCatalog validation.
- In `#MultiEntryMapping`, name each entry with `entry-id`.

Policy:

- Move `imports.catalogs` and `imports.guidance` into the profile; `imports` keeps `policies`.
  `#CatalogImport` and `#GuidanceImport` gain `entries`, and each must set `applicability`,
  `entries`, or both. `#GuidanceImport` gains `applicability`
  ([gemara#644](https://github.com/gemaraproj/gemara/pull/644)).
- Rename the constraint's `target-id` to `entry-id`.
- In `#AssessmentPlan`, replace `requirement-id` with `reference-id` and `entry-id`.
- Replace `groups` in `#Dimensions` with `units`: the organizations or organizational units a Policy
  governs, such as the projects under a foundation or a business unit. `users` stays for user roles.

Logs:

- Add an optional field to EvaluationLog that records the selection: the Policy, as a mapping
  reference, and the groups selected from each catalog. Tools must set it whenever they applied a
  selection; CUE cannot check that. *(Author's call on the name and shape.)*
- Define every `#Result` value in its doc comment, using the meanings in
  [Logs reflect the decision](#logs-reflect-the-decision).
- Add no applicability field to EnforcementLog or AuditLog. An EnforcementLog reaches the decision
  through the Policy method and plan it references. An AuditLog does not reference a Policy today; an
  auditor who needs the decision names the Policy among the audit `criteria`. *(Author's call: no
  consumer needs the field in those logs today.)*

Comments:

- Rewrite the comments on `#Scope`, `#Dimensions`, every remaining applicability field, and every
  pointer to match the definitions and the addressing rule
  ([gemara#707](https://github.com/gemaraproj/gemara/issues/707)). Each comment says where its values
  come from, and none defines scope, applicability, or groups in terms of the others.

### Schema Compatibility

`collections.cue`, `metadata.cue`, and `mapping_inline.cue` are stable, so two changes need a path
through v1:

1. **Applicability groups.** Add the top-level field alongside the metadata field. For the rest of v1,
   a ControlCatalog that lists controls must declare groups in exactly one of the two locations, and a
   GuidanceCatalog may use either but not both. Other artifact types that set
   `metadata.applicability-groups` still validate; the field is deprecated and has no meaning there.
   Remove the metadata field in v2. ControlCatalog today requires `metadata."applicability-groups"`
   whenever controls are listed; letting the new location satisfy that loosens a requirement, which
   does not break existing documents.
2. **`#MultiEntryMapping`.** For the rest of v1, each item in `entries` names its entry with exactly
   one of `entry-id` or `reference-id`; `reference-id` there is deprecated. Remove it in v2. The change
   is on the type, so it covers catalog `imports` and AuditLog `criteria-reference` alike.

`Policy`, `AuditLog`, `VectorCatalog`, `MappingDocument`, and `GuidanceCatalog` are experimental, so the changes to
them can ship in a minor release. The Policy changes should land before Policy is promoted to stable
([gemara#529](https://github.com/gemaraproj/gemara/issues/529)).

The new EvaluationLog field is optional, so adding it is a minor change. The result definitions
document `Not Applicable` without changing its shape, and they match how go-gemara and Privateer use
it today.

### Tooling

- **go-gemara:** read applicability groups from the new location, and expose one function that applies
  a Policy's selection, before a run or to results afterwards, which the other tools can share.
  `ControlEvaluation.Evaluate` keeps its applicability parameter: a requirement it skips is a run-time
  `Not Applicable`, and its message already names both lists.
- **Privateer:** when given a Gemara Policy, leave out of the log what its selection leaves out and
  record the selection. Applicability from plugin config stays a run setting, so what it skips stays
  `Not Applicable`.
- **complyctl and complypack:** resolve requirements through the Policy's profile and record the
  selection ([complyctl#1014](https://github.com/complytime/complyctl/issues/1014)).
- **Published catalogs:** move applicability groups out of metadata, and rename `reference-id` to
  `entry-id` in catalog `imports` entries. Catalogs that use applicability as a tag keep validating;
  they move those values to labels once labels exist.
- **Website:** replace the guidance how-to example, which teaches tags as applicability, and write the
  concepts page from the definitions above
  ([website#89](https://github.com/gemaraproj/website/issues/89)).

### Open Questions

1. **Assessment plans.** Proposal 0005 defines a plan selector (`requirement-ids`, `control-ids`,
   `applicability`, `exclusions`). Its main example, `applicability: [behavioural]`, is assurance, not
   applicability, and a plan never needs to narrow by group, because a profile already covers one kind
   of item. This proposal expects plans to address requirements with the shape above, without
   `applicability`. Does 0005 agree?
2. **Guidelines with no groups.** This proposal makes them selectable only by id. #644's doc comment
   says they "remain in play". Change the comment before #644 merges, or keep them in play once their
   catalog is adopted?
3. **Who ran a derived log.** A consumer who applies its Policy to a supplier's results is the
   author of the derived log, but did not run anything. Under
   [gemara#506](https://github.com/gemaraproj/gemara/pull/506), an assessment without an `executor`
   is credited to the log's author, which would credit the consumer. Should a derived log set every
   `executor`, or point back to the log it came from? Recording that link needs a field the schema
   does not have, so it may belong to a provenance proposal instead.
4. **Who states a requirement's precondition.** Whether a condition is a precondition or what the
   requirement asks for decides between `Not Applicable` and `Passed` or `Failed`. Should the catalog
   author state it in the requirement text, or in a field of its own? If only the evaluator decides,
   a tool can turn a failure into `Not Applicable` and nothing in the log shows it.

### Test Plan

To be written before `implementable`.

## Alternatives Considered

To be written before `implementable`. Candidates so far:

- **Keep applicability as a general tag.** Every catalog keeps using it for anything. Rejected: it
  cannot mean a selection point and a tag at once, and selection by tag goes wrong as soon as a catalog
  mixes axes.
- **Let a Policy select by label.** Rejected: it gives labels applicability meaning, and selecting
  `level-1` and `server` needs a rule for combining axes. Curated groups avoid both.
- **Rename applicability groups to profiles, CIS style.** Rejected: it would rename a stable field,
  and it would take the word OSCAL uses for the decision.
- **Ordered applicability groups.** Rejected: not every catalog's groups form a ladder.
- **Make applicability optional on assessment requirements.** Rejected: it would break every consumer
  that expects a value, and it would hide tagging uses rather than move them.
- **Default to the whole catalog when a profile selects nothing.** Rejected: the decision would be
  implicit.
- **Name selections as their own artifact**, as OSCAL profiles do.

## Drawbacks

To be written before `implementable`. Known so far: until labels exist, catalogs that use
applicability as a tag have nowhere to move those values.

## Implementation History

- 2026-12-10: Proposal opened
- 2026-12-12: Scope widened to cross-artifact addressing
- 2026-12-15: Addressed gemara#754 (applicability filtering in catalog `imports`)
- 2026-12-18: Defined what makes a requirement `Not Applicable` (gemara#779)
