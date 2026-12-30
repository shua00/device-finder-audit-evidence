# L3-B01 Final Closeout Report — Android LAN Path Authority and Chat/Transfer Consistency

- Audit batch: `L3-B01`
- Report status: **Review phase closed with explicit residual findings**
- Report date: 2026-12-30
- Evidence posture: bounded source review and test inspection; not a full-repository formal verification, CI run, or device acceptance.
- This de-linked evidence repository intentionally does not identify the originating source repository, branch, upstream commit, or upstream blob identifiers.

## 1. Executive disposition

The shared LAN PathSet/Lifecycle architecture is established across the principal Chat Listener and Transfer resource-refresh paths. The available evidence does not justify describing every path-decision surface as fully unified: legacy Wi-Fi selection and the independent Fingerprint Guard remain, and a direct race-free ordering proof between the guard and Path Plan publication is missing.

The review found one **confirmed contract inconsistency**: an ACK admitted through a captured ingress Receipt can persist message-level ACK state after its Listener has retired, while the ACK processing path also clears Peer-level discovery/backoff state. That side effect exceeds the Receipt's stated narrow authority. It is not evidence that a retired Lease or RouteBinding is revived, nor proof of a user-visible wrong-route delivery.

The review phase is closed because the findings, evidence limits, and follow-up acceptance criteria are now explicit. Engineering closure is not claimed for the Receipt issue, Fingerprint/Snapshot concurrency gap, or real-device scenario gaps.

## 2. Scope and method

The review covered:
- First-principles reviews 01–04: snapshot capture/commit ordering, multi-interface candidate admission, Generation Registry capacity, and path-authority consistency.
- E1–E3: Transfer selector, resource refresh/Owner lifecycle, and production/test references in the app Java/Kotlin source scope.
- E4: Fingerprint Guard callers, cache write/reset points, NetworkCallback reconciliation, and relevant test intent.
- E5: Chat send/fallback, Listener/Lease, receive/ACK Receipt and Peer discovery/backoff effects.
- Selected Manifest/build/configuration and static contract-test references.
- Nine representative topology and lifecycle scenarios.

The source inspection was bounded to the reviewed application source and tests plus selected configuration/static-contract files. It was not a byte-for-byte scan of every repository file, all languages, reflection/configuration entry points, or runtime behavior. Search-index zero-result responses were not treated as proof of no caller. Where full global call-site certainty was unavailable, the report says so.

No code, tests, workflow, branch, CI, deployment, APK, service, or device was changed or operated during this review.

## 3. Findings by evidence request

### E1 — Legacy Transfer selector

- `LanTransferPathSelector` is a single-path compatibility selector. It consumes one preferred Android Network Path and local candidates; it does not itself enumerate Android Networks or capture a system snapshot.
- The observed production chain is `selectLanTransferPath()` → `currentLanNetworkPath()`. Within the reviewed app Java/Kotlin production source, no active caller of `currentLanNetworkPath()` was found; test reflection/compatibility coverage remains.
- `selectWifiLanNetwork()` is different: it still has production compatibility uses, including fingerprint calculation and legacy Listener/broadcast-related paths. It must not be classified as wholly dead code.
- `LanTransferPathSet` was not found to have an active production consumer in the reviewed source scope; `LanPathSet` remains the shared production path-set abstraction.

**Disposition:** the old Transfer selector chain and wrapper are compatibility-cleanup candidates, not approved deletions. The reviewed scope does not prove absence of reflective or out-of-scope consumers.

### E2 — Transfer resource refresh and ownership

- The same Snapshot `pathSet()` is fanned out to Pairing Host, Discovery, and TCP Listener resource refresh.
- These consumers receive the shared path set rather than independently invoking the legacy Transfer selector.
- Resources are associated with `LanPathIdentity` and Lifecycle path versions. Resource Owner revocation is distinct from logical Path retirement.
- Refresh revokes/detaches the old owner before resource close, with close work outside the relevant gate/map critical section; replacement publication and start/bind follow validation and gate-controlled publication.
- Lifecycle Generation is not incremented merely because snapshot contents change if the same Path identity remains.
- Unit tests cover lifecycle versioning, independent Owner revocation, and partial start/close cases. They do not by themselves constitute a complete proof of every socket bind/exception/refresh interleaving.

**Disposition:** shared resource authority is evidenced; complete concurrent resource-lifecycle correctness remains a test obligation.

### E3 — Call-site and compatibility inventory

- `LanPathReconcileSnapshot`, `LanPathSet`, and `LanPathLifecycle` retain distinct roles and should not be collapsed into one abstraction.
- `LanPathSet` is consumed by the principal Chat/Transfer lifecycle paths.
- The old `currentLanNetworkPath()` → `selectLanTransferPath()` chain has no observed production caller in the reviewed app source scope.
- `selectWifiLanNetwork()` remains used by fingerprint and compatibility code.
- The `LanTransferPathSet` wrapper has no observed active production consumer in the reviewed source scope; references remain in tests/compatibility coverage.

