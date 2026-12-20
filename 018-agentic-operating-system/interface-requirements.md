# S018 · Runtime and interface contract

These proposed domain records leave existing CLI flags, MCP schemas and relay payloads unchanged. Version each external interface independently. Keep adapters at the edge and reject unsupported operations. Core state belongs on the selected installation.

## S018-IF-001 · Commands and components

```mermaid
flowchart TD
    UI[Local conversation or CLI] --> Sir[Sir coordinator]
    Sir -->|lookup and assign| Policy[Local policy and dispatcher]
    Timer[Schedule or event] --> Policy
    Policy -->|authorized plan| Run[Workflow runner]
    Policy -->|scoped assignment| Worker[Isolated specialist]
    Worker -->|propose action| Policy
    Worker -->|scoped context| Model[Provider router]
    Run -->|explicit reasoning step| Model
    Run -->|operation reference| Broker[Vault broker]
    Broker -->|inside trusted connector| Service[Approved destination]
    Policy --> Store[(Local state and outbox)]
    Run -->|report result| Policy
    Worker -->|report result| Policy
    Store -->|authorized receipts| Sir
    Store --> Inbox[Needs Attention]
```

A worker proposal returns to policy as a new decision. Its authority can only narrow. Any expansion requires a separate user grant. The dispatcher alone commits transitions. A workflow invokes a provider only through an explicitly permitted inference step. Timers never need to wake the conversational model to schedule work.

| Owner | Minimum durable record | Invariant |
| --- | --- | --- |
| Local profile | installation, project identity, actor, policy revision | Server resolves membership on every operation. A display path or device label is insufficient. |
| Coordinator | conversation, goal, task, parent, dependencies, owner, result recipient | Each assigned task has one current owner. Reject cycles and enforce depth and fan-out limits. |
| Scheduler | responsibility, revision, trigger, UTC occurrence, zone, overlap and catch-up policy | Unique occurrence per installation, project, responsibility and scheduled instant. Reconfiguration invalidates pending plans. |
| Dispatcher | run, task, plan fingerprint, attempt, state, sequence, claim, deadline | Compare expected sequence and current claim when changing state. Reject stale completions. |
| Approver | subject, plan, exact inputs reference, allowed effects, destination, policy revision, decision, expiry, consumption | Local revalidation and one-time consumption are atomic with a run claim. Standing policy may issue separate bounded grants. |
| Worker manager | worker, workspace, project, driver, access rules, resource ceilings, retention | Refuse work until the driver enforces the declared isolation. No ambient inheritance from the parent. |
| Result store | run, revision, outcome, timestamps, typed summary, artifact references | No raw output in the activity stream. Enforce artifact ACLs and retention separately. |
| Event outbox | event ID, aggregate ID, sequence, event kind, permitted fields | Commit state and event in one transaction. Retry publication and deduplicate consumption. |

Start with a per-profile local SQLite database for new durable state, checked for availability before activation. Use short transactions, uniqueness constraints and bounded writer waits. Keep effects outside database transactions. A busy or unavailable store prevents dispatch. Allow existing CLI operations that do not need this store. Give legacy files a read adapter during migration. Do not assign multiple authoritative writers to the same run.

## S018-IF-002 · Task, workflow and agent lifecycle

```mermaid
stateDiagram-v2
    [*] --> Queued
    Queued --> Waiting: dependency or approval
    Waiting --> Queued: cleared
    Waiting --> Cancelled: declined or expired
    Queued --> Running: grant and claim
    Running --> Verifying: result recorded
    Running --> Reconciling: interruption
    Running --> Failed: known failure
    Reconciling --> Verifying: receipt found
    Reconciling --> Waiting: outcome unknown
    Verifying --> Completed: evidence matches
    Verifying --> Failed: mismatch
    Failed --> Queued: approved safe retry as new attempt
    Queued --> Cancelled
    Completed --> [*]
    Cancelled --> [*]
```

An unresolved external effect places the task on hold. Releasing that hold requires a confirmed outcome or explicit recovery decision. A cancellation during active execution follows the same reconciliation path. Keep attempt outcomes immutable. For a failed dependency, hold or cancel dependents according to the plan. A rejected approval must never fall through to a success branch.

Agent lifecycle is distinct from task state. Allocate an available specialist, provision the workspace, run one assignment, publish a result, and park or retire. A sleeping specialist holds no active provider session. Release mutable resources after verification and approved artifact transfer. A user pause prevents new claims, including automatic retries.

For each failure, group by project, responsibility, revision, step and typed reason. Store first and last occurrence, count, associated attempts, next action, snooze and resolution. A healthy unrelated run cannot close the group. Reopen on recurrence. Never use raw exception text as a grouping key.

## S018-IF-003 · Model and vault routing

1. Resolve the smallest necessary context locally. If a deterministic action suffices, record usage as zero only for an observable, controlled path. For opaque commands, record usage as unknown.
2. Select an allowed provider by capability and budget. Atomically reserve estimated upper bounds against the same parent budget for parallel children. When prices are unknown and a hard monetary cap applies, hold for a bounded alternative. Count actual charges once per unique provider request and reconcile pending charges. Separate speech costs from workflow inference.
3. For an integration step, send a typed operation and opaque connection reference to the broker. Check the caller, scope, revision, destination and expiry. A trusted connector performs the operation using native secret storage or a maintained secure backend. Disallow arbitrary destinations and unapproved redirects. Return only declared fields. Record a decision ID and result code without response bodies.
4. Redact residual diagnostics, minimize retention and keep secrets out of model context, scripts, command arguments, workflow source, worker environments, logs, traces, gateway traffic, notifications, telemetry and support bundles. Isolate third-party components requiring raw secrets inside the trusted boundary or mark them unsupported.

## S018-IF-004 · Pairing, handoff and recovery

```mermaid
sequenceDiagram
    participant U as Authorized web or mobile client
    participant G as Paid gateway
    participant L as Local installation
    U->>G: Request a short-lived pairing
    L->>G: Redeem after local confirmation
    G-->>L: Scoped device association
    L->>G: Outbound sync of opted-in metadata
    U->>G: Request a shared operation
    G-->>L: Deliver during authorized sync
    L->>L: Verify revision, policy and required approval
    L->>G: Reconfirm current request and entitlement
    G-->>L: Confirm once or decline
    L->>L: Claim locally and execute if valid
    L->>G: Publish allowed outcome
    U->>G: Read latest status after reconnect
```

Pairing a local installation and authorizing a client are distinct. A mobile client never borrows the installation credential. The gateway may hold account, entitlement, authorized device associations and narrowly shared metadata. Keep vault contents, files, raw logs, agent memory and conversations local by default. Display which endpoint receives any opt-in audio or conversation content. Do not promise end-to-end confidentiality until tested across actual relay, notification and backup paths.

Legacy clients keep local operator confirmation. A future remote approval needs explicit enrollment, scoped local policy and a fresh approval bound to the exact operation. It cannot change a legacy request. On reconnect, fetch status before resubmitting. For versioned event streams, resume after the last acknowledged sequence, deduplicate by event ID and refresh from an authorized snapshot on a gap. Preserve installation and project identity throughout handoff.
