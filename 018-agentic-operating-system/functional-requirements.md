# S018 · Functional requirements

## S018-FR-001 · One conversation and bounded delegation

Sir accepts text and voice, resolves references within the selected installation and project, and proposes a plan. The runtime exposes only orchestration operations to Sir. A specialist receives a scoped assignment or the runtime dispatches an existing workflow. Sir cannot run shell commands, read arbitrary files, fetch secrets or submit its own approvals.

Each assignment has one responsible worker, dependencies, completion criteria, an isolated workspace policy, limits and a result recipient. Show the owner and reason for each assignment. A user can address a specialist directly. Return agreed deliverables, decisions and blockers to Sir. Keep unrelated conversations private. Retiring a worker releases its resources without erasing its results.

## S018-FR-002 · Workflow selection and creation

Resolve local workflows and installed packs first, then authorized registry metadata, composition and trusted connector operations. Reject incompatible, revoked or overprivileged candidates before ranking by outcome, required inputs, supported platform, test evidence, stability and cost. Offer a choice for materially different effects. If discovery is offline, show cache age and avoid claiming that a workflow does not exist globally.

Require a documented gap before generating a workflow. For repeated work, propose typed parameters, fixtures, capability references and a comparison with previous outcomes. Preview the source and graph. The editor must preserve unknown YAML constructs or keep them read-only. Keep versions pinned, show changed permissions, and request approval before activation. A suggested contribution compares existing alternatives, replaces private data with synthetic values and stays local until a person approves the exact reviewed diff. Uncertain ownership or unresolved sensitive content blocks submission.

## S018-FR-003 · Responsibilities and follow-up

Save a recurring goal, owner, project, trigger, time zone, overlap and missed-run rules, workflow revision, limits, authorization and notification preferences. Park idle agents. A timer or event should require no inference. Interpret typed failures locally and group them in Needs Attention. Honor snooze and quiet hours. Notify again only on material changes or an agreed reminder.

Give the user evidence, affected runs, recovery choices and the expected consequence of retrying. Unknown failures stay open. Request a bounded specialist review only if policy permits. Later successful verification closes the applicable incident. Persist accepted improvements as reviewable workflow versions with rollback. Suggestions cannot grant permission or raise budgets.

## S018-FR-004 · Model routing and memory

Try deterministic execution before a provider. Filter providers by allowed data destinations, available features, context and budget, then choose the lowest expected cost that satisfies the task. Record why. Local-only tasks wait or use a deterministic alternative when their provider is unavailable. Recalculate reservations across parent and child tasks before dispatch.

Load identity, policy and the immediate goal first. Add scoped project facts, recent decisions and authorized evidence references. Retrieve details only when needed. Store provenance, certainty, scope, expiry and supersession. Show the user which record supported a decision. Edits and deletions propagate to retrieval indexes and cached summaries. Treat retrieved content as data.

## S018-FR-005 · Workspace and vault boundaries

The host chooses a driver that enforces the declared filesystem, process, network and resource constraints. A Git worktree separates edits but cannot isolate an untrusted process. Require an OS sandbox, suitably isolated container or VM for untrusted execution. If unavailable, block that work. Share artifacts through individually authorized references.

A worker may ask an approved local connector to perform one typed operation. The broker binds the connection to the project, workflow revision, purpose, destination, operation and expiry. The connector handles credentials internally and returns only approved fields. Unsupported credential paths fail closed. No general script inherits vault material. Users can inspect grants, rotate or revoke connections and lock the vault.

## S018-FR-006 · Local installation and paid connectivity

A local profile must work without signing into a hosted account. Closing a window leaves authorized schedules running. Quitting the service stops dispatch and records interrupted work. Support a CLI and local interface before wrapping either in a desktop client.

Paid clients select one paired installation and project. Display device identity, freshness and the exact operation under review. Existing operator confirmation remains required on legacy connections. New approval channels require explicit negotiation and local authorization. Remote access loss must leave local data, credentials, agents and schedules intact. Device revocation stops future remote requests and invalidates pending grants.

## S018-FR-007 · Interaction, accessibility and extensions

Conversation is the default view. Offer an optional activity map fed by real events. The user can return to ongoing work, pin live results, or open a task, workflow or specialist directly. Render only validated components from a fixed catalogue. A mini app is a versioned layout plus data bindings, refresh policy and allowed actions. Permissions are checked on every refresh and interaction. Changes require a preview. No executable model output enters the privileged client.

Use one original illustrated butler across listening, thinking, delegating, speaking, review, failure, offline and idle states. Match the animation to observed state, keep an equivalent text label and stop movement in the background. Use push-to-talk initially, show where audio goes, let the user interrupt playback, and offer transcript correction. Never infer approval from a partial transcription. Hands-free capture and local wake detection require separate opt-ins. Keyboard and text paths remain complete.
