# S018 · Migration and recovery

## Rollout

1. **Freeze fixtures.** Capture versions and synthetic examples of layered configuration, YAML with comments, pack methods, schedules, history and pending approvals. Record discovery, previews, command exit codes and request states with the current release. Exercise the same fixtures against the candidate. Keep private user data out of fixtures.
2. **Add read-only views.** Start with additive stores and an import preview. Existing profiles, configuration, local approvals, relay shares and workflow files remain authoritative. Import historical records once using stable source identities. A corrupt file must remain intact for diagnosis. Never import pending approval as consent.
3. **Pilot local routines.** Start with explicitly registered, pinned, input-free built-in project checks. A tick may run only the reviewed definition. Do not reinterpret existing cron schedules or opt arbitrary shell workflows into unattended execution. Refuse an unavailable storage driver before mutation.
4. **Cut over one owner.** Pause new work for the selected responsibility, drain or reconcile in-flight attempts, record a checkpoint, confirm no duplicate trigger, then enable the new dispatcher. Preserve old IDs or maintain a durable mapping. Repeat import to prove idempotency. Verify the same installed definitions, approvals and entitlement behavior before broadening access.
5. **Negotiate remote features separately.** Older peers retain their existing contract and reject unsupported requests. Trial a synthetic subscriber and a local-only user. Keep remote enablement independent of local migrations.
6. **Reverse safely.** Stop new claims, reconcile incomplete effects, preserve new receipts, then restore the previous owner from a verified checkpoint. Disable incompatible clients before reverting a protocol. Never replay a queue blindly or overwrite newer user data. If a newer store cannot be read, stop and retain it for recovery.

## Cases to test

| Case | Expected behavior | Scenario |
| --- | --- | --- |
| Two schedulers wake for one occurrence, or daylight saving time repeats a wall-clock label | Use a unique UTC occurrence and explicit repeat policy. On spring-forward or sleep, default to skipping missed effects unless bounded catch-up was configured. | AS-001, AS-013 |
| A workflow, dependency, grant or target changes between preview and dispatch | Invalidate the plan and require review. Keep previous history. | AS-004, AS-010 |
| A worker loses its lease after a remote write | Reconcile against the original operation ID. Block unknown outcomes. A superseded worker cannot finalize the replacement attempt. | AS-002, AS-013 |
| A connection is revoked or a subscription lapses mid-request | Deny future hosted access and new remote claims. Show uncertain in-flight effects until reconciled. Preserve local-only work. | AS-006–008 |
| No matching model, broker or sandbox is available | Show the missing capability and preserve the task. Do not widen access or change data destination. | AS-003, AS-006, AS-009 |
| Private and public workflows have similar names | Display provenance, revision and differences. Do not substitute by name. Hold any submission with unresolved rights. | AS-004–005 |
| Audio interruption, stale notification or missing stream sequence | Stop playback or recording as appropriate. Restore an authorized snapshot before action. Never approve from a partial transcript. | AS-007, AS-011 |
| Concurrent direct agent message and coordinator edit | Compare task revision, reconcile changes and show the current owner. Do not merge unrelated threads. | AS-012 |
| An imported app references unavailable data or an unsupported component | Show a safe unavailable state. Keep source intact and refuse privileged rendering or unapproved data access. | AS-014 |
