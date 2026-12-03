# Keel — optional reader-model adaptation (Opensiro roadmap)
**PLAN_ONLY · proposal-stage GO · research NEEDS_EVIDENCE · DRAFT — NOT PUBLISHED**

**One-sentence proposal:** Let a developer compose an optional actor which chooses new reader model trials and lasting preferences under owner-defined rights.
**Canonical decision receipt:** [roadmap.md](roadmap.md).
**Technical companion:** [constructor-sufficiency.md](constructor-sufficiency.md).
**Working fork:** opensiro-contributions/keel.
**Case:** .opensiro/issues/s4-model-trial-adaptation-20261125 on opensiro/meta.
## 1. Why Opensiro and central accepted VSM assessment
VSM-informed ownership may simplify engineering; this is a research hypothesis, not proven savings or a mandate.

> ACCEPTED HISTORICAL INDEX — not current grades
> S1=A · S2=A · S3=A · S3*=A · S4=— · S5=P

[Accepted assessment](https://github.com/opensiro/vsm-harness-index/blob/7abafd36dd9216d94e795dac9e6030bc0e8e56a6/assessments/ke/keel.md) · 7abafd36dd9216d94e795dac9e6030bc0e8e56a6 · blob a5386e12418ca14fc4a17e32786b4026104e064f · review a7981c9d6d022d3086e6ac09dc9358f0aba4727b · 2026-11-20 · Profile 0.2.4 / Methodology 0.3.8.

**Repository-wide audit:** Initial census and targeted refresh; [Original HEAD](https://github.com/agent-sh/keel/commit/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb); local daemon and optional fleet; directory census and targeted runtime/authority/experiment paths.

| Function | Historical state | Current source | Priority |
| --- | --- | --- | --- |
| **S1 · Operations** | A | [src/engine/turn.ts](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/engine/turn.ts) | NO_TARGET |
| **S2 · Coordination** | A | [src/automation/agents.ts](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/automation/agents.ts) | NO_TARGET |
| **S3 · Current management** | A | [src/automation/budget.ts](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/automation/budget.ts) | NO_TARGET |
| **S3* · Independent review** | A | [src/automation/verify.ts](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/automation/verify.ts) | NO_TARGET |
| **S4 · Future adaptation** | — | [src/server/routes/model-trials.ts](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/server/routes/model-trials.ts) | P0: external novelty and trials, no lasting delegated adoption |
| **S5 · Identity/policy** | P | [src/server/routes/admin.ts](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/server/routes/admin.ts) | NO_TARGET: parent |
A = autonomous owner; C = developer-composable path; P = parent-governed; A(P)/C(P) = additional parent mode; — = bounded absence; ? = unresolved. Ownership categories, not quality ranks.

**Priority rationale:** S4 has existing evidence and a specific missing future effect. Other functions do not need mandatory conversion.
**Deliberate exclusions / methodology challenge:** Owner settings remain parent-owned; experiments explicitly avoid kept switches. Historical grade is not current classification.
**Contributor / maintainer interests:** [Maintainer response](https://github.com/agent-sh/keel/issues/1#issuecomment-7352866111) reserves trial initiation and durable adoption to the owner; requires concrete workload, baseline comparison and demonstrated isolation need. Issue #1 closed not planned. [Owner follow-up](https://github.com/agent-sh/keel/issues/1#issuecomment-7381278699) requests review of the revised direction.
## 2. Selected construction hypothesis and operator outcome
**Target transition:** S4=— -> S4=C

[Index #3738](https://github.com/opensiro/vsm-harness-index/issues/3738) OPEN: S4=P is a hypothesis, not an accepted grade. Preserve historical S4=— -> S4=C as canonical C construction target; if P is established, preserve independent manual mode and investigate S4=P -> S4=C(P) as optional configuration.
**Function-specific disturbance:** Provider lists a new model after baseline.
**Proposed C capability (P0):** Optional developer-composed reader-model adaptation using discovery, guarded trials, frozen reports, a persistent consumer-scoped preference and later read receipts; no global reader-tier mutation.
**Best native operator alternative:** Start reader trial, inspect report, manually edit the existing reader tier; compare isolated manual selection for the same consumer before delegation.
**Expected user benefit:** Hypothetical scoped delegation of when to test/adopt and actual future read without broad settings rights.
**Architectural sufficiency argument:** Existing discovery and guarded experiment reused; developer actor makes lawful choices; consumer-specific preference and actual feedback close future adaptation.
## 3. Existing native work versus missing construction
**Track A — native coverage:** [src/providers/first-seen.ts](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/providers/first-seen.ts), [src/server/routes/model-trials.ts](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/server/routes/model-trials.ts), [src/admin/experiments.ts](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/admin/experiments.ts), [src/admin/experiment-report.ts](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/admin/experiment-report.ts), [src/engine/readers.ts](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/engine/readers.ts); historical all-state queries empty before publication; original #1 closed not planned. [Reader tier](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/engine/agent-defaults.ts), [tier routing](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/engine/tiers.ts) and [owner import](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/server/routes/tiers.ts) already cover persistent manual preference and model-generated owner-reviewed tier import; no new tier proposed.
Current HEAD 426f754e35575186945c514f8893518aaa5dc956: [model trial](https://github.com/agent-sh/keel/blob/426f754e35575186945c514f8893518aaa5dc956/src/engine/model-trial.ts) temporary tree-scoped selection; [experiment assignment](https://github.com/agent-sh/keel/blob/426f754e35575186945c514f8893518aaa5dc956/src/admin/experiments.ts#L426-L454) repository filter; [reader outcomes](https://github.com/agent-sh/keel/blob/426f754e35575186945c514f8893518aaa5dc956/src/engine/readers.ts) feedback. [Agent spawn](https://github.com/agent-sh/keel/blob/426f754e35575186945c514f8893518aaa5dc956/src/automation/agents.ts#L1095-L1144) supports explicit model and named tiers, not necessarily every compiled-read subcall. Existing composition: manual scoped agent selection and temporary role trials partly available; durable consumer-specific reader decision authority and feedback not established by reviewed paths. Equivalent native composition would falsify proposal.

**Track B — independent on-top C construction:** typed candidate/report callbacks, consumer-scoped selection and adoption/revert, actual later read feedback.
| C link | Native | Proposed |
| --- | --- | --- |
| Novelty and trial | listing, manual trial | actor starts or defers |
| Durable future effect | frozen report; manual settings | adopt or retain preference for one authorized consumer; shared tier unchanged |
| Rights and feedback | eligibility, guard | owner envelope, rollback and later receipt |
**Distinctness and falsifier:** Existing equivalent first-party scoped closure or no actual downstream effect refutes the proposal.
## 4. Priorities and minimum sufficient result
- **P0:** Optional developer-composed reader-model adaptation using discovery, guarded trials, frozen reports, a persistent consumer-scoped preference and later read receipts; no global reader-tier mutation.
- **P1:** Owner-defined consumer/model/provider and spend envelope, reader-specific quality guard, isolated preference and actual-model/fallback receipts.
- **P2:** preserve parent mode if established; optional C(P) configuration; other roles outside scope.
**Proposed C-sufficiency verdict:** PROPOSED_C_SUFFICIENT, not shipped.
## 5. Proposed acceptance and stop gates
**Future positive test:** New reader candidate, actor starts trial, frozen quality/cost report, adopts and real later read uses it with receipt.
**Future negative test:** Retain, revoked/stale rights, guard failure, model gone, owner override, unauthorized tier consumers and no spillover.
**Proposed falsifier:** No actual effect/feedback or already equivalent native path.
**Validation state:** NOT_RUN
## 6. Independent paths
**Original-native contribution:** Reuse trial and reader seams, seek maintainer feedback separately.
**Profile / Skills:** No rule change; separate reassessment if justified.
**Domain fork:** Optional MIT experiment after authorization.
## 7. Cost hypothesis
Compare A shared owner-selected reader tier, B isolated manually selected reader model for the same recurring read-only codebase-change workload, C delegated adaptation under owner-defined policy. Match tasks, accuracy, coverage, cost, fallback frequency and operator time; stop if B suffices or C adds no meaningful benefit. Scenario HYPOTHETICAL; no actual demand or measured isolation benefit. Cost status NOT_MEASURED.
## 8. Decision / handoff
**Proposal-stage decision:** GO
**Research disposition:** NEEDS_EVIDENCE
**Decision reason / next permitted step:** Credible bounded design; no tests, demand or measured savings. Maintainers decide adoption.
**Agent/developer handoff:** [constructor-sufficiency.md](constructor-sufficiency.md) and [roadmap.md](roadmap.md).
**Rights and publication:** MIT [license](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/LICENSE); inherited [CONTRIBUTING](https://github.com/agent-sh/.github/blob/0011d30037ea379c7392cf7379be021d3365b8b7/CONTRIBUTING.md) welcomes responsible AI-assisted contributions; [Feature Request](https://github.com/agent-sh/.github/blob/0011d30037ea379c7392cf7379be021d3365b8b7/.github/ISSUE_TEMPLATE/feature.yml) requires Problem and Proposed solution, Alternatives considered optional. No CLA/DCO requirement found in reviewed files. Historical all-state queries empty before publication; original #1 is now closed not planned. Fork verified parent and admin/push, Issues disabled. Owner-directed roadmap bootstrap ACTIVE/ALLOW; not public consent. No public fork Issue or PR; original Issue closed not planned; separate exact approval required for follow-up.
**AI disclosure:** AI-assisted, no native tests or independent human review claimed.

**Original Issue publication:** https://github.com/agent-sh/keel/issues/1 — CLOSED (not planned; 2026-12-02); [publication receipt](publication-receipt.md). PLAN_ONLY and unpublished fork-local draft status refer to the internal proposal, not the published original Issue.