**Disposition:** mark the unused-looking selector/wrapper as cleanup candidates only. Do not delete until public/reflective and out-of-scope references are checked in the exact future change set.

### E4 — Fingerprint Guard and Snapshot publication

- `hasUsableWifiLanPath()` has five observed TrackingService call sites spanning send/retry eligibility, peer discovery/HELLO and Listener-related decisions.
- When a Listener Path Plan exists, the guard checks the current bound primary path. In the no-plan compatibility path, API 23+ independently enumerates Wi-Fi Networks/LinkProperties and compares a freshly built Fingerprint with the cached value.
- On mismatch it requests Path Reconcile and rejects the current check; it does not itself publish a new Path Plan.
- `refreshWifiLanTransport()` captures/reconciles a Snapshot before updating the Fingerprint cache and handling Listener restart. NetworkCallbacks request reconciliation rather than directly writing the Fingerprint.
- Fingerprint state has several write/reset sites: initial startup, guard lazy initialization, Listener restart, refresh completion, and callback registration reset.
- Relevant tests cover fingerprint behavior and callback/reconciliation ordering, but the reviewed tests do not directly prove all interleavings between a stale guard read, Snapshot publication, Listener rebind, and send eligibility.

**Disposition:** parallel observation surfaces are confirmed; a stale-state race is plausible but not demonstrated as an actual incorrect send/receive. Do not remove the guard based on this review alone. Add deterministic barriers for (1) stale Fingerprint while reconcile is pending, (2) Snapshot publication before Listener bind, (3) guard rejection during reconcile, and (4) Listener restart/Fingerprint write ordering.

### E5 — Chat send, fallback, Listener, receive and ACK Receipt

- Fixed-target dispatch is guarded by current Path/Listener/Socket/Generation/Lease and RouteBinding state at the final send boundary.
- Path A failure reaches the production failure-handling path and then evaluates a verified Path B; direct invocation of a fallback helper is not equivalent evidence.
- Receive-side ACK processing uses a captured ingress Receipt so message-level persistence can safely complete after asynchronous handoff, without reviving the old Listener Lease or RouteBinding.
- **Confirmed contract inconsistency:** the Receipt's stated narrow authority is message-level ACK persistence, but the admitted ACK processing path can also remove the Peer from the probe-time map and call `LanPeerDiscoveryBackoff.recordVerified(senderId)`, clearing Peer-level backoff/reservation state. This can alter discovery scheduling after the originating Listener has retired.
- The reviewed tests demonstrate delayed ACK persistence and fallback/Lease behavior, but do not assert that a retired Receipt leaves Peer-level probe/backoff/reservation state unchanged.

**Disposition:** confirmed authority-boundary mismatch; actual wrong-route delivery or Lease resurrection is not established. The preferred correction is to separate message-level Receipt completion from current-Peer/current-Path discovery-state mutation. Add a regression asserting that a stale/retired Receipt may persist the admitted ACK but cannot clear or renew Peer-level discovery/backoff state unless a separately validated current ingress authorizes it.

## 4. Nine-scenario evidence matrix

| Scenario | Review result | Evidence grade / remaining limit |
|---|---|---|
| Single Wi-Fi | Shared Path/Listener model is coherent | Structural/unit coverage; not device acceptance |
| Active Wi-Fi switch | Callback coalescing and generation/lifecycle behavior have tests | No complete OEM Service/device closure |
| Multiple non-default Wi-Fi Networks | Candidate admission and ambiguity fail-closed behavior are visible | Structural coverage; no broad physical multi-Network proof |
| STA + AP, same/different subnet | Candidate and path structures cover parts of the model | No real hotspot bidirectional closure |
| Wi-Fi + VPN | Logical Network and LAN Path distinctions are visible | No complete default-VPN end-to-end device proof |
| Local-only/AP-only candidate | Admission and local candidate behavior are tested structurally | Socket binding/reachability/return path not proven on device |
| Path A → Path B | Production dispatch failure route and verified fallback have integration coverage | Loopback/test evidence is not physical LAN evidence |
| Generation/Lease revoke during send | Gate and Receipt race behavior have targeted tests | Does not close the Peer-level Receipt side effect |
| Fingerprint vs Snapshot ordering | Multiple observation/write sites identified | Deterministic interleaving test missing |

“Structural” or “integration” coverage must not be promoted to real-device acceptance. OEM STA/AP, VPN, roaming, and multi-interface behavior remain device-level acceptance items.

## 5. Resource efficiency and sensing principles

The main path observation/reconciliation model is event-driven through NetworkCallbacks and explicit reconciliation requests. This review did not identify a reason to introduce polling or a second transport/route manager.

