# Keel — reader adaptation
## Identity and pins
- Receipt contract: proposal-gate
- Original repository: agent-sh/keel
- Original HEAD: 205a848360f4339b0fd3e45e5bfc3b6151ebc9fb
- Observed at: 2026-11-26
- Initial research HEAD: 86a03cc80fb2841fdb117d521e7f54db0898eb9b (2026-11-25); targeted source refresh before proposal, not a new Index assessment.
- Accepted Index assessment: https://github.com/opensiro/vsm-harness-index/blob/7abafd36dd9216d94e795dac9e6030bc0e8e56a6/assessments/ke/keel.md
- Accepted assessment blob SHA: a5386e12418ca14fc4a17e32786b4026104e064f
- Accepted review ref: a7981c9d6d022d3086e6ac09dc9358f0aba4727b
- Accepted reviewed at: 2026-11-20
- Accepted VSM vector: S1=A · S2=A · S3=A · S3*=A · S4=— · S5=P
- Accepted Profile version: 0.2.4
- Accepted Methodology version: 0.3.8
- Review age: 6 days.
- System in focus: local Bun daemon, built-in agent trees and optional fleet; providers external and owner parent.
- Repository-wide source map: Initial 2426-file directory census; refreshed tree 2599 tracked files, targeted change review of engine, providers, automation, safety, fleet, admin, server, board, tools, clients, docs/tests/package; targeted deep reads of decision paths, not every file. [src/engine/turn.ts](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/engine/turn.ts), [src/automation/agents.ts](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/automation/agents.ts), [src/automation/budget.ts](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/automation/budget.ts), [src/automation/verify.ts](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/automation/verify.ts), [src/server/routes/model-trials.ts](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/server/routes/model-trials.ts), [src/server/routes/admin.ts](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/server/routes/admin.ts).
- Target transition: S4=— -> S4=C
- Proposed C construction: Optional developer-composed reader-model adaptation using discovery, guarded trials, frozen reports, a persistent consumer-scoped preference and later read receipts; no global reader-tier mutation.
- C sufficiency falsifier: equivalent scoped autonomous actor and actual later reader effect already exists, or proposed path is only temporary trial or generic settings write.
- Priority rationale: external novelty and experiments make S4 concrete; four historical A functions and parent S5 have no independently justified C target. Current S4 may differ from historical classification; no regrade.
## Rights and authority
MIT [license](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/LICENSE); inherited [CONTRIBUTING](https://github.com/agent-sh/.github/blob/0011d30037ea379c7392cf7379be021d3365b8b7/CONTRIBUTING.md) welcomes responsible AI-assisted contributions; [Feature Request](https://github.com/agent-sh/.github/blob/0011d30037ea379c7392cf7379be021d3365b8b7/.github/ISSUE_TEMPLATE/feature.yml) requires Problem and Proposed solution, Alternatives considered optional. No CLA/DCO requirement found in reviewed files. Historical all-state queries empty before publication; original #1 is now closed not planned. Verified fork parent and admin/push; Issues disabled. Owner-directed roadmap bootstrap ACTIVE/ALLOW, not public consent. [Claim](https://github.com/opensiro/upstream/issues/58#issuecomment-7171894968).
## Existing work / overlap
[src/providers/first-seen.ts](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/providers/first-seen.ts) discovers post-baseline models; [src/server/routes/model-trials.ts](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/server/routes/model-trials.ts) starts trial on owner press with one live experiment and guard metrics. [src/admin/experiments.ts](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/admin/experiments.ts) freezes result and explicitly disallows kept switches; [src/admin/experiment-report.ts](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/admin/experiment-report.ts) returns winner/inconclusive/regression. [reader tier](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/engine/agent-defaults.ts) and [turn.ts](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/engine/turn.ts) use an owner-defined tier after trial model and before small_models. [tiers.ts](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/engine/tiers.ts) and [agents.ts](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/automation/agents.ts) show this tier can route Explore and explicitly named or mapped agents. [tier import](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/server/routes/tiers.ts) saves only on owner action. Historical shared-tier hypothesis superseded: preserve the shared setting; investigate durable consumer-scoped authority. No prior case found at original research time; now reuse existing #1, no new Issue.
[Maintainer response](https://github.com/agent-sh/keel/issues/1#issuecomment-7352866111) reserves trial initiation and durable adoption to the owner; requires concrete workload, baseline comparison and demonstrated isolation need. Issue #1 closed not planned. [Owner follow-up](https://github.com/agent-sh/keel/issues/1#issuecomment-7381278699) requests review of the revised direction.

Current HEAD 426f754e35575186945c514f8893518aaa5dc956: [model trial](https://github.com/agent-sh/keel/blob/426f754e35575186945c514f8893518aaa5dc956/src/engine/model-trial.ts) temporary tree-scoped selection; [experiment assignment](https://github.com/agent-sh/keel/blob/426f754e35575186945c514f8893518aaa5dc956/src/admin/experiments.ts#L426-L454) repository filter; [reader outcomes](https://github.com/agent-sh/keel/blob/426f754e35575186945c514f8893518aaa5dc956/src/engine/readers.ts) feedback. [Agent spawn](https://github.com/agent-sh/keel/blob/426f754e35575186945c514f8893518aaa5dc956/src/automation/agents.ts#L1095-L1144) supports explicit model and named tiers, not necessarily every compiled-read subcall. Existing composition: manual scoped agent selection and temporary role trials partly available; durable consumer-specific reader decision authority and feedback not established by reviewed paths. Equivalent native composition would falsify proposal.

[Index #3738](https://github.com/opensiro/vsm-harness-index/issues/3738) OPEN: S4=P is a hypothesis, not an accepted grade. Preserve historical S4=— -> S4=C as canonical C construction target; if P is established, preserve independent manual mode and investigate S4=P -> S4=C(P) as optional configuration.
## Parallel contribution-on-top review
- Evaluation object: future reader-role configuration following external model novelty.
- Existing-work overlap: discovery, guarded trials, reports, role selection and fallback shipped; no lasting delegated adoption observed.
- Our on-top contribution: actor chooses trial/defer and adopt/retain for one authorized consumer; unchanged shared reader tier and later actual feedback.
- Incremental benefit: hypothetical distinct consumer preference and delegated adaptation; compare manual isolation first.
- Decision scope: architectural feasibility, not demand or adoption. Reject notification only, arbitrary admin writer, fixed cheapest-model promotion. Manual owner alternative remains.
## Function ownership
- S1 disposition: NO_TARGET; model executes via [src/engine/turn.ts](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/engine/turn.ts).
- S2 disposition: NO_TARGET; parent coordinates workers via [src/automation/agents.ts](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/automation/agents.ts).
- S3 disposition: NO_TARGET; present commitments and budget via [src/automation/budget.ts](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/automation/budget.ts).
- S3* disposition: NO_TARGET; goal verification via [src/automation/verify.ts](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/automation/verify.ts).
- S4 disposition: P0; external novelty and experiments; no enduring scoped adoption observed, parent adaptation possible.
- S5 disposition: NO_TARGET; owner controls policy/settings via [src/server/routes/admin.ts](https://github.com/agent-sh/keel/blob/205a848360f4339b0fd3e45e5bfc3b6151ebc9fb/src/server/routes/admin.ts). Maintainer reserves trial initiation and durable adoption; see feedback above.
## Capability priority
- P0: Optional developer-composed reader-model adaptation using discovery, guarded trials, frozen reports, a persistent consumer-scoped preference and later read receipts; no global reader-tier mutation.
- P1 dependencies: Owner-defined consumer/model/provider and spend envelope, reader-specific quality guard, isolated preference and actual-model/fallback receipts.
- P2 optional: preserve parent mode if Index re-review establishes P, then investigate C(P); no other roles.
- Scenario basis: HYPOTHETICAL
- Proposal-stage decision: GO
- Research disposition: NEEDS_EVIDENCE
- Proposed validation: fake listing, start/defer, frozen report with quality/cost guards, adopt/retain, actual non-trial read and receipt; deny stale/revoked/guard-failed/unlisted, no spillover.
- Validation state: NOT_RUN
- Proposal falsifier: equivalent native C, ineffective authority or no actual later read feedback.
## Implementation options
Reuse trial and frozen report. Register scoped candidate/report callbacks; isolate trial and persistent decision to authorized consumer. Preserve shared reader tier, other tiers and small_models; enforce scope, provider policy, budget, revision and revocation at decision and use. Return actual model, fallback and usage/quality evidence; keep manual default.
## Specification and domain alternatives
Index re-review #3738 open; preserve accepted grades pending review; no method change or implementation authorized. MIT fork experiment optional after approval.
## Cost experiment
- Cost status: NOT_MEASURED
Compare A shared owner-selected reader tier, B isolated manually selected reader model for the same recurring read-only codebase-change workload, C delegated adaptation under owner-defined policy. Match tasks, accuracy, coverage, cost, fallback frequency and operator time; stop if B suffices or C adds no meaningful benefit. Scenario HYPOTHETICAL; no actual demand or measured isolation benefit.
## Delivery and publication
- Result: NEEDS_EVIDENCE
- External issue: DRAFT — NOT PUBLISHED
- Actual original publication outcome (post-draft): PUBLISHED / CLOSED (not planned) — https://github.com/agent-sh/keel/issues/1; [publication receipt](publication-receipt.md). The preceding field is the historical proposal-stage contract, not the live Issue status.
- Fork issue: FORK_ISSUES_DISABLED / NOT_PUBLISHED
PLAN_ONLY; no tests/product change/Index grade change. Separate exact consent and history gate.
- Publication review source HEAD: 426f754e35575186945c514f8893518aaa5dc956
- Publication review action: original_issue_comment
- Publication review destination: https://github.com/agent-sh/keel/issues/1
- Publication review title SHA256: fa31efe58fdbc20c7898691b2c62df3a2f304591f291ecc53d65d7dbccaa9406
- Publication review history SHA256: d8680cfe3b28ccc26a95eb0468da97a773f7ab8eaac4f001afb7240deb264e48
- Publication review resolution: REUSE_EXISTING
- Publication review rationale: [Maintainer response](https://github.com/agent-sh/keel/issues/1#issuecomment-7352866111) reserves trial initiation and durable adoption to the owner; requires concrete workload, baseline comparison and demonstrated isolation need. Issue #1 closed not planned. [Owner follow-up](https://github.com/agent-sh/keel/issues/1#issuecomment-7381278699) requests review of the revised direction. Compare A shared owner-selected reader tier, B isolated manually selected reader model for the same recurring read-only codebase-change workload, C delegated adaptation under owner-defined policy. Match tasks, accuracy, coverage, cost, fallback frequency and operator time; stop if B suffices or C adds no meaningful benefit. Scenario HYPOTHETICAL; no actual demand or measured isolation benefit. Native trial scope, explicit agent model and tiers already exist; missing durable reader consumer-specific decision path is a hypothesis, not proof of absence. Additive methodological response, no request to reopen.

- Follow-up comment readback: https://github.com/agent-sh/keel/issues/1#issuecomment-7382142741 — exact match; [receipt](maintainer-comment-receipt.md). Original Issue remains CLOSED / not planned.
