# Code-Cost Closeout — LAN Path Architecture and Transfer Compatibility

- Review batch: **CODE-COST-01**
- Date: 2026-12-30
- Disposition: **BOUNDED REVIEW CLOSED — CLEANUP CANDIDATES IDENTIFIED, NO CODE REMOVED**
- Evidence class: targeted production-source and test inspection on the same Integration source snapshot used by the preceding L3-B01 review.
- This de-linked report does not identify the originating source repository, branch, upstream commit, blob IDs, or source paths.

## 1. Executive result

The shared LAN Path architecture is not materially over-abstracted merely because it contains several small classes. The main objects have distinct authority boundaries:

- a complete system observation and its preferred-Wi-Fi/fingerprint metadata;
- an immutable, transport-neutral collection of independently observed LAN paths;
- logical path identity, service epoch, and per-path generation;
- lifecycle publication/reconciliation;
- resource-specific revocation ownership.

Collapsing these objects would save some declarations but would re-couple Android observation, candidate normalization, logical identity and resource lifetime. The likely regression risk exceeds the demonstrated maintenance saving. **Retain the core architecture.**

There are, however, two bounded cleanup opportunities:

1. The legacy single-path selector chain is disconnected from the active multi-path path-plan flow within the reviewed application source scope. Its private helpers and compatibility selector are deletion candidates after one final whole-scope caller check.
2. A thin Transfer-specific wrapper around the common PathSet has no observed active production consumer in the reviewed app Java/Kotlin source scope. Its tests should first be moved to the common abstraction; then the wrapper can be removed if compatibility inventory is clean.

The clearest duplicated algorithm is IPv4 CIDR/broadcast handling. Four implementations or copies are visible across the Snapshot, Validator, legacy TrackingService selector and IPv4 utility. Their input validation and /31-/32 behavior differ. Consolidation is worthwhile, but must preserve the semantic distinction between an Android path (which may validly have no directed broadcast) and a local-interface candidate (which requires one).

A separate resource-cost observation is important: active Transfer paths can each own a Discovery receive thread, TCP accept thread and Pairing accept thread. TCP and Pairing worker pools each have two core workers created on demand and do not enable core-thread timeout; once used, those workers can remain until their path resource is closed. This is bounded and lifecycle-managed, but multi-path use multiplies thread/resource count. Discovery additionally wakes on a one-second socket timeout and schedules a Beacon every 15 seconds while active. No CPU, wakeup, battery or idle-power measurement was performed.

No runtime, test, workflow, build, schema, branch, CI, deployment or device change was made.

## 2. Review boundary and method

The review used the same source snapshot as the preceding L3-B01 closeout, so the two reviews are directly comparable. It targeted:
- Snapshot, PathSet, Validator and Lifecycle/Generation/Owner abstractions;
- the legacy single-path selector chain and its TrackingService call sites;
- IPv4 containment, overlap and directed-broadcast calculations;
- Transfer Discovery, TCP Listener, Pairing Host/Transport and Sender Service/Worker;
- the related unit/Robolectric tests and resource-lifecycle tests.

This is a bounded application-source review, not a full-repository proof over every language, reflection entry point, external SDK consumer, generated source or runtime path. “No active caller observed” is deliberately limited to the reviewed app Java/Kotlin production scope. Public/package-visible compatibility entry points require a final API/call-site inventory before deletion.

## 3. Abstractions: retain or merge?

| Component responsibility | Cost assessment | Disposition |
|---|---|---|
| Complete Android Network/local-interface observation | Encapsulates one coherent capture and avoids independent system reads by downstream consumers | **KEEP** |
| Immutable PathSet selection/normalization | Dedupes candidates, rejects conflicting identities, handles overlap/ambiguity and provides a stable immutable view | **KEEP** |
| Path validation | Central semantic admission rules differ for Android-backed and local-interface paths | **KEEP**, but reuse the common IPv4 primitive |
| Path identity | Separates stable logical attachment identity from changing address/prefix/broadcast snapshot | **KEEP** |
| Path version / service epoch | Prevents stale work from a retired path incarnation being accepted as current | **KEEP** |
| Generation registry | Allocates and checks generations; tombstones are bounded per Service Epoch | **KEEP**; capacity is a known bound, not a reason to merge it |
| Path lifecycle | Single complete-plan publication/reconciliation authority; no Network enumeration, sockets, threads, timers or probes | **KEEP** |
| Resource Owner | Separates logical Path validity from revocation of an individual Listener/Discovery/Host resource | **KEEP** |

The objects are small but not interchangeable. In particular:
- Snapshot is an observation boundary, not the PathSet itself.
- PathSet is a normalized candidate set, not a generation authority.
- Identity does not include dynamic address/prefix/broadcast values.
- Generation distinguishes successive incarnations of one logical attachment.
- Resource Owner revokes a concrete resource without redefining the Path's logical identity.

Combining these layers would make fewer files but increase cross-component coupling and make race/ownership tests harder to isolate. No merge is recommended.

