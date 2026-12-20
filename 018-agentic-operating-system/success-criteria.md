# S018 · Release decisions

Use **proposed**, **implemented**, **verified**, **reviewed**, **blocked** and **released** separately for each scope and candidate revision. This specification is a proposal. Nothing here declares that the entire operating system ships with any particular PR.

## Delivery sequence

| Milestone | Decisive evidence | Contract | Scenarios |
| --- | --- | --- | --- |
| Local foundation | Preserve YAML, packs, review gates, local CLI behavior and deterministic execution. Prove failure grouping, restart recovery and resource limits. | IF-001, IF-002 | AS-001, AS-002, AS-009, AS-010, AS-013, AS-015 |
| Delegation and trust | Verify isolation, one owner per assignment, scoped handoffs, vault boundaries, registry decisions and paid provider limits. | IF-001, IF-003 | AS-003, AS-004, AS-005, AS-006, AS-012, AS-015 |
| Interactive clients | Verify a continuous conversation, accessible voice and text, direct agent access and live views bound to authorized data. | IF-001, IF-003, IF-004 | AS-011, AS-012, AS-014 |
| Hosted connectivity | Verify pairing, revocation, offline behavior, entitlement changes, real-device continuity and unchanged local control. | IF-004 | AS-007, AS-008, AS-009, AS-011 |

## Exit criteria

- For each row, all mapped [scenarios](acceptance-scenarios.md) and applicable [operational gates](non-functional-requirements.md) must pass against the same candidate or an explicitly verified compatible combination.
- Record independent review, disposition of findings, migration rehearsal and recovery evidence. Keep untested surfaces labeled. An unavailable signer or device blocks that distribution claim.
- Match public copy, screenshots, downloads and subscription descriptions to demonstrated capabilities. Label examples and previews. Keep local operation independent from hosted billing.
- The full system requires every row. A narrower change may ship independently when its own guarantees hold, its dependencies are satisfied and unverified paths remain disabled. Release approval is separate.
