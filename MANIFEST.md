# Evidence Manifest — L3 Batch 01: Android LAN Network-Path Foundation

## Package identity and review boundary

- Audit batch: `L3-B01`
- Package role: a bounded collection of implementation excerpts, tests, and review questions for independent technical assessment.
- This manifest intentionally omits the originating repository name, repository URL, branch, commit identifier, and upstream blob identifiers.
- Reviewers should treat the files in this package as the complete evidence supplied for this batch. Do not attempt to identify, locate, or access any external source repository.
- The package does not claim that these files represent a complete application or complete call graph.

## Included evidence

| Evidence path | Evidence type | Line count / note |
|---|---|---:|
| `01-network-path/source/NetworkSnapshotProvider.java` | Implementation source | 353 |
| `01-network-path/source/LanNetworkPath.java` | Implementation source | 148 |
| `01-network-path/source/LanPathReconcileSnapshot.java` | Implementation source | 205 |
| `01-network-path/source/LanPathSet.java` | Implementation source | 141 |
| `01-network-path/source/LanPathValidator.java` | Implementation source | 42 |
| `01-network-path/source/LanPathLifecycle.java` | Implementation source | 139 |
| `01-network-path/source/LanPathGenerationRegistry.java` | Implementation source | 95 |
| `01-network-path/source/LanPathIdentity.java` | Implementation source | 60 |
| `01-network-path/source/LanChatListenerPathPlan.java` | Implementation source | 104 |
| `01-network-path/source/LanNetworkEventFilter.java` | Implementation source | 140 |
| `01-network-path/source/LanHotspotInterfaceRegistry.java` | Implementation source | 31 |
| `01-network-path/tests/NetworkSnapshotProviderTest.java` | Unit test | 171 |
| `01-network-path/tests/LanPathReconcileSnapshotTest.java` | Unit test | 271 |
| `01-network-path/tests/LanPathLifecycleTest.java` | Unit test | 136 |
| `01-network-path/tests/LanNetworkEventFilterTest.java` | Unit test | 310 |
| `01-network-path/tests/LanHotspotInterfaceRegistryTest.java` | Unit test | 43 |
| `01-network-path/tests/LanPathCandidateAdmissionTest.java` | Unit test | 40 |
| `01-network-path/source/TrackingService.network-path-excerpts.txt` | Selected implementation excerpts | 925 excerpt lines; original file 12,958 lines |

## Excerpt boundaries

`TrackingService.network-path-excerpts.txt` contains only these original line ranges: 1170–1205, 1765–1800, 2880–3055, 3150–3180, 3260–3455, 5280–5355, 5350–5410, 12670–12700, and 12700–12958. It is not a complete source file; original line numbers are prefixed to excerpt lines.

## What this batch can and cannot prove

This batch supports review of network snapshot capture, LAN path enumeration/selection, validation, lifecycle/generation, listener path-plan projection, hotspot-interface registry, and the included unit tests. It does **not** by itself prove:

- actual Android Socket routing or return-path symmetry;
- hotspot host/client bidirectional discovery and connection closure;
- message ACK/Inbox/Outbox continuity across path changes;
- OEM-specific hotspot interface exposure or background behavior;
- real-device acceptance or near-zero-energy behavior.

## Open questions for reviewers

1. Does `LanPathSet.select()` handle multiple unrepresented interfaces correctly in STA+AP, VPN, and mobile coexistence?
2. Are hotspot/tethering broadcasts only best-effort triggers, and what recovers missed events or interface churn?
3. If a local-interface candidate is admitted as a primary path, what concrete routing guarantee exists beyond local-address binding?
4. Which later call sites actually consume each path kind, and do send/receive/ACK paths preserve the same network ownership?

## Evidence-handling note

The package is intentionally self-contained at the review boundary. Any conclusion that requires information not present in these files must be labeled as an unverified assumption or an evidence gap, not filled by searching for an external repository.

## Final closeout supplement (2026-12-30)

The bounded review phase has a final report at `L3-B01-FINAL-CLOSEOUT-20261230.md`.

The final report includes the E1–E5 source-review dispositions, nine-scenario evidence matrix, confirmed ACK Receipt authority mismatch, Fingerprint/Snapshot concurrency gap, Discovery periodic resource-cost observation, and explicit device/energy evidence limits.

This is a **review supplement**, not a claim that the original bounded source package contains a complete application call graph. The final report preserves the distinction between observed source facts, test evidence, plausible race models, and unverified device assumptions. No near-zero-energy or physical-device acceptance claim is made.

## Code-Cost closeout supplement (2026-12-30)

The bounded LAN Path architecture/code-cost review is recorded in `CODE-COST-01-CLOSEOUT-20261230.md`. It distinguishes retained authority boundaries, deletion candidates, IPv4 semantic consolidation, compatibility adapters, per-Path resource multiplicity, and the absence of energy measurements. It records no code or CI change.

## Code-Cost-02 caller inventory supplement (2026-12-30)

The bounded caller inventory and test-migration design is recorded in `CODE-COST-02-CALLER-INVENTORY-20261230.md`. It records the reflection-test dependency on the legacy selector helper, the wrapper's test-only usage in the reviewed scope, constructor compatibility distinctions, and the IPv4 contract-test matrix required before consolidation.

This is a read-only inventory and proposal. It does not authorize deletion, refactoring, test migration, or production runtime changes. No CI, device, deployment, or installation action was performed.
