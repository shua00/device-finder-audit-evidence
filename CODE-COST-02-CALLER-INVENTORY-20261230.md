# CODE-COST-02 — Legacy Caller Inventory and Test-Migration Design

Date: 2026-12-30  
Status: `BOUNDED_READ_ONLY_INVENTORY_COMPLETE`  
Disposition: no source, test, build, workflow, schema, CI, deployment, or device changes.

## 1. Audit boundary

- Repository under review: Device Finder application repository.
- Reviewed ref: `integration/device-finder-mainline`.
- Reviewed commit: `760615d1740aa4e4aa2b47c68bb42bc2ed28789b`.
- Reviewed tree: `8adb341a7e8c5ef86ff037e01cf13409f797a1a9`.
- Inventory scope: 248 Java/Kotlin files and 18 build/workflow/Manifest configuration files.
- This is a bounded repository text/reference inventory. It does not prove absence of external consumers, generated/reflection consumers outside the scanned scope, or runtime behavior on devices.

## 2. Legacy single-path selector chain

Observed TrackingService chain:

`currentLanNetworkPath()` → `selectLanTransferPath()` → `LanTransferPathSelector`

The legacy helper methods `computeLanBroadcastAddress()` and `enumerateUnrepresentedLanCandidates()` are confined to this chain in the reviewed source inventory.

Important remaining reference: `TrackingServiceApi23PlusNetworkCompatibilityTest` uses reflection to look up `currentLanNetworkPath` and verifies API 23/24/25 compatibility. Therefore the old chain is a deletion candidate, not currently safe to delete.

Recommended migration sequence:
1. Replace the reflection test with assertions against the current snapshot/reconciliation entry point, preserving API-level behavior and required pre-M boundaries.
2. Re-run whole-source, test, build, Manifest, reflection/string-reference and generated-source inventory.
3. Confirm no remaining consumers.
4. Only then propose deleting the old TrackingService chain, Selector class and its chain-exclusive helpers.

Do not confuse this method with the separate `LanTransferSenderWorker.NetworkProvider.currentLanNetworkPath()` default interface method. It is not the TrackingService selector helper and must not be removed by name-based cleanup.

The legacy selector has single-path semantics and is not interchangeable with the current multi-path `LanPathSet`. Do not mechanically redirect it to PathSet.

## 3. LanTransferPathSet wrapper

The wrapper stores a `LanPathSet delegate` and delegates behavior; no independent path-selection algorithm or state was observed.

- No production TrackingService consumer was observed in the reviewed source scope.
- `LanTransferPathSetTest` contains 12 test methods using the wrapper.
- `LanPathReconcileSnapshotTest` contains a `LanTransferPathSet.from(snapshot.pathSet())` assertion for shared-path behavior.

Recommended migration:
1. Move the 12 behavioral tests to `LanPathSet` directly, preserving assertions for immutability, ordering/deduplication, fingerprinting, repeated snapshots and conflicting snapshots as applicable.
2. Replace the wrapper conversion assertion with a direct assertion that the Chat and Transfer projections share `snapshot.pathSet()`.
3. Re-run full caller inventory.
4. Delete the wrapper only after tests pass and no references remain.

This is removal of a redundant adapter, not removal of test coverage.

## 4. Compatibility constructors

Do not treat all legacy constructors alike.

| Constructor family | Observed repository references | Disposition |
|---|---|---|
| Discovery legacy `Network/local address/broadcast` constructor | Definition observed; no direct in-repository caller observed | Candidate only; external consumer status unknown |
| Discovery `LanNetworkPath` without Owner | Used by `LanNetworkPathTest` | Retain pending test-mode/API decision |
| Discovery full Path + Owner + Dispatcher | Used by TrackingService production path | Keep |
| TCP Listener fixed-String-secret constructor | Used by tests | Retain until tests migrate and weak-secret rejection coverage is preserved |
| TCP Listener PeerSecretProvider + Owner constructor | Used by TrackingService production path | Keep |
| Pairing Host without Owner | Used by pairing tests | Retain pending test-mode/API decision |
| Pairing Host with Owner | Used by TrackingService production path | Keep |

No repository-local production caller is not proof that no external caller exists. Before changing visibility or deleting any constructor, decide whether standalone no-Owner protocol tests are intentional supported seams and inventory external/API compatibility requirements.

## 5. IPv4 contract-test matrix before consolidation

Shared helper candidate: `LanTransferIpv4Subnet.directedBroadcast()`, `contains()`, and `overlaps()`.

Preserve caller-specific admission semantics:
- Android-backed Network Path may validly carry /31 or /32 and therefore have no directed broadcast.
- Local-interface candidate requires a valid directed broadcast; /31 and /32 candidates are rejected.
- Prefix /0 and /33 are rejected at the caller boundary.

Required test matrix:

| Area | Required cases |
|---|---|
| Directed broadcast | /1, /10, /20, /24, /30 |
| No directed broadcast | /31, /32 |
| Invalid prefix | /0, /33 |
| CIDR overlap | identical, nested/parent-child, disjoint |
| Non-octet prefixes | /1, /10, /20, /30 |
| Unsigned octet boundaries | 0.x, 127.x, 128.x, 255.x boundary behavior |
| Address containment | inside/outside, /31, /32 |

Existing tests cover /10, /20, /24, /31, /32 and invalid /0,/33, but systematic /1,/30, unsigned-octet, non-octet and overlap boundary coverage remains incomplete.

After tests establish the contract, consolidate Snapshot, Validator and PathSet calculations onto the shared utility. Remove the TrackingService broadcast helper with the obsolete selector chain rather than migrating it independently.

## 6. Cost, risk, sensing and energy

| Candidate | Benefit | Cost/risk |
|---|---|---|
| Remove old selector chain | Remove obsolete single-path implementation and duplicate broadcast calculation | Reflection/API compatibility test migration and complete caller recheck |
| Remove PathSet wrapper | Remove zero-value adapter | Migrate 12 tests plus shared-snapshot assertion |
| Constructor cleanup | Reduce compatibility surface | External consumers and standalone test seams not fully established |
| IPv4 consolidation | Reduce duplicate algorithms and drift | Contract tests must preserve distinct Path/candidate semantics |

Sensing/energy assessment:
- Removing a truly unreachable selector chain and migrating tests should not add event sources or runtime work.
- IPv4 arithmetic consolidation should not add scans, timers, network traffic, listeners, sockets, workers or multicast locks.
- Do not combine this cleanup with changes to Discovery Beacon cadence, receive timeout, TCP/Pairing pools or ResourceOwner lifetime.
- No CPU, wakeup, battery or idle-power measurements were taken. No near-zero-energy claim is supported.

## 7. Recommended next execution order (not authorization)

1. Test-only migration for `LanTransferPathSet`, then delete wrapper in a separately reviewable change.
2. Migrate API compatibility test away from reflected old selector, re-inventory, then propose selector-chain deletion.
3. Add IPv4 contract tests, then consolidate calculations in a separate batch.
4. Decide constructor compatibility separately; do not bundle it with the above.

Each implementation batch requires explicit authorization, Integration-only changes, full required CI to terminal state, and regression review. Production runtime remains frozen; no Integration-to-Production promotion is implied.

## 8. Closeout

`CODE-COST-02 = BOUNDED_READ_ONLY_INVENTORY_COMPLETE`.

No source/test/build/workflow/schema changes; no CI triggered; no PR/merge/cherry-pick; no APK install, deployment, service operation or device test. Deletion candidates remain proposals only.