## 4. Cleanup candidate A — legacy single-path selector chain

The reviewed TrackingService shows:
- `currentLanNetworkPath()` has only its definition and no observed production caller.
- `selectLanTransferPath()` is called only by that private method.
- `computeLanBroadcastAddress()` is used only by the legacy selector.
- `enumerateUnrepresentedLanCandidates()` is used only by that legacy selector.
- `LanTransferPathSelector` is used by that chain and its dedicated tests.
- The old selector's “one preferred Wi-Fi path or exactly one local candidate” semantics are superseded by the complete multi-path Snapshot/PathSet flow.

**Important exclusions — do not remove as collateral:**
- `selectWifiLanNetwork()` remains active in the fingerprint path, path-less legacy broadcast selection and non-Chat UDP socket binding.
- `isConfirmedLocalLanPathUnavailable()` remains used by multiple Transfer failure/teardown paths.
- `captureLanPathReconcileSnapshot()` and `currentLanPathSet()` remain active; the latter has two observed production callers.
- The current PathSet/Lifecycle path must remain the source of truth.

**Disposition:** candidate for a narrowly scoped deletion of the unused private selector chain and the selector class/test, only after a final whole app Java/Kotlin and build/reflection inventory. Do not remove `selectWifiLanNetwork()`, the active Snapshot path, or the still-used failure classifier.

## 5. Cleanup candidate B — Transfer-specific PathSet wrapper

The Transfer wrapper delegates directly to the common immutable PathSet; it owns no separate list, topology algorithm or resource state. No active production consumer was observed in the reviewed app Java/Kotlin source scope. Its current tests nevertheless exercise substantial common PathSet behavior through the wrapper, and a Snapshot integration test checks that the wrapper exposes the exact same immutable list.

**Disposition:**
1. Move the wrapper-mediated behavior tests to a direct common PathSet test suite.
2. Keep the Snapshot integration assertion at the shared-list boundary, without requiring a Transfer wrapper.
3. Search all source sets, test fixtures, reflection, build scripts and public/package consumers.
4. Only then delete the wrapper and its obsolete compatibility test surface.

Do not delete the tests merely because the wrapper is redundant.

## 6. IPv4 calculation duplication — consolidate by contract, not by text similarity

The reviewed implementation contains:
- Snapshot-local directed-broadcast arithmetic: accepts valid prefixes through /32 and returns no broadcast for /31-/32.
- Validator-local broadcast arithmetic: invoked only after a local candidate is restricted to /1–/30; invalid computation fails validation.
- A legacy TrackingService broadcast helper: accepts /1–/32 and returns null for /31-/32, but belongs to the obsolete single-path chain.
- A shared IPv4 utility: already contains `contains`, `overlaps` and `directedBroadcast`; the containment operation is used by Discovery and TCP client endpoint validation.

The formulas are mathematically similar but have different caller contracts:
- Android-backed LAN paths may have a valid /31 or /32 prefix and no directed broadcast; they remain valid Paths for unicast/path binding.
- An unrepresented local-interface candidate requires a directed broadcast for broadcast discovery and is rejected when prefix > /30 or the broadcast is missing/incorrect.
- Invalid prefixes must be rejected at the caller boundary, not silently reinterpreted as a valid no-broadcast Path.

**Recommended consolidation:**
- Make the shared IPv4 utility the one implementation of CIDR containment, CIDR overlap and directed-broadcast arithmetic.
- Keep caller-specific prefix/Path admission checks in Snapshot and Validator.
- Preserve the utility's explicit “no directed broadcast” result for /31-/32, and ensure invalid input is distinguishable by caller prevalidation.
- Replace PathSet's private overlap arithmetic with the existing utility overlap operation only after tests prove equivalence for equal, nested, disjoint, /31 and /32 networks.
- Remove the legacy TrackingService broadcast helper only together with the obsolete selector chain.

**Required tests before any implementation:**
- /1, /10, /20, /24, /30 broadcast vectors;
- /31 and /32 produce no directed broadcast but remain valid Android-backed path prefixes;
- local-interface candidates with /31-/32, missing broadcast and wrong broadcast remain rejected;
- invalid prefixes 0 and 33 are rejected at admission;
- equal, nested, disjoint, /31 and /32 overlap behavior;
- non-octet prefix and unsigned-octet boundaries;
- Snapshot and Validator results match the shared primitive without changing their distinct admission contracts.

## 7. Compatibility adapters — retain pending caller inventory

Two compatibility surfaces were observed:
- Discovery has a legacy constructor that accepts a Network/local address/broadcast tuple and synthesizes a legacy Path; the active TrackingService construction uses the full Path snapshot/Owner form.
- TCP Listener has a legacy fixed-secret constructor that adapts a string to a PeerSecretProvider; the active TrackingService construction supplies per-peer credential lookup and a path Owner.

These adapters add small maintenance surface, but their public/package-level compatibility value and test callers were not fully inventoried in this bounded review. The legacy fixed-secret adapter also has security semantics that must not be conflated with the current per-peer credential provider.

