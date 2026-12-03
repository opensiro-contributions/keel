### Revised proposal: Consumer-scoped model adaptation

Following the maintainer's feedback, the revised hypothesis focuses on consumer-scoped model adaptation rather than delegated changes to the shared reader tier.

Consider a recurring read-only agent responsible for analyzing changes across a large codebase. Its workload may favor a different reader model from the one used by general-purpose readers or Explore agents.

Several existing Keel mechanisms appear relevant:

- [Model trials](https://github.com/agent-sh/keel/blob/426f754e35575186945c514f8893518aaa5dc956/src/engine/model-trial.ts) already support temporary role-specific model selection within session trees.
- [Experiment assignment](https://github.com/agent-sh/keel/blob/426f754e35575186945c514f8893518aaa5dc956/src/admin/experiments.ts#L426-L454) supports repository-scoped experiments.
- [Reader outcomes](https://github.com/agent-sh/keel/blob/426f754e35575186945c514f8893518aaa5dc956/src/engine/readers.ts) provide operational evidence, including model usage, unread material and cost-related information.

The proposed extension would allow a developer-composed adaptation actor to select and evaluate candidate models and retain a preferred model exclusively for an explicitly authorized consumer. The shared reader tier, other agents and the owner's manual workflow would remain unchanged.

Before proposing an implementation, three approaches should be compared:

1. The existing owner-selected reader baseline.
2. An isolated, manually selected reader model for the same workload.
3. Delegated adaptation under an owner-defined model and budget policy.

The comparison should cover factual accuracy, coverage, cost, fallback frequency and operator time across repeated tasks.

If the second approach is sufficient, or the third provides no meaningful additional benefit, there would be no justification for introducing delegated adaptation.

### VSM assessment implications

A [re-review of Keel's VSM assessment](https://github.com/opensiro/vsm-harness-index/issues/3738) has been opened to investigate whether the newer experiment infrastructure already constitutes a complete owner-governed adaptation loop (S4=P).

The revised Roadmap would investigate an optional S4=C(P) configuration while preserving the existing parent-governed mode.

No implementation or measured advantage is claimed at this stage.

*AI-generated architectural proposal based on the maintainer's feedback and source-code analysis.*