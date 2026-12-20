# S018 · Operational requirements

These are proposed release gates. Capture actual measurements for the candidate version on each supported platform. A successful build alone does not establish a pass.

| ID | Gate | Required evidence |
| --- | --- | --- |
| S018-NF-001 | Local ownership | A clean profile installs, starts and runs deterministic work offline without a hosted account. Closing the window and explicitly stopping the service produce different, documented outcomes. Compare the upgraded profile to the legacy fixtures. |
| S018-NF-002 | Isolation and control | Synthetic cross-project references, revoked capabilities, budget exhaustion and an unavailable driver all block new effects. A user can pause dispatch, lock the vault and revoke a device. In-flight effects are reconciled. Record actual OS boundaries and residual trust. |
| S018-NF-003 | Privacy | Record what leaves the machine for each provider, hosted service and notification channel, its retention, deletion behavior and user controls. Test export and deletion with synthetic data. Changing memory invalidates derived indexes. Review diagnostic and crash-report defaults. |
| S018-NF-004 | Responsiveness and efficiency | Compare identical baseline and candidate workloads. Record hardware, cold and warm starts, idle CPU, memory, storage growth, battery impact where supported, network requests and model counts. Capture median and p95 speech-to-feedback and first-result latency with sample counts. Investigate regressions against agreed budgets before release. |
| S018-NF-005 | Accessible interaction | Target [WCAG 2.2 AA](https://www.w3.org/TR/WCAG22/). Test text and keyboard alternatives, screen reader feedback, focus restoration, permission prompts, zoom, touch targets, theme contrast and reduced motion. Check web views at 320, 375, 390, 768, 1024, 1440, 1920 and ultrawide CSS widths. Stop invisible motion. Keep real microphone state visible. |
| S018-NF-006 | Distributable builds | Record install, update, rollback and removal on macOS, Windows, Linux, headless hosts and physical iOS and Android devices as applicable. Verify signed build provenance, current store obligations and native audio interruptions separately. Preserve local-only functionality through subscription changes. |
| S018-NF-007 | Observability | Record owner, revision, execution placement, attempts, timestamps, state, provider choice, grant decisions and sanitized evidence references. Keep progress distinct from final outcomes. Report unmeasured spend separately from known zero. Record baseline and comparison methodology for estimated savings. |

## Accounting rules

Count a logical run once across retries. A run counts as zero inference only when the full execution path, including every attempt and child run, is observed with no model requests. Report the fraction over all completed logical runs alongside the unknown fraction, with both counts and the observation window. For an empty window show “no runs.” User speech or later interpretation has its own request IDs and contributes to the total interaction cost.

Sum provider receipts once per distinct request in a common currency and price period. Do not add a child's fees twice when rolling them up to a parent. Report outstanding reservations and unknown prices separately. Compare against a measured baseline for equivalent work before estimating savings.

## Evidence discipline

Use separate disposable profiles and synthetic integrations. Preserve redacted command output, projected and observed charges, trace IDs, screenshots and failure evidence in approved private storage. A result from a fake provider exercises routing and control flow only. Live providers require a separate approved budget. Document unavailable devices, permissions or credentials as blocked cases. Never publish private captures with a public specification.
