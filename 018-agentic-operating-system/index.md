# S018 · A local-first agentic operating system for Sir

| Field | Value |
| --- | --- |
| Feature | Local-first agentic operating system |
| Status | Proposed |
| Date | 2026-12-20 |
| Builds on | S001–005, S008, S009, S013–015 |

“Tell me each morning which projects need my attention.” The first time, Sir identifies projects and asks about ambiguous permissions. It finds existing checks, assigns the remaining work, and shows the proposed schedule. The next morning a timer runs those checks without a model. A failed check opens one follow-up with evidence. The user can say “Explain the second one” and grant an agent access to the relevant summary. Closing the conversation leaves the schedule running.

Sir's **agentic operating system** is the application layer on a user's machine that owns responsibilities, allocates isolated resources, checks authority, runs durable work, and reconciles outcomes across interfaces. The host OS still enforces process and device boundaries. A chat client supplies intent. An agent framework can implement a specialist. A workflow engine executes declared steps. Sir binds these parts to the same project identity, policy and execution history.

The local installation remains free and useful offline. Hosted connectivity requires a valid entitlement. Model and integration charges belong to their respective providers.

## What exists today

Source snapshot on 2026-12-20. Deployment and platform certification require separate evidence. Despite the S014 and S015 “Future” labels, the CLI includes [remote executors](https://github.com/sir-sh/cli/tree/c2042522579502f01ab56bb6fcd1a5fcd9641bf7/app/Services/Remote) and scheduling code. File presence alone does not establish that either spec is complete.

| Public evidence | Existing behavior | Migration decision |
| --- | --- | --- |
| [CLI runner](https://github.com/sir-sh/cli/blob/c2042522579502f01ab56bb6fcd1a5fcd9641bf7/app/Services/Workflows/WorkflowRunner.php) and [package](https://github.com/sir-sh/cli/blob/c2042522579502f01ab56bb6fcd1a5fcd9641bf7/composer.json) | Laravel Zero loads existing workflows and processes task, method and shell steps. | Keep that adapter, YAML semantics and CLI. An arbitrary shell step has unknown model consumption until constrained and measured. |
| [Ask Sir](https://github.com/sir-sh/cli/blob/c2042522579502f01ab56bb6fcd1a5fcd9641bf7/app/Services/Dashboard/AskSir.php) and [voice input](https://github.com/sir-sh/cli/blob/c2042522579502f01ab56bb6fcd1a5fcd9641bf7/dashboard/ask-voice.js) | Local text commands and optional reviewed voice transcription. | Add conversation continuity around the existing review path. Dictation alone does not provide two-way voice. |
| [MCP tools](https://github.com/sir-sh/cli/blob/c2042522579502f01ab56bb6fcd1a5fcd9641bf7/app/Services/Mcp/WorkflowServer.php) and [run receipts](https://github.com/sir-sh/cli/blob/c2042522579502f01ab56bb6fcd1a5fcd9641bf7/app/Services/Approvals/PendingRuns.php) | Tools can preview and request local runs. The terminal reviews a request. Status is scoped to the project. | Preserve request IDs and receipt semantics. A run request never constitutes an approval. |
| [Scheduler](https://github.com/sir-sh/cli/blob/c2042522579502f01ab56bb6fcd1a5fcd9641bf7/app/Services/Scheduling/SchedulerDaemon.php) and [history](https://github.com/sir-sh/cli/blob/c2042522579502f01ab56bb6fcd1a5fcd9641bf7/app/Services/Scheduling/ScheduleHistory.php) | A daemon evaluates schedules and records attempts in project files. | Introduce durable occurrence identities and recovery before enabling automatic catch-up. Do not infer completion from process liveness. |
| [Registry client](https://github.com/sir-sh/cli/blob/c2042522579502f01ab56bb6fcd1a5fcd9641bf7/app/Services/DashboardRegistry.php), [catalogue](https://github.com/sir-sh/website/blob/c462352ba6fdfe8cd85f4907d29f622ac65b25a0/src/app/api/workflows/route.ts), [fixtures](https://github.com/sir-sh/workflows/blob/c14a3a5d12646d13eb9ba50c65e47e35ec4dac93/VALIDATION.md) | Reviewed YAML is checked against its revision and digest on installation. | Index existing metadata locally. Preserve separate decisions for installing, authorizing and running. |
| [Public pairing instructions](https://github.com/sir-sh/cli/blob/c2042522579502f01ab56bb6fcd1a5fcd9641bf7/README.md#pair-a-project-with-sir-remote) | The operator shares specific revisions. An interactive watcher reviews eligible run requests. | Keep that contract working. Negotiate future capabilities independently. A gateway request differs from the remote execution drivers described by S014. |
| [Quickstart](https://github.com/sir-sh/docs/blob/0664bee2b2d66d9a4ff2e012d17a095a933090f7/QUICKSTART.md) and [website build](https://github.com/sir-sh/website/blob/c462352ba6fdfe8cd85f4907d29f622ac65b25a0/scripts/fetch-content.js) | Documentation and selected specifications feed the site. | Retain working examples. Add S018 to site navigation only after publication and link verification. |

## Read in order

1. [Research and platform choices](research.md) compares alternatives and identifies evidence gaps.
2. [Functional requirements](functional-requirements.md) assigns responsibility for each action.
3. [Interfaces and lifecycle](interface-requirements.md) defines identities, transitions and authorization.
4. [Operational requirements](non-functional-requirements.md) defines privacy, performance and platform gates.
5. [Migration and failure cases](edge-cases.md) covers rollout, rollback and ambiguous outcomes.
6. [Acceptance scenarios](acceptance-scenarios.md) describes the evidence to collect.
7. [Success criteria](success-criteria.md) links staged delivery to scenario IDs.

S016 and S017 are reserved in the scheduling specification. This proposal assigns no implementation status to them.