A concrete recurring cost remains in Transfer Discovery while its resource is active:
- a Beacon is scheduled every 15 seconds;
- the UDP receive socket uses a 1-second timeout, so the receive loop periodically wakes to re-check its schedule even when no packet arrives;
- the resource is lifecycle/Owner managed, but an active instance still incurs those wakeups and periodic network traffic.

The cost can scale with the number of active Discovery resources. No CPU, wakeup, battery, or idle-power measurement was performed. Therefore **near-zero idle energy is not demonstrated**. Future optimization should first measure active instance count, timeout wakeups and Beacon traffic, then consider event-driven socket wake/close or shared scheduling only if the resource lifetime and multi-Path semantics remain correct. Do not add a second periodic scheduler.

## 6. Confirmed findings, risks, and unknowns

### Confirmed
1. Shared PathSet/Lifecycle is used by principal Chat Listener and Transfer resource-refresh paths.
2. The old single-path Transfer selector chain has no observed production caller in the reviewed app source scope.
3. The Transfer PathSet wrapper has no observed active production consumer in the reviewed source scope.
4. Fingerprint Guard remains a separate observation/eligibility surface in the no-plan compatibility path.
5. The ACK Receipt processing path can mutate Peer-level discovery/backoff state beyond its stated message-level persistence authority.
6. Active Transfer Discovery has periodic Beacon and receive-timeout wakeups.

### Plausible but unproven
1. Fingerprint/Snapshot/Listener publication interleaving may produce a transient eligibility mismatch.
2. Multiple simultaneous Discovery resources may multiply periodic wakeup/network costs.
3. Compatibility selectors may still be reached through out-of-scope/reflection/configuration references.

### Not established
1. A wrong-path delivery caused by the Fingerprint Guard.
2. Revival of a retired Lease or RouteBinding by a stale ACK Receipt.
3. Real-device STA/AP, VPN, roaming, AP-only, or multi-interface end-to-end acceptance.
4. Near-zero idle energy.
5. Complete global absence of every legacy selector reference.

## 7. Required follow-up acceptance criteria

**R1 — ACK Receipt authority boundary**
- Add a deterministic retired-Listener Receipt test.
- Assert admitted message-level ACK persistence still completes.
- Assert stale Receipt does not clear Peer probe timestamps, discovery backoff, or reservations.
- If a current ingress is allowed to update Peer-level state, prove it with exact current Path/Lease/Generation authorization.
- Exercise duplicate/replayed ACK and concurrent current-ingress cases.

**R2 — Fingerprint/Snapshot concurrency**
- Add controlled barriers for stale Fingerprint, Snapshot publication, Listener bind/restart, and send eligibility.
- Assert no stale observation can authorize dispatch and no harmless transient mismatch permanently suppresses recovery.
- Preserve event-driven behavior; no polling workaround.

**R3 — Resource lifetime and energy proxy**
- Test Discovery Owner close/revoke, partial start failure, refresh replacement, and multiple active Paths.
- Record Beacon count and receive-loop wakeup count over a defined idle interval in a deterministic harness.
- Do not claim battery savings without device measurement.

**R4 — Device acceptance**
- Cover STA/AP same and different subnet, Wi-Fi+VPN, AP-only/local-only, active Wi-Fi switch/roaming, and Path A→B on target OEM devices.
- Record exact installed APK identity, topology, Peer×Path/Listener/Lease events, ACK and message result.
- Distinguish AVD/loopback from physical LAN evidence.

## 8. Final status

**L3-B01 review phase: CLOSED WITH LIMITATIONS.**

This closes the bounded audit/reporting phase, not the engineering findings:
- R1 Receipt authority mismatch: OPEN, confirmed.
- R2 Fingerprint/Snapshot deterministic race test: OPEN.
- R3 Discovery idle-cost measurement/proxy: OPEN.
- R4 OEM/physical-network acceptance: OPEN.

No runtime change, test change, workflow change, merge, production promotion, deployment, APK installation, service restart, or device operation is authorized or implied by this report. Production runtime remains outside this audit's change scope.

## 9. Evidence package cross-reference

- `FIRST-PRINCIPLES-REVIEW-01-SNAPSHOT-ORDERING.md`
- `FIRST-PRINCIPLES-REVIEW-02-MULTI-INTERFACE-ADMISSION.md`
- `FIRST-PRINCIPLES-REVIEW-03-GENERATION-CAPACITY.md`
- `FIRST-PRINCIPLES-REVIEW-04-PATH-AUTHORITY-CONSISTENCY.md`
- `EVIDENCE-REQUEST-04-PATH-AUTHORITY-CLOSURE.md`
- `SECOND-ROUND-L3-B01-CROSS-MODEL-MATRIX.md`
- `SECOND-ROUND-L3-B01-REPORT-LEDGER.md`
