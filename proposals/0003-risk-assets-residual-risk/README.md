---
title: Assets, risk assessment and residual risk across the layers
number: 0003
authors:
  - "@jpower432"
status: provisional
created: 2026-12-05
last-updated: 2026-12-05
tracking-issue: https://github.com/gemaraproj/enhancements/issues/3
affected-repositories:
  - gemaraproj/gemara
  - gemaraproj/go-gemara
  - gemaraproj/gemara-python
  - gemaraproj/website
replaces: []
replaced-by: []
related-adrs: []
---

# 0003: Assets, risk assessment and residual risk across the layers

## Summary

Gemara can say that a risk exists and that a policy mitigates or accepts it. It
can't say what is at risk, how likely and how bad the risk is in a given setting,
which controls a policy relies on to treat it, or how much risk is left once it has
been treated. This proposal fills in that chain from end to end. A `RiskCatalog`
gains a data classification scheme and kinds of asset, so a shared risk scenario
names what it harms and how. A `Policy` rates each scenario for the assets in its
scope, links the controls that treat it, and records the residual risk it plans to
leave, including risk it accepts, shares or delegates. Evaluated resources name the
kind of asset they are, so a finding takes its severity from the risk it touches.
That severity is what lets people sort a long list of findings. When several
evaluation logs disagree, the plan's rules settle them into one validated finding
that keeps every log behind it. An audit can then compare the residual risk it finds
with the residual risk the policy planned. All of the schema changes are additive.

## Motivation

Gemara's model describes risk assessment at every layer. Layer 3 weighs the
likelihood of a threat against its impact on something of value and records the
result in a `Policy`. Layer 5 evaluation is an after-the-fact risk assessment whose
results are opinions. Layer 6 enforcement continues that assessment. Layer 7 audit
judges how good those earlier assessments were and what residual risk remains. The
schemas don't carry that story yet.