**Disposition:** do not remove in this batch. First enumerate all production/test callers and decide whether any external/package contract exists; then migrate tests and remove only if truly unused. The modern TrackingService call path must continue to use per-peer secret lookup and exact Path Owner binding.

## 8. Resource, thread and energy cost

### Per active Path

The current refresh orchestration creates/reconciles separate resource types per Path:
- Discovery: one UDP receiver socket and one receive thread; 1-second socket timeout; 15-second Beacon schedule while active.
- TCP Listener: one ServerSocket/accept thread; bounded worker pool with maximum two core workers, created on demand.
- Pairing Host: one ServerSocket/accept thread; bounded worker pool with maximum two core workers and bounded queue, created on demand.

The TCP and Pairing pools set a 30-second keep-alive but do not enable core-thread timeout. Since core size equals maximum size, workers created to serve requests can remain idle until the owning listener/server is closed. This is a bounded retained-thread cost, not proof of periodic CPU wakeups. Discovery's receive timeout is a separate known periodic wakeup.

All three resources are associated with path-specific Owners and are revoked/closed on refresh/retirement. Their multiplicity can scale with the number of active LAN Paths. This review did not establish the maximum simultaneously active Path count in physical OEM topologies or measure retained thread counts under multi-Path operation.

### Energy disposition

- The path observation/reconciliation architecture remains event-driven; no polling workaround or second scheduler is recommended.
- Known recurring active-Discovery cost: one-second receive timeout wake and 15-second Beacon.
- Potential retained idle worker threads: up to two TCP and two Pairing workers per active Path after demand, until resource close.
- No CPU, scheduler wakeup, battery, traffic or idle-power measurements were made.

**Conclusion:** near-zero idle energy is not demonstrated. Before optimization, instrument active Path/resource counts, Discovery timeout wakeups/Beacon counts and TCP/Pairing worker counts in a deterministic harness and representative multi-Path AVD/device sessions. Do not change thread timeout or scheduler policy without checking connection churn, service latency, resource revocation and reconnect behavior.

## 9. Cost-benefit disposition

| Candidate | Potential saving | Risk | Decision |
|---|---|---|---|
| Delete old single-path selector chain | Removes obsolete private methods, one compatibility selector and dedicated test surface | Hidden/public/reflection caller risk; preserve active Wi-Fi selector and failure classifier | **Candidate; caller inventory gate** |
| Remove Transfer PathSet wrapper | Removes thin wrapper and indirection | Existing tests rely on wrapper; hidden consumer risk | **Migrate tests first; then candidate** |
| Unify IPv4 math | One formula and one contract test surface; fewer drift points | /31-/32 and invalid-input semantic regressions | **Recommended future small refactor after contract tests** |
| Merge Snapshot/PathSet/Lifecycle/Identity/Generation/Owner | Some file/class count reduction | Re-couples authority boundaries and increases race/ownership complexity | **Reject** |
| Merge TCP and Pairing servers into generic framework | Superficial transport-code dedupe | Different protocol, queue, auth, lifetime and failure semantics; new abstraction cost | **Reject absent measured maintenance pain** |
| Change worker core timeout or Discovery cadence | May reduce retained threads/wakeups | Churn, latency and protocol-discovery regressions; no measurements | **Defer pending instrumentation** |

## 10. Required next steps

1. **Caller inventory gate:** whole app source/test/build/reflection inventory for the old selector chain, Transfer wrapper and compatibility constructors.
2. **IPv4 contract tests:** add parity/boundary tests before changing implementation.
3. **One small cleanup/refactor batch:** only after separate implementation authorization; keep deletion and algorithm consolidation separable so a regression can be localized.
4. **CI gate:** exact tested SHA, all required Actions jobs terminal, unit/integration coverage and dual-AVD only if the changed code touches behavior exercised by the harness. No CI was run for this read-only audit.
5. **Energy proxy gate:** count active per-Path resources and retained workers; measure Discovery wakeups and Beacon traffic. Device battery claims require device measurement.

## 11. Final status

**CODE-COST-01: BOUNDED REVIEW CLOSED — NO CODE CHANGE.**

- Core Snapshot/PathSet/Lifecycle/Identity/Generation/Owner boundaries: **KEEP**.
- Legacy single-path selector chain: **CLEANUP CANDIDATE**, pending final caller inventory.
- Transfer-specific PathSet wrapper: **CLEANUP CANDIDATE**, migrate tests first.
- IPv4 algorithm duplication: **CONSOLIDATION RECOMMENDED**, but only after contract tests preserve /31-/32 and invalid-input behavior.
- Discovery/TCP/Pairing resource multiplicity: **MEASUREMENT GAP**, not a proven battery defect.
- Legacy Discovery/TCP constructors: **RETAIN PENDING INVENTORY**.
- No runtime/test/workflow/build/schema change, CI trigger, merge, deployment, APK installation, service operation or device action occurred.
- Production runtime remains frozen; no Integration-to-Production promotion is implied.
