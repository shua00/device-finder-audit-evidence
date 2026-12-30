# Evidence Manifest — L3 Batch 01: Android LAN Network-Path Foundation

- Upstream repository: https://github.com/shua00/rebackmyphone3
- Upstream branch: `integration/device-finder-mainline`
- Fixed upstream commit: `760615d1740aa4e4aa2b47c68bb42bc2ed28789b`
- Commit URL: https://github.com/shua00/rebackmyphone3/tree/760615d1740aa4e4aa2b47c68bb42bc2ed28789b
- Snapshot repository: `shua00/device-finder-audit-evidence`
- Snapshot scope: evidence copies only; upstream Integration commit remains the source of truth.
- Original Integration and Production repositories were not modified. No CI, deployment, or device operation was triggered.

| Evidence path | Upstream path | Upstream blob SHA | Line count / note |
|---|---|---|---:|
| `01-network-path/source/NetworkSnapshotProvider.java` | `app/src/main/java/com/example/devicefinder/NetworkSnapshotProvider.java` | `cab86e13894346c4b101a06e2a18f7e0fe75b094` | 353 |
| `01-network-path/source/LanNetworkPath.java` | `app/src/main/java/com/example/devicefinder/LanNetworkPath.java` | `c7706047a2838375d8a7800a7afcca3873b386bb` | 148 |
| `01-network-path/source/LanPathReconcileSnapshot.java` | `app/src/main/java/com/example/devicefinder/LanPathReconcileSnapshot.java` | `bb1205898f259de304b746116e7d92719cc0c1eb` | 205 |
| `01-network-path/source/LanPathSet.java` | `app/src/main/java/com/example/devicefinder/LanPathSet.java` | `c7d4f879f3542508b584c885f8744f5067144874` | 141 |
| `01-network-path/source/LanPathValidator.java` | `app/src/main/java/com/example/devicefinder/LanPathValidator.java` | `0088060590f5f8bbadcfa82703ce29873af1b4e8` | 42 |
| `01-network-path/source/LanPathLifecycle.java` | `app/src/main/java/com/example/devicefinder/LanPathLifecycle.java` | `d82042b0fb04b5cbba9c0160697eee7a797c158f` | 139 |
| `01-network-path/source/LanPathGenerationRegistry.java` | `app/src/main/java/com/example/devicefinder/LanPathGenerationRegistry.java` | `4bbb13c67f56886aa2a912468a9be6430a5eb39e` | 95 |
| `01-network-path/source/LanPathIdentity.java` | `app/src/main/java/com/example/devicefinder/LanPathIdentity.java` | `f6fcac812b9e477f5fce8a62314c2e83562a0415` | 60 |
| `01-network-path/source/LanChatListenerPathPlan.java` | `app/src/main/java/com/example/devicefinder/LanChatListenerPathPlan.java` | `c6ac850aeeabb38541c29bd30b66edc3526cbf1c` | 104 |
| `01-network-path/source/LanNetworkEventFilter.java` | `app/src/main/java/com/example/devicefinder/LanNetworkEventFilter.java` | `f132f0df2dea768a0aa42f71d107a78d5dd9319a` | 140 |
| `01-network-path/source/LanHotspotInterfaceRegistry.java` | `app/src/main/java/com/example/devicefinder/LanHotspotInterfaceRegistry.java` | `aa8f93defd81b14f97083f4a010504f71d05d7fd` | 31 |
| `01-network-path/tests/NetworkSnapshotProviderTest.java` | `app/src/test/java/com/example/devicefinder/NetworkSnapshotProviderTest.java` | `8106050430935669d9a3d6b050e071ee544ada3e` | 171 |
| `01-network-path/tests/LanPathReconcileSnapshotTest.java` | `app/src/test/java/com/example/devicefinder/LanPathReconcileSnapshotTest.java` | `b7e03d5b54765a6a1865a5f7becadf71a6894e83` | 271 |
| `01-network-path/tests/LanPathLifecycleTest.java` | `app/src/test/java/com/example/devicefinder/LanPathLifecycleTest.java` | `ad1d57fdd396904bbc06b898f61932dc2e3e7e6a` | 136 |
| `01-network-path/tests/LanNetworkEventFilterTest.java` | `app/src/test/java/com/example/devicefinder/LanNetworkEventFilterTest.java` | `04a80dae46d84757a4b7d5cde7c903a0ac9ea27c` | 310 |
| `01-network-path/tests/LanHotspotInterfaceRegistryTest.java` | `app/src/test/java/com/example/devicefinder/LanHotspotInterfaceRegistryTest.java` | `14dd28c2e54d0969309637d545ab45fdfd1e676d` | 43 |
| `01-network-path/tests/LanPathCandidateAdmissionTest.java` | `app/src/test/java/com/example/devicefinder/LanPathCandidateAdmissionTest.java` | `5885c0e7f38fa1859f9aa4773433e00bbea5fc75` | 40 |
| `01-network-path/source/TrackingService.network-path-excerpts.txt` | `app/src/main/java/com/example/devicefinder/TrackingService.java` | `655c8fcbc84c81b4a11299eb2266110e0ee63f60` | 925 excerpt lines; source 12,958 lines |

## Completeness and handling

- The 11 implementation files and 6 test files above are complete file copies fetched from the fixed upstream commit.
- `TrackingService.network-path-excerpts.txt` contains only the explicitly listed original line ranges: 1170–1205, 1765–1800, 2880–3055, 3150–3180, 3260–3455, 5280–5355, 5350–5410, 12670–12700, and 12700–12958. It is not a complete source copy; original line numbers are prefixed to each excerpt line.
- Blob SHA values identify upstream Git blobs, not the evidence files' own blob hashes.

## What this batch can and cannot prove

This batch supports review of network snapshot capture, LAN path enumeration/selection, validation, lifecycle/generation, listener path-plan projection, hotspot-interface registry, and their included unit tests. It does **not** by itself prove:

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