A risk is a threat that reaches something of value, the way a threat is a vector
that reaches a capability. Without the thing of value there is no risk, and impact
is what happens when the threat gets there. Today's schemas break that chain in
several places (the discussion in gemaraproj/gemara#636 goes through them):

- Nothing records what is at risk. A `#Risk` has a free-text `impact` and no link
  to the assets it affects.
- A `#Risk` has one `severity`, which describes consequence only. Likelihood and
  detectability aren't recorded, so the severity alone isn't enough to decide
  anything.
- A `Policy` lists risks as mitigated or accepted, but a mitigated risk doesn't say
  which controls treat it, and an accepted risk doesn't say who accepted it or
  within what limits.
- Mitigate and accept are the only treatments. There is no way to record a risk
  that is shared with another party or delegated to one.
- There is no residual risk anywhere: not planned in the `Policy`, and not assessed
  in an audit.

Fixing this isn't as simple as adding fields to the `RiskCatalog`, because a
`RiskCatalog` can be shared. Several policies can reference it, and each picks its
own controls, so one risk can be left with a different residual under each policy.
Impact has the same problem. A `Policy` that selects controls by data classification
is already judging impact, but impact lives in the catalog, so that judgment goes
unrecorded and the two artifacts depend on each other. How much the catalog should
hold also depends on whether it covers a whole organization or a single system, and
there's no good answer to that yet.

Then there's the question of what is shared. Threats clearly can be. Whether risks
can be is less obvious, because a risk depends on what it reaches. An object storage
bucket shows both sides. The threat of unauthorized reads is the same for every
bucket, and blocking public access is the usual best practice. The impact depends on
what is inside. A bucket of files meant for public download is supposed to be
public. A bucket of customer personal data is a serious problem, and GDPR has
something to say about it. Yet "personal data exposed from object storage" is the
same scenario in every project that keeps personal data in buckets. So the scenario can be shared by the kind of asset it
affects. What can't be shared is the rating: ten customer records and ten million
are both personal data, but they are not the same impact.

Impact also turns on who the harm reaches and whether it can be undone. An email
with personal data sent to the wrong colleague can be recalled and deleted, and may
not need to be reported. The same data left in a public bucket can't be recalled at
all. Containment isn't the same as detectability. You can detect a leak right away
and still have no way to contain it.

Two related gaps sit downstream. First, people can't look at every failure or
"needs review" result. They need help seeing which findings matter, and the
evaluation results alone don't say. A failed public-access check on a bucket of
product images and the same failed check on a bucket of customer records look
identical in an `EvaluationLog`. The difference is in the asset, and only the risk
model can bring that in. Second, evaluation logs shouldn't be taken at face value.
A configuration scan can report that the VPN requires MFA while a sample of real
logins shows some accounts getting in without it. Both logs are honest opinions
about the same requirement. Before enforcement or audit acts on them, they need to
be settled into one validated finding, and the finding should still show the log
that lost.

The proposal also has to work for open source use cases where a `Policy` measures
best practices and has no `RiskCatalog` at all. Everything here is optional.

### Goals

- Let a `RiskCatalog` define a data classification scheme, with a baseline impact
  per kind of harm for each level.
- Let a `RiskCatalog` define kinds of asset (the shape many resources share, not an
  inventory of the resources themselves), and let a risk scenario name the kinds of
  asset it harms and the kind of harm it does.
- Let a `Policy` rate each risk for the assets in its scope: impact, likelihood,
  detectability, exposure and scale, with the inherent severity that results.
- Let a `Policy` link a treated risk to the controls it relies on, record the
  residual risk it plans to leave, and record risks it shares or delegates.
- Make acceptance auditable: who accepted it, within what limits, and when it is
  reviewed next.
- Let an evaluated resource name the kinds of asset it belongs to, so a finding can
  take its severity from the risks that apply to it.
- Describe how findings are prioritized from that chain, with an override in the
  `Policy` for organizations that weight some requirements by hand.
- Describe how several evaluation logs for one requirement become one validated
  finding that keeps references to all of them.
- Let an audit record the residual risk it assessed and compare it with the plan.
- Keep every schema change additive.

### Non-Goals

- An asset inventory or CMDB. Gemara records kinds of asset. Inventories stay in the
  systems that already hold them.
- A risk formula. Gemara records the ratings, the result and the name of the method
  that combined them. It doesn't define the math.
- Quantitative risk analysis in money, such as FAIR loss exposure.
- New conflict-resolution strategies. Those come from gemaraproj/gemara#482; this
  proposal uses them.
- A model for exceptions. As in gemaraproj/gemara#626, an exception is referenced,
  not modeled.
- Dashboards, queues or any other user interface for triage.

## Proposal

### The chain

The proposal adds one idea per layer. Read together, they give a single chain from
the thing of value to the residual risk an auditor signs off on.

| Layer | Artifact | What it adds |
|---|---|---|
| 1 | `GuidanceCatalog`, `VectorCatalog` | Nothing new. Legal obligations such as GDPR and attack vectors such as credential theft already live here. |
| 2 | `CapabilityCatalog`, `ThreatCatalog`, `ControlCatalog` | Nothing new. A threat is a vector that reaches a capability. |
| 3 | `RiskCatalog` | Classification levels with baseline impact. Kinds of asset. Each risk names the kinds of asset it harms and the kind of harm. |
| 3 | `Policy` | Assets in scope. A contextual assessment of each risk. Controls on each treatment. Planned residual risk. Acceptance authority, criteria and review. Shared and delegated risk. |
| 4 | Sensitive activities | Nothing new. The activities are where the planned treatment takes effect. |
| 5 | `EvaluationLog` | The evaluated resource names the kinds of asset it belongs to. |
| 5 to 6 | Validated findings | Logs for one requirement are settled into one finding by the plan's conflict-resolution rule. The finding keeps its sources and takes its severity from the chain. |
| 6 | `EnforcementLog` | A finding inside an acceptance stays open and cites the acceptance. |
| 7 | `AuditLog` | The residual risk the auditor assessed, next to the residual the policy planned. |

### Threats are shared, and so are scenarios

A threat stays what it is today: a vector reaching a capability, with optional
actors to describe who has the interest and the means. A risk scenario adds the
asset: this threat, reaching this kind of asset, doing this kind of harm. The harm
is one of confidentiality, integrity or availability. Fraud is a loss of integrity:
a false invoice is a record that says the wrong thing.

Because the scenario names a kind of asset and not a particular bucket, it can be
shared across projects and policies. "Customer personal data extracted" means the
same thing wherever customer personal data is kept. This is how the proposal
answers the question in gemaraproj/gemara#636 about whether risks are shared: the
scenario is shared, and its rating is not.

### Kinds of asset, not inventory

At Layer 3 we know the shape of what we are protecting before we know the
particular instances. We know there will be buckets holding customer records long
before anyone creates `bucket-prod-customers`. OSCAL makes the same split between
component definitions, which describe reusable shapes, and inventory items, which
are the instances listed in a system security plan. A kind of asset works more like
a label than an inventory entry.

So a `RiskCatalog` defines kinds of asset. Each has a classification and can name
the Layer 2 capabilities it is reached through, such as object storage. The
instances show up later, at Layers 4 and 5, as the resources that evaluations
target. A resource names the kinds it belongs to, the way a label would. That one
link is enough for a finding on the resource to find its way back to the risk.

### Three parts of impact

Impact has three parts in this proposal.

1. **Kind of harm and baseline.** Confidentiality impact usually comes from data
   classification: personal data is worse to lose than product images. Integrity
   and availability impact usually comes from the business function instead: an
   invoice record isn't very secret, but a changed bank account on it can cost a lot
   of money. A classification level carries a baseline for each kind of harm, and a
   kind of asset can replace that baseline when its business function says so. The
   levels are defined by the organization, so a scheme can follow FINOS Common Cloud
   Controls, TLP or an internal standard. They are defined values, not free strings,
   because a free string carries no baseline.
2. **Scale.** How much is at stake: ten records or ten million.
3. **Exposure.** Who the harm reaches (an internal colleague, a known recipient, or
   the public) and whether it can be contained or undone.

The baseline belongs to the shared catalog. Scale and exposure depend on the setting
and belong to the policy that knows the setting.

### Likelihood

Likelihood depends on how exposed the capability is, how common the vector is, how
interested and able an attacker is, and which controls are already in place. That
last part is what separates inherent risk from residual risk. A policy rates
likelihood before its own treatment, then rates the residual after it.
Detectability is recorded separately, because detecting a harm early changes how
much of it you suffer.

### Where the assessment lives

The contextual assessment lives in the `Policy`. A `Policy` already knows its scope,
picks the controls, and decides how risks are treated. A `RiskCatalog` can be shared
by many policies, and each may pick different controls for the same risk, so the
same risk can end up with a different residual under each one. That was the
reasoning in gemaraproj/gemara#636 for keeping controls and residual risk in the
`Policy`, and it applies to likelihood and contextual impact too.

The `RiskCatalog` keeps what is true everywhere: the scenario, its kinds of asset,
its kind of harm, and a baseline severity. The `Policy` holds what depends on where
you stand. This also removes the circular dependency raised in
gemaraproj/gemara#636: a `Policy` that picks controls by classification level is no
longer making an undocumented impact judgment, because the classification level
carries its baseline impact in the catalog.

Whether a `RiskCatalog` covers a whole organization or one system is up to the
user. A project catalog can extend an organization-wide one with the existing
`extends` and `imports` fields.

### Three views of residual risk

Residual risk shows up three ways, one per stage of the model.

- **Planned**, at Layer 3. The `Policy` says what it expects to be left after its
  treatment, whether that is within appetite, and who accepted it.
- **Observed**, at Layers 5 and 6. Evaluations and enforcement say whether the
  treatment is actually in place. A failed control means the planned residual
  assumed something that isn't true.
- **Assessed**, at Layer 7. An auditor looks at the plan and what was observed over
  a period, and records the residual that actually remains.

The difference between planned and assessed residual is what an audit reports.
Gemara doesn't compute residual risk from control results. That judgment belongs to
people and to the tools they trust, and the schemas give them a place to record it.

### Treatment and acceptance

A `Policy` already lists mitigated and accepted risks. A mitigated risk gains the
controls it relies on and its planned residual. An accepted risk gains the
authority that accepted it (a stakeholder role, not an inline person), the limits it
holds within, and a review date. A new list records risks that are shared with
another party, such as an insurer, or delegated to one, such as a payment provider.
Avoiding a risk is a scope decision: the activity is left out of scope, and its
rationale belongs with the exclusion (gemaraproj/gemara#641).

Acceptance limits are what make policy-based acceptance work in practice. An
organization might accept vulnerabilities below CVSS 7.0 until the next monthly
release, but not above. The criterion names a parameter of an assessment plan, an
operator and a value. A finding inside those limits stays open and cites the
acceptance. A finding outside them gets no cover from it.

### From opinions to validated findings

An evaluation log is one evaluator's opinion about one target. Several evaluators
can look at the same requirement: a configuration scan reads what the system is set
to do, a sampled review checks what people actually did, and each can be right
about what it saw. When they disagree, someone has to decide which result counts
before a gate blocks a release or an auditor writes a finding.

The rules for that already have a home. gemaraproj/gemara#482 adds a method rank
and a `conflict-resolution` strategy to the assessment plan, so the `Policy` says
in advance whether the highest-ranked method wins, whether required methods must
agree, whether the most recent result wins, or whether a person decides. Missing
evidence resolves to "Needs Review", never to a pass. gemaraproj/gemara#485 asks for
each assessment log to name the method that produced it, which the rank-based
strategies need.

This proposal adds what happens after the rule is applied. The result is one
validated finding per requirement and target. It cites the log that decided it,
lists every log that was considered, including the ones it overruled, and names the
strategy used. Keeping the overruled logs matters: a rule that turns conflicts into
"Needs Review" can hide a separate, real failure, and only the full list lets a
reviewer or auditor see that.

### Prioritizing findings

Once findings are validated, they can be sorted by what they put at risk. For a
finding on a resource, against a control, under a policy:

1. If the assessment plan sets a fixed priority, use it.
2. Find the risks whose mitigation in the policy lists the finding's control.
3. Take the policy's assessments of those risks. If the resource names kinds of
   asset, keep only the assessments that cover one of them. If it names none, keep
   them all.
4. The finding's severity is the highest inherent severity among them. If none
   remain, the finding is unprioritized and shown as such, not guessed at.
5. If an acceptance in the policy covers the finding (it treats one of those risks,
   its scope includes the resource's kind of asset, and its criteria hold), the
   finding stays open, cites the acceptance, and is sorted by the acceptance's
   residual severity instead.

A finding that touches several risks counts once, at its highest severity. "Needs
Review" results aren't findings. Most of them are evidence gaps, such as a missing
permission or a collector that didn't run, and they are better grouped by cause than
counted as failures. Fixing one permission often clears many of them.

This rule gives the answer people would reach by hand. The same failed
public-access check is high severity on a customer bucket and low (and accepted) on
a public files bucket. A partly enforced VPN control is critical because of
everything the VPN reaches.

Weighting by fixed points per control is the common alternative. It works, but the
weights stand in for business exposure without knowing what is exposed. Here the
exposure comes from the asset, and the fixed priority on the plan is there for
organizations that still want to set a weight by hand.

### User stories

- As a risk owner, I define classification levels once and every risk that harms an
  asset at that level starts from the same baseline impact.
- As a platform team, I share the scenario "object storage read by an unauthorized
  party" with every project that uses buckets, and each project rates it for what it
  stores.
- As a policy author, I record that the customer bucket risk is high before
  treatment and low after blocking public access, and that this is within appetite.
- As a policy author, I accept vulnerabilities below CVSS 7.0 until the next
  release, with the privacy owner named as the authority and a monthly review.
- As a finance lead, I record that losses from false invoices above what our
  controls stop are shared with our insurer.
- As an engineer looking at two hundred results, I see the few that put customer
  data at risk first, and the evidence gaps grouped by what would fix them.
- As a security lead, when the config scan and the access review disagree about MFA,
  the access review decides because the plan says so, and the finding still shows
  the scan result.
- As an auditor, I record that the residual risk for customer data extraction is
  higher than planned, and why.

## End-to-end example

This example follows an online store, the one discussed in gemaraproj/gemara#636,
through every layer, with the object storage cases folded in. The store has a
customer website, shipping, invoicing and warehouse management. One threat,
unauthorized access to the production network through VPN with stolen credentials,
leads to several risks: personal data extracted, false invoices sent with a
fraudulent bank account, financial data extracted, and fraudulent orders. Each
applies only to some parts of the business.

The Layer 3 and Layer 5 artifacts below validate against the proposed schema. The
Layer 6 and Layer 7 artifacts use the finding core from gemaraproj/gemara#626 and
the conflict-resolution field from gemaraproj/gemara#482, so they are sketches until
those land.

### Layer 1: guidance and vectors

The store follows GDPR. Article 32 asks for security appropriate to the risk, and
Articles 33 and 34 set out when a personal data breach must be reported to the
authority and to the people affected. Those obligations live in a `GuidanceCatalog`
and are why personal data has a high baseline impact.

A `VectorCatalog` lists the ways in that matter here:

| ID | Vector |
|---|---|
| `VEC-CRED-THEFT` | Credential theft, such as phishing or reuse of leaked passwords |
| `VEC-MISCONFIG` | A setting left open by mistake |
| `VEC-MISDIRECT` | Data sent to the wrong recipient |

### Layer 2: capabilities, threats and controls

| Capability | Description |
|---|---|
| `CAP-VPN` | Remote access to the production network over VPN |
| `CAP-OBJECT-STORAGE` | Object storage buckets with a public endpoint |
| `CAP-EMAIL` | Outbound email |

| Threat | Capability | Vector |
|---|---|---|
| `TH-NETWORK-ACCESS`: unauthorized access to the production network | `CAP-VPN` | `VEC-CRED-THEFT` |
| `TH-BUCKET-EXPOSED`: unauthorized read of a bucket | `CAP-OBJECT-STORAGE` | `VEC-MISCONFIG` |
| `TH-MISDIRECTED`: data emailed to the wrong recipient | `CAP-EMAIL` | `VEC-MISDIRECT` |

| Control | Requirement |
|---|---|
| `CTL-VPN-MFA` | `CTL-VPN-MFA.01`: every VPN login uses MFA |
| `CTL-BLOCK-PUBLIC-BUCKET` | `CTL-BLOCK-PUBLIC-BUCKET.01`: block public access is on |
| `CTL-PATCH` | `CTL-PATCH.01`: known vulnerabilities are patched |
| `CTL-BANK-CHANGE-CALLBACK` | `CTL-BANK-CHANGE-CALLBACK.01`: a bank detail change is confirmed by calling a known number |

None of this is new. The control catalog doesn't know about customer records or
invoices, and it shouldn't.

### Layer 3: the risk catalog

The store keeps one catalog for the whole business. It defines a classification
scheme, four kinds of asset, the four risks above, and the bucket scenario.

```yaml
metadata:
  id: store-risks
  type: RiskCatalog
  gemara-version: "1.1.0"
  version: "1.0.0"
  description: Shared risk scenarios for an online store
  author:
    id: store-security
    name: Store Security Team
    type: Group
  mapping-references:
    - id: store-threats
      title: Store Threat Catalog
      version: "1.0.0"
    - id: store-capabilities
      title: Store Capability Catalog
      version: "1.0.0"

title: Online Store Risk Catalog

classifications:
  - id: public
    title: Public
    description: Meant for anyone to read.
    impact:
      confidentiality: Low
  - id: internal
    title: Internal
    description: For staff. Disclosure is embarrassing but not damaging.
    impact:
      confidentiality: Medium
  - id: restricted
    title: Restricted
    description: Business records such as invoices and bank details.
    impact:
      confidentiality: High
  - id: personal
    title: Personal data
    description: Personal data about customers, covered by GDPR.
    impact:
      confidentiality: High
  - id: sensitive-personal
    title: Sensitive personal data
    description: Special categories of personal data under GDPR Article 9.
    impact:
      confidentiality: Critical

assets:
  - id: customer-records-object-storage
    title: Customer records in object storage
    description: Exports and documents about customers, kept in object storage buckets.
    classification: personal
    capabilities:
      - reference-id: store-capabilities
        entries:
          - reference-id: CAP-OBJECT-STORAGE
  - id: public-files-object-storage
    title: Public files in object storage
    description: Product images and downloads served to anyone.
    classification: public
    capabilities:
      - reference-id: store-capabilities
        entries:
          - reference-id: CAP-OBJECT-STORAGE
  - id: invoice-records
    title: Invoice records
    description: Issued invoices, including the bank details customers pay to.
    classification: restricted
    impact:
      confidentiality: High
      integrity: Critical
  - id: order-records
    title: Order records
    description: Orders that warehouse staff pick and ship.
    classification: internal
    impact:
      confidentiality: Medium
      integrity: High

groups:
  - id: data-protection
    title: Data protection
    description: Disclosure of data the store holds.
    appetite: Minimal
    max-severity: Medium
  - id: fraud
    title: Fraud
    description: Changes to records that move money or goods to the wrong place.
    appetite: Low
    max-severity: Medium

stakeholders:
  parties:
    - id: dpo
      name: Data Protection Officer
      type: Human
    - id: finance
      name: Finance
      type: Group
  roles:
    - id: privacy-owner
      title: Privacy risk owner
    - id: fraud-owner
      title: Fraud risk owner
  assignments:
    - role-id: privacy-owner
      party-ids: [dpo]
    - role-id: fraud-owner
      party-ids: [finance]

risks:
  - id: RSK-PII-EXTRACT
    title: Customer personal data extracted
    description: Someone with unauthorized access copies customer records out of the store's systems.
    group: data-protection
    severity: High
    harm: Confidentiality
    assets: [customer-records-object-storage]
    owner:
      responsible: [privacy-owner]
      accountable: [privacy-owner]
    threats:
      - reference-id: store-threats
        entries:
          - reference-id: TH-NETWORK-ACCESS
  - id: RSK-OBJECT-READ
    title: Object storage read by an unauthorized party
    description: A bucket that allows public reads exposes whatever it holds.
    group: data-protection
    severity: High
    harm: Confidentiality
    assets: [customer-records-object-storage, public-files-object-storage]
    threats:
      - reference-id: store-threats
        entries:
          - reference-id: TH-BUCKET-EXPOSED
  - id: RSK-FALSE-INVOICE
    title: False invoice created
    description: An attacker issues real-looking invoices that send payment to their own bank account.
    group: fraud
    severity: Critical
    harm: Integrity
    assets: [invoice-records]
    owner:
      responsible: [fraud-owner]
      accountable: [fraud-owner]
    threats:
      - reference-id: store-threats
        entries:
          - reference-id: TH-NETWORK-ACCESS
  - id: RSK-FIN-EXTRACT
    title: Financial data extracted
    description: Someone with unauthorized access copies invoices and bank details.
    group: data-protection
    severity: High
    harm: Confidentiality
    assets: [invoice-records]
    threats:
      - reference-id: store-threats
        entries:
          - reference-id: TH-NETWORK-ACCESS
  - id: RSK-FRAUD-ORDER
    title: Fraudulent orders placed
    description: An attacker creates or changes orders so goods ship to them.
    group: fraud
    severity: High
    harm: Integrity
    assets: [order-records]
    threats:
      - reference-id: store-threats
        entries:
          - reference-id: TH-NETWORK-ACCESS
```

A few things to notice. The invoice records are only "restricted" for
confidentiality, but their integrity impact is critical, because a changed bank
account moves money. The kind of asset says so, adding to what the classification
alone would give. `RSK-OBJECT-READ` names both bucket kinds, because the scenario is
the same for both. The difference shows up in the policy's assessment. Every risk's
`severity` is its baseline: the worst case for the kinds of asset it names, before
anyone knows the setting.

Which risks apply to which business units comes through as kinds of asset.
Personal data extraction reaches customer records wherever they are kept. False
invoices and financial data extraction reach invoice records. Fraudulent orders
reach order records. Each unit's policy then scopes itself to the kinds of asset it
handles.

### Layer 3: the website policy

The website team's policy covers the customer buckets, the public files bucket and
the order records. It rates each risk for that setting, links controls, plans the
residual, and accepts two things.

```yaml
metadata:
  id: store-website-policy
  type: Policy
  gemara-version: "1.1.0"
  version: "1.0.0"
  description: Policy for the customer website and its storage
  author:
    id: web-team
    name: Website Team
    type: Group
  mapping-references:
    - id: store-risks
      title: Online Store Risk Catalog
      version: "1.0.0"
    - id: store-controls
      title: Store Control Catalog
      version: "1.0.0"

title: Customer Website Policy

stakeholders:
  parties:
    - id: web-lead
      name: Website Lead
      type: Human
    - id: dpo
      name: Data Protection Officer
      type: Human
  roles:
    - id: system-owner
      title: System owner
    - id: privacy-owner
      title: Privacy risk owner
  assignments:
    - role-id: system-owner
      party-ids: [web-lead]
    - role-id: privacy-owner
      party-ids: [dpo]

contacts:
  responsible: [system-owner]
  accountable: [privacy-owner]

scope:
  in:
    technologies: [Object Storage, VPN]
    sensitivity: [public, personal]
    assets:
      - customer-records-object-storage
      - public-files-object-storage
      - order-records

imports:
  catalogs:
    - reference-id: store-controls

risks:
  assessments:
    - id: RA-PII-WEB
      risk:
        reference-id: store-risks
        entry-id: RSK-PII-EXTRACT
      impact: High
      scale: About 400,000 customer records
      exposure:
        audience: Public
        containment: Uncontained
      likelihood: Likely
      detectability: Unlikely
      severity: Critical
      method: Store 4x4 risk matrix
      rationale: >-
        The production network is reachable over VPN and stolen credentials are
        common. Once copied, the records cannot be recalled, and GDPR Articles 33
        and 34 would require notifying the authority and the customers.
    - id: RA-OBJECT-CUSTOMERS
      risk:
        reference-id: store-risks
        entry-id: RSK-OBJECT-READ
      assets: [customer-records-object-storage]
      impact: High
      exposure:
        audience: Public
        containment: Uncontained
      likelihood: Possible
      severity: High
      rationale: A public customer bucket is found by scanners within hours.
    - id: RA-OBJECT-PUBLIC-FILES
      risk:
        reference-id: store-risks
        entry-id: RSK-OBJECT-READ
      assets: [public-files-object-storage]
      impact: Low
      likelihood: Probable
      severity: Low
      rationale: These files are meant to be public. Reading them does no harm.
    - id: RA-FRAUD-ORDER
      risk:
        reference-id: store-risks
        entry-id: RSK-FRAUD-ORDER
      impact: High
      likelihood: Possible
      detectability: Likely
      severity: High
      rationale: Warehouse staff check unusual orders, so most fraud is caught before shipping.

  mitigated:
    - id: MIT-PII-WEB
      assessment: RA-PII-WEB
      risk:
        reference-id: store-risks
        entry-id: RSK-PII-EXTRACT
      controls:
        - reference-id: store-controls
          entries:
            - reference-id: CTL-VPN-MFA
            - reference-id: CTL-PATCH
      residual:
        severity: Low
        likelihood: Unlikely
        within-appetite: true
        rationale: With MFA on every VPN login, stolen passwords alone no longer open the network.
    - id: MIT-OBJECT-CUSTOMERS
      assessment: RA-OBJECT-CUSTOMERS
      risk:
        reference-id: store-risks
        entry-id: RSK-OBJECT-READ
      controls:
        - reference-id: store-controls
          entries:
            - reference-id: CTL-BLOCK-PUBLIC-BUCKET
      residual:
        severity: Low
        within-appetite: true
        rationale: Public access is blocked at the account level.
    - id: MIT-FRAUD-ORDER
      assessment: RA-FRAUD-ORDER
      risk:
        reference-id: store-risks
        entry-id: RSK-FRAUD-ORDER
      controls:
        - reference-id: store-controls
          entries:
            - reference-id: CTL-VPN-MFA
      residual:
        severity: Low
        within-appetite: true
        rationale: MFA closes the route the scenario depends on.

  accepted:
    - id: ACC-PUBLIC-FILES
      assessment: RA-OBJECT-PUBLIC-FILES
      risk:
        reference-id: store-risks
        entry-id: RSK-OBJECT-READ
      scope:
        in:
          assets: [public-files-object-storage]
      authority: [system-owner]
      justification: Product images are published on purpose.
      residual:
        severity: Low
        within-appetite: true
        rationale: No harm from reading public files.
    - id: ACC-LOW-CVSS
      target-id: MIT-PII-WEB
      assessment: RA-PII-WEB
      risk:
        reference-id: store-risks
        entry-id: RSK-PII-EXTRACT
      authority: [privacy-owner]
      justification: >-
        Vulnerabilities below CVSS 7.0 may ship and be patched in the next
        monthly release, so a release is not held for them.
      criteria:
        - id: below-high
          description: The vulnerability's CVSS base score is below 7.0.
          plan: AP-PATCH
          parameter: cvss-base-score
          operator: lt
          value: "7.0"
      review:
        frequency: monthly
        next-review: "2027-01-05T00:00:00Z"
      residual:
        severity: Medium
        within-appetite: true
        rationale: A month of exposure to a medium vulnerability behind MFA.

adherence:
  evaluation-methods:
    - id: config-scan
      type: Intent
      mode: Automated
      description: Reads the VPN and storage configuration.
    - id: access-review
      type: Behavioral
      mode: Manual
      description: Samples real VPN logins from the last 30 days.
    - id: dependency-scan
      type: Behavioral
      mode: Automated
  assessment-plans:
    - id: AP-VPN-MFA
      requirement-id: CTL-VPN-MFA.01
      frequency: monthly
      # With gemaraproj/gemara#482 this plan also sets conflict-resolution: unanimous
      evaluation-methods:
        - id: config-scan
          type: Intent
          mode: Automated
        - id: access-review
          type: Behavioral
          mode: Manual
          required: true
    - id: AP-BLOCK-PUBLIC
      requirement-id: CTL-BLOCK-PUBLIC-BUCKET.01
      frequency: daily
      evaluation-methods:
        - id: config-scan
          type: Intent
          mode: Automated
    - id: AP-PATCH
      requirement-id: CTL-PATCH.01
      frequency: every release
      evaluation-methods:
        - id: dependency-scan
          type: Behavioral
          mode: Automated
      parameters:
        - id: cvss-base-score
          label: CVSS base score
          description: Highest CVSS v3.1 base score among open vulnerabilities.
  enforcement-methods:
    - id: release-gate
      type: Gate
      mode: Automated
    - id: vpn-login-gate
      type: Gate
      mode: Automated
  non-compliance: Releases with findings outside an accepted risk are held.
```

The same scenario, `RSK-OBJECT-READ`, gets two assessments: high for the customer
bucket and low for public files. The public files are accepted outright, with the
system owner as the authority. Being public is the point. The vulnerability
acceptance is the residual of a mitigation (`target-id: MIT-PII-WEB`) and holds only
below CVSS 7.0.

The VPN plan names two methods. Under gemaraproj/gemara#482's `unanimous` strategy
only required methods decide, so the access review, which looks at what actually
happened, settles the result. The config scan is still recorded.

### Layer 3: the invoicing policy

The invoicing division handles invoice records. Its policy is shorter and shows a
shared risk.

```yaml
metadata:
  id: store-invoicing-policy
  type: Policy
  gemara-version: "1.1.0"
  version: "1.0.0"
  description: Policy for the invoicing division
  author:
    id: finance
    name: Finance
    type: Group
  mapping-references:
    - id: store-risks
      title: Online Store Risk Catalog
      version: "1.0.0"
    - id: store-controls
      title: Store Control Catalog
      version: "1.0.0"
    - id: insurance-policy
      title: Cyber insurance policy
      version: "2026"

title: Invoicing Policy

stakeholders:
  parties:
    - id: finance-lead
      name: Finance Lead
      type: Human
    - id: insurer
      name: Cyber insurer
      type: Group
  roles:
    - id: fraud-owner
      title: Fraud risk owner
  assignments:
    - role-id: fraud-owner
      party-ids: [finance-lead]

contacts:
  responsible: [fraud-owner]
  accountable: [fraud-owner]

scope:
  in:
    technologies: [VPN, Email]
    sensitivity: [restricted]
    assets: [invoice-records]

imports:
  catalogs:
    - reference-id: store-controls

risks:
  assessments:
    - id: RA-FALSE-INVOICE
      risk:
        reference-id: store-risks
        entry-id: RSK-FALSE-INVOICE
      impact: Critical
      likelihood: Possible
      detectability: Unlikely
      exposure:
        audience: Public
        containment: Recoverable
      severity: Critical
      rationale: >-
        Customers pay a false invoice before anyone notices. Some money can be
        recovered through the bank, most cannot.
    - id: RA-FIN-EXTRACT
      risk:
        reference-id: store-risks
        entry-id: RSK-FIN-EXTRACT
      impact: High
      likelihood: Possible
      severity: High
      rationale: The same VPN route reaches the invoicing file share.
  mitigated:
    - id: MIT-FALSE-INVOICE
      assessment: RA-FALSE-INVOICE
      risk:
        reference-id: store-risks
        entry-id: RSK-FALSE-INVOICE
      controls:
        - reference-id: store-controls
          entries:
            - reference-id: CTL-VPN-MFA
            - reference-id: CTL-BANK-CHANGE-CALLBACK
      residual:
        severity: Medium
        within-appetite: true
        rationale: Bank detail changes need a call back to a known number.
    - id: MIT-FIN-EXTRACT
      assessment: RA-FIN-EXTRACT
      risk:
        reference-id: store-risks
        entry-id: RSK-FIN-EXTRACT
      controls:
        - reference-id: store-controls
          entries:
            - reference-id: CTL-VPN-MFA
      residual:
        severity: Low
        within-appetite: true
        rationale: MFA closes the route.
  transferred:
    - id: SHR-FALSE-INVOICE
      type: Shared
      assessment: RA-FALSE-INVOICE
      risk:
        reference-id: store-risks
        entry-id: RSK-FALSE-INVOICE
      party: insurer
      agreement:
        reference-id: insurance-policy
        remarks: Social engineering fraud cover up to EUR 250,000.
      justification: Losses above what the callback stops are insured.

adherence:
  assessment-plans:
    - id: AP-VPN-MFA
      requirement-id: CTL-VPN-MFA.01
      frequency: monthly
      evaluation-methods:
        - id: access-review
          type: Behavioral
          mode: Manual
          required: true
  non-compliance: Invoicing access is suspended for accounts without MFA.
```

Warehouse management has no personal data and no invoices, so neither policy's
personal data or invoice risks apply to it. Its own policy would scope itself to
order records and pick up `RSK-FRAUD-ORDER`.

### Layer 4: sensitive activities

Three activities matter here: releasing the website, logging in to the production
VPN, and issuing invoices. Each is where a planned treatment takes effect. The
release gate checks findings before a release. The VPN gateway asks for MFA at
login. The invoicing system asks for a callback before a bank detail changes.
Nothing in this proposal changes Layer 4.

The resources involved are now concrete: `bucket-prod-customers` and
`bucket-cdn-images`, the `vpn-gateway-prod` gateway, and the `storefront` web
application. These are inventory items. They didn't exist when the risk catalog was
written, and the catalog doesn't need to know about them.

### Layer 5: evaluation

The storage scan runs every day. Here is its log for the images bucket. The target
names its kind of asset, which is the one link this layer adds.

```yaml
metadata:
  id: eval-bucket-cdn-images-2026-12-05
  type: EvaluationLog
  gemara-version: "1.1.0"
  date: "2026-12-05T06:00:00Z"
  description: Daily storage configuration scan
  author:
    id: config-scanner
    name: Storage config scanner
    type: Software
  mapping-references:
    - id: store-controls
      title: Store Control Catalog
      version: "1.0.0"
    - id: store-risks
      title: Online Store Risk Catalog
      version: "1.0.0"
    - id: store-website-policy
      title: Customer Website Policy
      version: "1.0.0"

target:
  id: bucket-cdn-images
  name: bucket-cdn-images
  type: Software
  environment: production
  assets:
    - reference-id: store-risks
      entry-id: public-files-object-storage

result: Failed
evaluations:
  - name: Block public bucket access
    result: Failed
    message: The bucket allows public reads.
    control:
      reference-id: store-controls
      entry-id: CTL-BLOCK-PUBLIC-BUCKET
    assessment-logs:
      - requirement:
          reference-id: store-controls
          entry-id: CTL-BLOCK-PUBLIC-BUCKET.01
        plan:
          reference-id: store-website-policy
          entry-id: AP-BLOCK-PUBLIC
        description: Read the bucket's public access settings.
        result: Failed
        message: Block public access is off.
        applicability: [production]
        steps: [read-public-access-block]
        start: "2026-12-05T06:00:00Z"
```

The VPN gets two logs for the same requirement. The config scan reads the gateway
profile, sees that MFA is required, and reports `Passed`. The monthly access review
samples real logins and finds otherwise:

```yaml
metadata:
  id: eval-vpn-access-review-2026-12
  type: EvaluationLog
  gemara-version: "1.1.0"
  date: "2026-12-04T15:00:00Z"
  description: Monthly sample of VPN logins
  author:
    id: secops
    name: Security Operations
    type: Group
  mapping-references:
    - id: store-controls
      title: Store Control Catalog
      version: "1.0.0"
    - id: store-website-policy
      title: Customer Website Policy
      version: "1.0.0"
    - id: vpn-logs
      title: VPN gateway login records
      version: "2026-11"

target:
  id: vpn-gateway-prod
  name: Production VPN gateway
  type: Software
  environment: production

result: Failed
evaluations:
  - name: MFA on VPN access
    result: Failed
    message: Three of 200 sampled logins used a password only.
    control:
      reference-id: store-controls
      entry-id: CTL-VPN-MFA
    assessment-logs:
      - requirement:
          reference-id: store-controls
          entry-id: CTL-VPN-MFA.01
        plan:
          reference-id: store-website-policy
          entry-id: AP-VPN-MFA
        description: Sample 200 logins from the last 30 days and check each for an MFA event.
        result: Failed
        message: Two legacy service accounts log in without MFA through an old gateway profile.
        applicability: [production]
        steps: [draw-sample, match-mfa-events]
        start: "2026-12-04T13:00:00Z"
        confidence-level: High
        evidence:
          - id: login-sample
            type: Login sample
            collected-at: "2026-12-04T13:05:00Z"
            source:
              reference-id: vpn-logs
              coordinate: sample-2026-12.csv
```

The gateway names no kind of asset. It holds no data of its own; it is the route to
everything else. That is fine, and the prioritization rule handles it.

The rest of the day's results, in brief:

| Log | Target (kind of asset) | Requirement | Result |
|---|---|---|---|
| Storage scan | `bucket-prod-customers` (customer records) | `CTL-BLOCK-PUBLIC-BUCKET.01` | Passed |
| Storage scan | `bucket-cdn-images` (public files) | `CTL-BLOCK-PUBLIC-BUCKET.01` | Failed |
| VPN config scan | `vpn-gateway-prod` | `CTL-VPN-MFA.01` | Passed |
| VPN access review | `vpn-gateway-prod` | `CTL-VPN-MFA.01` | Failed |
| Dependency scan | `storefront` | `CTL-PATCH.01` | Failed: one vulnerability, CVSS 6.5 |
| Invoicing access review | `vpn-gateway-prod`, invoicing profile | `CTL-VPN-MFA.01` | Needs Review: no read access to the invoicing login records |

### Between Layers 5 and 6: validated findings

First the logs are settled. For `CTL-VPN-MFA.01` under the website policy, the plan
names two methods and, with gemaraproj/gemara#482, the `unanimous` strategy. Only
the access review is required, so its `Failed` decides. The result is one finding
that cites the access review as its deciding log and lists the config scan as
considered and overruled. The disagreement is useful in itself: the gateway is
configured to require MFA, yet some accounts skip it, which points straight at the
old profile.

Then the findings are sorted with the rule from the proposal:

1. **MFA partly enforced on `vpn-gateway-prod`: Critical.** The website policy
   links `CTL-VPN-MFA` to `RSK-PII-EXTRACT` and `RSK-FRAUD-ORDER`. The gateway names
   no kind of asset, so both assessments count, and the highest is `RA-PII-WEB` at
   Critical.
2. **Vulnerability on `storefront`: accepted, Medium.** `CTL-PATCH` links to
   `RSK-PII-EXTRACT` (Critical). `ACC-LOW-CVSS` accepts the residual of that
   mitigation, and the finding's CVSS of 6.5 is below 7.0, so the finding stays
   open, cites the acceptance, and sorts at the acceptance's residual: Medium.
3. **Public access on `bucket-cdn-images`: accepted, Low.** `CTL-BLOCK-PUBLIC-BUCKET`
   links to `RSK-OBJECT-READ`. The bucket names `public-files-object-storage`, so
   only `RA-OBJECT-PUBLIC-FILES` (Low) applies. `ACC-PUBLIC-FILES` covers it.

Had `bucket-prod-customers` failed the same check, its kind of asset would have
selected `RA-OBJECT-CUSTOMERS`, and the finding would have been High with no
acceptance to cover it. Same control, same result, different severity, because of
what the bucket holds.

The invoicing review isn't a finding. It's an evidence gap with a clear cause (a
missing permission) and a clear fix. Grouped with other gaps by cause, it goes to
whoever can grant the access.

### Layer 6: enforcement

The website release gate and the VPN login gate act on the validated findings. This
sketch uses the `EnforcementLog` shape from gemaraproj/gemara#626 plus the finding
fields this proposal adds:

```yaml
actions:
  - id: ACT-RELEASE-2026-12-05
    effect: None
    method:
      reference-id: store-website-policy
      entry-id: release-gate
    start: "2026-12-05T09:00:00Z"
    steps: [check-findings, allow-release]
    justification:
      findings:
        - id: FIND-STOREFRONT-CVE
          description: One open vulnerability with CVSS 6.5 in a storefront dependency.
          severity: Medium
          disposition: Open
          control:
            reference-id: store-controls
            entry-id: CTL-PATCH
          log:
            reference-id: eval-storefront-deps
          risk:
            reference-id: store-website-policy
            entry-id: RA-PII-WEB
          acceptance:
            reference-id: store-website-policy
            entry-id: ACC-LOW-CVSS
          parameters:
            cvss-base-score: "6.5"
  - id: ACT-VPN-MFA-2026-12-05
    effect: Blocked
    method:
      reference-id: store-website-policy
      entry-id: vpn-login-gate
    start: "2026-12-05T10:00:00Z"
    steps: [disable-legacy-profile]
    justification:
      findings:
        - id: FIND-VPN-MFA
          description: Two legacy service accounts log in without MFA.
          severity: Critical
          disposition: Open
          control:
            reference-id: store-controls
            entry-id: CTL-VPN-MFA
          log:
            reference-id: eval-vpn-access-review-2026-12
          sources:
            - reference-id: eval-vpn-access-review-2026-12
            - reference-id: eval-vpn-config-scan-2026-12
          resolution: unanimous
          risk:
            reference-id: store-website-policy
            entry-id: RA-PII-WEB
```

The release goes ahead, and the vulnerability finding stays `Open`. It isn't
`Waived`, because an acceptance isn't an exception: the policy planned for it. The
old gateway profile is disabled, which blocks the password-only logins. That finding
stays open too, until the service accounts move to MFA. A block prevents harm
without fixing anything, as gemaraproj/gemara#626 describes.

### Layer 7: audit

At the end of the quarter an auditor looks at each plan against what was observed.
This sketch adds a residual block to the `AuditResult` from gemaraproj/gemara#626:

```yaml
results:
  - id: AUD-PII-RESIDUAL
    title: Residual risk of customer data extraction is above plan
    type: Finding
    description: >-
      The policy planned a Low residual on the basis that every VPN login uses
      MFA. For at least 30 days two service accounts could log in with a password
      alone, and both can reach the customer buckets.
    criteria-reference:
      reference-id: store-website-policy
      entries:
        - reference-id: MIT-PII-WEB
    residual:
      treatment:
        reference-id: store-website-policy
        entry-id: MIT-PII-WEB
      planned: Low
      assessed: High
      within-appetite: false
      rationale: >-
        Possible likelihood with High impact for the period. Above the data
        protection category's maximum of Medium.
    recommendations:
      - text: Move the service accounts to workload identity and remove the old profile.
        required: true
  - id: AUD-FRAUD-RESIDUAL
    title: Residual risk of fraudulent orders is above plan but within tolerance
    type: Observation
    description: The same gap reaches order records. Warehouse checks caught nothing unusual.
    criteria-reference:
      reference-id: store-website-policy
      entries:
        - reference-id: MIT-FRAUD-ORDER
    residual:
      treatment:
        reference-id: store-website-policy
        entry-id: MIT-FRAUD-ORDER
      planned: Low
      assessed: Medium
      within-appetite: true
      rationale: Detection by warehouse staff keeps this at the category's maximum.
  - id: AUD-INVOICING-MFA
    title: MFA on invoicing access could not be assessed
    type: Gap
    description: No access review ran for the invoicing profile this quarter.
    criteria-reference:
      reference-id: store-invoicing-policy
      entries:
        - reference-id: MIT-FALSE-INVOICE
```

The public files acceptance and the CVSS acceptance held as planned, and the
vulnerability was patched in the next release before the review date. Those would be
recorded as observations. The audit gives a residual risk evaluation for each risk,
next to the treatment that was supposed to produce it.

### Two more bucket cases

The same structure handles the other cases from the motivation.

A bucket of photos of someone's cat is a kind of asset classified `public` or
`internal`. Its exposure finding sorts low without anyone writing a special rule.

An email of customer data sent to the wrong colleague and a public bucket of the same
data share a classification and a baseline. They differ in exposure. The email has a
known internal recipient and can be contained, so a policy rates that scenario with
`audience: Internal` and `containment: Contained`, at a lower severity. Whether it
needs to be reported to the authority turns on exactly those facts. The bucket has a
public audience and can't be contained.

## Design Details

All changes are optional fields on existing definitions, plus new definitions they
use. `riskcatalog.cue`, `policy.cue`, `enforcementlog.cue` and `auditlog.cue` are
experimental. `entities.cue` is stable, and the change there is one optional field.

The Layer 3 and Layer 5 snippets below were checked by adding them to a copy of
gemara `main` (69e5ebc): the existing test suite still passes, and the example
artifacts above validate.

### Classification levels and kinds of asset (`riskcatalog.cue`)

```cue
#RiskCatalog: {
	// ...existing fields...

	// classifications is the organization's data classification scheme
	classifications?: [#Classification, ...#Classification] @go(Classifications)

	// assets lists kinds of asset, not inventory items
	assets?: [#Asset, ...#Asset] @go(Assets)

	if classifications != _|_ {
		_uniqueClassificationIds: {for i, c in classifications {(c.id): i}}
	}

	if assets != _|_ {
		_uniqueAssetIds: {for i, a in assets {(a.id): i}}
		let _validClassificationIds = [if classifications != _|_ for c in classifications {c.id}]
		for i, a in assets if a.classification != _|_ {
			_assetClassificationValidation: "\(i)": _validClassificationIds & list.Contains(a.classification)
		}
	}

	if risks != _|_ {
		// ...existing rules...
		let _validAssetIds = [if assets != _|_ for a in assets {a.id}]
		for i, r in risks if r.assets != _|_ {
			for j, assetId in r.assets {
				_riskAssetValidation: "\(i)_\(j)": _validAssetIds & list.Contains(assetId)
			}
		}
	}
}

// Classification is one level of a data classification scheme, with the
// baseline impact of harm to anything classified at that level.
#Classification: {
	id:          string
	title:       string
	description: string
	impact:      #BaselineImpact
}

// BaselineImpact rates the impact of each kind of harm before any context is known.
#BaselineImpact: {
	confidentiality?: #Severity
	integrity?:       #Severity
	availability?:    #Severity
}

// Harm is the kind of harm a risk scenario does to an asset.
#Harm: "Confidentiality" | "Integrity" | "Availability" @go(-)

// Asset is a kind of asset: a shape that many instances share. Instances appear
// later as evaluated resources that name the kind they belong to.
#Asset: {
	id:          string
	title:       string
	description: string

	// classification is the id of a classification level in this catalog
	classification?: string

	// impact replaces the classification's baseline for this kind, per kind of harm
	impact?: #BaselineImpact

	// capabilities are the Layer 2 capabilities through which this kind of asset is reached
	capabilities?: [#MultiEntryMapping, ...#MultiEntryMapping]
}

#Risk: {
	// ...existing fields...

	// assets are the ids of the kinds of asset this scenario harms
	assets?: [string, ...string]

	// harm is the kind of harm this scenario does to those assets
	harm?: #Harm
}
```

The existing `severity` on `#Risk` stays required and becomes, by documentation, the
baseline severity of the scenario: the worst case for the kinds of asset it names,
before context. Its comment changes to say so. Where `assets` and `harm` are both
set, the baseline should be at least the highest baseline impact of those kinds for
that harm. That is a documented rule, not an enforced one, because a catalog may
have good reason to differ and should explain it in `impact`.

Classification levels are kept in the catalog that uses them. A kind of asset can
only name a level in the same catalog, so the check is local. A project catalog that
`extends` an organization catalog gets its levels through the existing extension
mechanism.

### Assets in policy scope (`policy.cue`)

```cue
#Dimensions: {
	// ...existing fields...

	// assets are ids of kinds of asset, from an imported RiskCatalog
	assets?: [string, ...string]
}
```

`sensitivity` already holds "data classification levels" as free strings. Its
comment changes to say that when a `RiskCatalog` is in play, the values should be
classification ids from it. Because `#Dimensions` also scopes accepted risks, an
acceptance can be limited to particular kinds of asset, as `ACC-PUBLIC-FILES` is.

### Contextual assessment (`policy.cue`)

```cue
#Risks: {
	// ...existing fields...

	// assessments rate each risk for the assets in this policy's scope
	assessments?: [#RiskAssessment, ...#RiskAssessment]

	// transferred lists risks shared with, or delegated to, another party
	transferred?: [#TransferredRisk, ...#TransferredRisk]

	let _validAssessmentIds = [if assessments != _|_ for a in assessments {a.id}]
	if assessments != _|_ {
		_uniqueAssessmentIds: {for i, a in assessments {(a.id): i}}
	}
	if mitigated != _|_ {
		for i, m in mitigated if m.assessment != _|_ {
			_mitigatedAssessmentValidation: "\(i)": _validAssessmentIds & list.Contains(m.assessment)
		}
	}
	if accepted != _|_ {
		for i, a in accepted if a.assessment != _|_ {
			_acceptedAssessmentValidation: "\(i)": _validAssessmentIds & list.Contains(a.assessment)
		}
	}
	if transferred != _|_ {
		_uniqueTransferredRiskIds: {for i, t in transferred {(t.id): i}}
		for i, t in transferred if t.assessment != _|_ {
			_transferredAssessmentValidation: "\(i)": _validAssessmentIds & list.Contains(t.assessment)
		}
	}
}

// RiskAssessment rates one risk for the assets this policy covers.
#RiskAssessment: {
	id:   string
	risk: #EntryMapping

	// assets narrows the assessment to some of the scenario's kinds of asset
	assets?: [string, ...string]

	impact:         #Severity
	likelihood:     #Likelihood
	detectability?: #Detectability
	exposure?:      #Exposure

	// scale says how much is at stake, such as a record count
	scale?: string

	// severity is the inherent severity, before this policy's treatment
	severity: #Severity

	// method names how the ratings were combined
	method?: string

	rationale: string
}

#Likelihood: "Unlikely" | "Possible" | "Likely" | "Probable" @go(-)

#Detectability: "Early" | "Likely" | "Unlikely" | "Undetectable" @go(-)

// Exposure describes who a harm reaches and whether it can be undone.
#Exposure: {
	audience?:    "Internal" | "Known Recipient" | "Public"
	containment?: "Contained" | "Recoverable" | "Uncontained"
}
```

`impact` reuses `#Severity` so that impact, inherent severity and residual severity
are on one scale and can be compared. Likelihood and detectability use four levels,
like the common one-to-four scales. Gemara doesn't say how the ratings combine
into `severity`; `method` names the matrix or model that did. Where `impact` is
lower than the baseline from the catalog, `rationale` should say why. That is how a
policy records that it holds ten records, not ten million.

An assessment can be listed without a treatment, for a risk the policy has rated but
not yet decided on. A treatment can be listed without an assessment, which is how
every `Policy` works today.

### Treatment, residual and acceptance (`policy.cue`)

```cue
#MitigatedRisk: {
	// ...existing fields...

	// assessment is the id of the assessment this treatment answers
	assessment?: string

	// controls are the controls this policy relies on to treat the risk
	controls?: [#MultiEntryMapping, ...#MultiEntryMapping]

	// residual is the risk this policy plans to leave after treatment
	residual?: #ResidualRisk
}

#AcceptedRisk: {
	// ...existing fields...

	assessment?: string

	// authority lists the stakeholder role ids that accepted the risk
	authority?: [string, ...string]

	// criteria bound what is accepted; outside them the acceptance does not apply
	criteria?: [#AcceptanceCriterion, ...#AcceptanceCriterion]

	review?:   #RiskReview
	residual?: #ResidualRisk
}

// TransferredRisk records a risk shared with or delegated to another party.
#TransferredRisk: {
	id:          string
	type:        "Shared" | "Delegated"
	risk:        #EntryMapping
	assessment?: string

	// party is a stakeholder party id
	party:         string
	agreement?:    #ArtifactMapping
	justification: string
	residual?:     #ResidualRisk
}

// ResidualRisk is the risk a policy plans to leave after treatment.
#ResidualRisk: {
	severity:          #Severity
	likelihood?:       #Likelihood
	"within-appetite": bool @go(WithinAppetite)
	rationale:         string
}

// AcceptanceCriterion bounds an acceptance by a parameter of an assessment plan.
#AcceptanceCriterion: {
	id:          string
	description: string
	plan?:       string
	parameter?:  string
	operator?:   #ComparisonOperator
	value?:      string
	if operator != _|_ {
		plan:      string
		parameter: string
		value:     string
	}
}

#ComparisonOperator: "lt" | "le" | "eq" | "ne" | "ge" | "gt" @go(-)

#RiskReview: {
	frequency?:     string
	"next-review"?: #Datetime @go(NextReview)
}

#Policy: {
	// ...existing fields and rules...

	// acceptance authority names declared roles, a criterion names a declared plan,
	// and a transfer names a declared party
	if risks != _|_ {
		let _roleIds = [for r in stakeholders.roles {r.id}]
		let _partyIds = [for p in stakeholders.parties {p.id}]
		let _planIds = [if adherence."assessment-plans" != _|_ for p in adherence."assessment-plans" {p.id}]
		if risks.accepted != _|_ {
			for i, a in risks.accepted {
				if a.authority != _|_ {
					for j, roleId in a.authority {
						_acceptanceAuthorityValidation: "\(i)_\(j)": _roleIds & list.Contains(roleId)
					}
				}
				if a.criteria != _|_ {
					for j, c in a.criteria if c.plan != _|_ {
						_acceptanceCriterionPlanValidation: "\(i)_\(j)": _planIds & list.Contains(c.plan)
					}
				}
			}
		}
		if risks.transferred != _|_ {
			for i, t in risks.transferred {
				_transferredPartyValidation: "\(i)": _partyIds & list.Contains(t.party)
			}
		}
	}
}
```

`within-appetite` is a judgment the policy author records, not something computed.
The appetite and the maximum severity are on the risk's category in the catalog,
which the policy may not be able to see at validation time.

Acceptance authority is a list of role ids, the same way `contacts` and risk owners
have worked since gemaraproj/gemara#539. An earlier draft of this proposal used an
inline `#Actor`. A role keeps the decision tied to a position that outlives the
person in it, and the people are listed once in `stakeholders`.

Criteria compare strings because `#Parameter` has no type today. A tool compares
them according to the parameter's meaning. Typed parameters would be a separate
change.

### Fixed priority on a plan (`policy.cue`)

```cue
#AssessmentPlan: {
	// ...existing fields...

	// priority fixes the priority of findings against this plan, in place of the
	// severity that would come from the risks it treats
	priority?: #Severity
}
```

This is the hand-set weight. It's optional, and a `Policy` with no `RiskCatalog` can
use it on its own to say which requirements matter most.

### Resources name their kind (`entities.cue`)

```cue
#Resource: {
	// ...existing fields...

	// assets names the kinds of asset this resource is an instance of
	assets?: [#EntryMapping, ...#EntryMapping]
}
```

`reference-id` names the `RiskCatalog` among the log's mapping references and
`entry-id` names the kind. A log that cites a kind should declare the catalog in its
`metadata.mapping-references`. Whether to enforce that on `#Log` is left to the
implementation, because the same rule for other references is being settled in
gemaraproj/gemara#626.

### Validated findings (`enforcementlog.cue`, after gemaraproj/gemara#626)

These additions sit on the `#AssessmentFinding` that gemaraproj/gemara#626 gives the
`EnforcementLog`, and use `#ConflictResolution` from gemaraproj/gemara#482.

```cue
#AssessmentFinding: {
	// ...fields from #626: #Finding, id, control, severity, log...

	// sources lists every log considered for this finding, including logs whose
	// results were overruled; log names the one that decided it
	sources?: [#ArtifactMapping, ...#ArtifactMapping]

	// resolution names the plan's strategy that settled disagreeing logs
	resolution?: #ConflictResolution

	// risk names the policy's risk assessment that set this finding's severity
	risk?: #EntryMapping

	// acceptance names the policy's accepted risk that covers this finding
	acceptance?: #EntryMapping

	// parameters records values the acceptance criteria were checked against
	parameters?: {[string]: string}

	if acceptance != _|_ {
		risk:         #EntryMapping
		disposition?: "Open"
	}
}
```

A finding covered by an acceptance stays `Open`, so an acceptance can't be confused
with a waiver. `Waived` stays the exception case from gemaraproj/gemara#626.

Where deconfliction happens is still open (see below). Recording it on the finding
means whichever layer does it leaves the same trail.

### Assessed residual (`auditlog.cue`, after gemaraproj/gemara#626)

```cue
#AuditResult: {
	// ...existing fields...

	// residual records the residual risk the auditor assessed for one treatment
	residual?: #AssessedResidual
}

#AssessedResidual: {
	// treatment names the policy's mitigated, accepted or transferred entry
	treatment:         #EntryMapping
	planned?:          #Severity
	assessed:          #Severity
	"within-appetite": bool @go(WithinAppetite)
	rationale:         string
}
```

### Prioritization and deconfliction rules

The prioritization rule in the Proposal section and the use of `conflict-resolution`
are documented behavior for tools, not CUE constraints. They go on the website next
to the layer descriptions, so that two tools reading the same artifacts sort the
same findings the same way. The SDKs can offer a reference implementation.

### SDKs and documentation

go-gemara and gemara-python regenerate their types from the schema. Neither needs
new behavior to read the new fields. A helper that applies the prioritization rule
to a set of findings is a natural follow-up for go-gemara.

The website's Layer 3 page gains a section on kinds of asset and contextual
assessment. The Layer 7 page gains the planned-versus-assessed comparison. The
example in this proposal becomes a tutorial.

### Open questions

1. **Where classification schemes live.** This proposal puts them in the
   `RiskCatalog`. An organization may want one scheme used by catalogs that don't
   share anything else, which would argue for its own artifact or the `Lexicon`.
2. **Who names a resource's kind.** This proposal has the resource name it, like a
   label. The alternative is a mapping in the `Policy` from resources to kinds, which
   keeps evaluators from needing to know about the risk catalog. Evaluators that
   already read labels from the platform make the first option cheap, but not every
   evaluator does.
3. **Where validated findings live.** They could be the findings in the
   `EnforcementLog`, as sketched here, or a separate artifact that both enforcement
   and audit read. gemaraproj/gemara#170 described aggregation as its own step.
4. **Whether priority is stored.** `#Finding.severity` holds the result of the rule.
   A separate `priority` field would let a fixed plan priority differ from severity,
   at the cost of two values people have to tell apart.
5. **Fixed scales.** `#Likelihood` and `#Detectability` are fixed enums here, while
   classification levels are defined by the organization. Should likelihood scales
   be defined by the organization too?
6. **Evidence gap causes.** Grouping "Needs Review" results by cause needs a cause.
   Today it's only in the free-text message. A short list of reason codes on
   `#AssessmentLog` would make grouping reliable.
7. **Baseline checks.** Should validation warn when a risk's baseline is lower than
   its kinds of asset imply, or when an assessment's impact is lower than the
   baseline without a rationale?

## Schema Compatibility

Every change is a new optional field or a new definition used only by one. No
existing field changes type, no enum loses a value, and no field becomes required.
The new validation rules only look at the new fields, so every artifact that is
valid today stays valid. The existing gemara tests pass with the Layer 3 and Layer 5
changes applied.

Under the compatibility policy agreed in December 2026, this is a minor release, and
no `.oasdiff-allow` entry is needed. The one change to a stable schema,
`#Resource.assets`, is an optional field, which the policy allows in a minor
release.

The changes that depend on gemaraproj/gemara#626 and gemaraproj/gemara#482 add
optional fields to definitions those PRs introduce, so they follow whatever
compatibility path those PRs take.

Consumers that don't know the new fields ignore them, which the tolerant-reader rule
already requires. Producers don't need to change anything.

## Test Plan

The example artifacts become fixtures in `test/test-data`:

- `good-risk-catalog-assets.yaml`: the store risk catalog.
- `good-policy-risk-assessment.yaml`: the website policy.
- `good-policy-transferred-risk.yaml`: the invoicing policy.
- `good-evaluation-log-resource-assets.yaml`: the images bucket log.

Negative fixtures, each already checked against the draft schema:

- A risk naming a kind of asset the catalog doesn't define.
- A kind of asset naming a classification the catalog doesn't define.
- An acceptance authority naming an undeclared role.
- An acceptance criterion naming an undeclared assessment plan.
- An acceptance criterion with an operator but no plan.
- A treatment naming an assessment that isn't in the policy.
- A transfer naming an undeclared party, and one with an unknown type.
- An assessment with a likelihood outside the scale.
- A resource asset reference without an `entry-id`.

Duplicate classification, asset, assessment and transfer ids also get a negative
fixture each.

Once gemaraproj/gemara#626 and gemaraproj/gemara#482 land, the enforcement and audit
sketches become fixtures too, with negatives for an accepted finding whose
disposition isn't `Open` and an accepted finding with no `risk`.

The existing fixture manifest test keeps every current fixture at its current
outcome. go-gemara and gemara-python round-trip the new fixtures.

## Alternatives Considered

**An asset inventory in the `RiskCatalog`.** The earlier draft of this proposal did
this. It asks Layer 3 to know instances it can't know yet, and it duplicates
inventories that already exist. Kinds of asset carry what the risk model needs, and
the link to instances comes from the resources themselves.

**Residual risk and likelihood in the `RiskCatalog`.** This was suggested in
gemaraproj/gemara#636. It works when one catalog serves one policy. When several
policies share a catalog and pick different controls, a single residual in the
catalog is wrong for all but one of them.

**Classification as free strings.** `#Dimensions.sensitivity` already does this. A
string can scope a policy, but it carries no impact, so nothing downstream can derive
severity from it.

**Typed treatments replacing mitigated and accepted.** The earlier draft replaced the
two lists with one list of typed treatments. That is cleaner on paper but breaks
every existing `Policy` with risks. Adding fields to the lists we have, plus one new
list for transfers, gives the same expressiveness without the break.

**Fixed weights per control.** Simple, and common in tools that triage findings. The
weights stand in for business exposure without knowing what's exposed, so the same
failure on two very different resources gets the same weight. This proposal keeps a
fixed priority as an override and derives the default from the asset.

**Taking evaluation logs at face value.** Reading the latest log, or the first one
found, makes the result depend on which log a consumer happened to read. Settling
logs by a rule the `Policy` declares, and keeping the losing logs, avoids that.

**Separate proposals for assets, assessment, treatment, findings and audit.** Each
piece is reviewable alone, but they only make sense together. A kind of asset with
nothing to derive severity from, or a residual with nothing to compare it to, would
be hard to judge on its own. Keeping one proposal shows the whole chain. Its
implementation can still land in stages, starting with Layer 3.

## Drawbacks

This adds a lot of optional surface to the `RiskCatalog` and `Policy`. Most users
won't need most of it, and the schemas get harder to read for those who don't.

Ratings are judgments. Recording them in a structured way can make them look more
precise than they are. The required `rationale` is there to keep the reasoning next
to the rating.

Deconfliction can hide failures. A rule that settles a conflict as "Needs Review" can
cover a separate, real failure. Keeping every source log on the finding reduces this
but doesn't remove it.

The prioritization rule is documented, not enforced. Tools may implement it
differently, and findings may then sort differently in different tools.

Parts of the proposal depend on gemaraproj/gemara#626, gemaraproj/gemara#482 and
gemaraproj/gemara#485, none of which have merged. If they change shape, the finding
and audit parts of this proposal change with them.

## Implementation History

- 2026-12-05: Proposal opened as "Model assets and policy-based residual risk
  acceptance", with an asset inventory in the `RiskCatalog` and typed treatments
  replacing the `Policy` risk lists.
- 2026-12-05: Rewritten as one proposal covering the whole chain. Assets became kinds
  of asset, contextual assessment moved to the `Policy`, the treatment changes became
  additive, and prioritization and multi-source deconfliction came into scope.
  Based on the discussion in gemaraproj/gemara#636 and on
  gemaraproj/gemara#641.
