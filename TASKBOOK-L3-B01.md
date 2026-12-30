# L3-B01 Independent Audit Taskbook
## Android LAN Network-Path Foundation

### 1. Objective

Independently assess the implementation and tests included in this evidence package. Determine what the supplied material actually establishes about LAN network snapshots, path enumeration and admission, path lifecycle/generation, listener path-plan projection, hotspot-interface recognition, and the limits of the available tests.

This taskbook and its evidence package are self-contained. Do not search for, identify, cite, or access any external source repository. Do not request repository URLs, branch names, commit identifiers, or broader repository access.

### 2. Evidence boundary

Use only:
- files under `01-network-path/source/`;
- files under `01-network-path/tests/`;
- `MANIFEST.md`.

The TrackingService file is a selected excerpt, not a complete source file. Do not infer absent call sites or behavior from omitted portions. If a conclusion requires code not included here, mark it as an evidence gap and specify the exact additional evidence needed without trying to retrieve it.

### 3. Required review questions

#### A. Network snapshot and path model
1. Is the network snapshot coherent and sufficiently immutable for downstream reconciliation?
2. Are Network, interface, IP address, endpoint, path identity, generation, and validation kept conceptually distinct?
3. Are path candidates enumerated and classified correctly for Wi-Fi, Ethernet, mobile, VPN, hotspot/STA+AP coexistence, and interface churn?
4. Does path selection handle multiple unrepresented interfaces and ambiguous ownership safely?
5. Are local-interface candidates prevented from being treated as proven routable paths without a concrete routing guarantee?

#### B. Lifecycle, generation, and stale state
6. Is reconciliation based on a complete snapshot, and is there a clear single write/commit boundary?
7. Can delayed callbacks, stale snapshots, interface changes, and generation changes cause obsolete paths to be re-admitted or current paths to be revoked incorrectly?
8. Are generation semantics applied narrowly enough to avoid discarding valid message-delivery facts merely because a connection or path generation changed?
9. Are lifecycle transitions idempotent and safe under callback storms or reordered events?

#### C. Listener and hotspot behavior
10. Does listener path planning preserve actual network ownership and distinguish planned binding from proven socket routing?
11. What does the hotspot-interface registry establish, and what does it not establish about tethering or LocalOnlyHotspot behavior?
12. Are hotspot/tethering broadcasts treated as best-effort signals, with a defensible recovery strategy for missed events and interface churn?
13. Does the evidence establish both hotspot-host and hotspot-client discovery, connection, and return-path symmetry? If not, state the missing evidence precisely.

#### D. Tests and proof strength
14. For every important behavior, classify the evidence as:
   - source code exists;
   - relevant call path is visible;
   - mechanism closure is demonstrated;
   - unit/integration test demonstrates it;
   - real-device evidence demonstrates it.
15. Identify tests that assert implementation details without proving end-to-end behavior.
16. Identify race, lifecycle, routing, and coexistence cases not covered by the supplied tests.
17. Do not equate API availability, interface visibility, local-address binding, or successful unit tests with real socket routing or device acceptance.

### 4. Required architecture judgment

For every proposed addition, removal, or consolidation of Path, Lease, Route, Network, Interface, or generation concepts, explain:
- what the current concept appears to own;
- the concrete defect or complexity being addressed;
- the replacement or revised ownership boundary;
- affected call paths and race boundaries;
- how the change could be tested;
- effects on resource lifetime, complexity, and energy use.

Do not recommend a second transport system, a complete relay runtime, or speculative multi-path concurrency as a default solution.

### 5. Energy and resource audit

Assess only what the supplied evidence supports. Explicitly examine:
- event-driven callbacks versus polling or timers;
- idle CPU activity, wakeups, and network traffic;
- unnecessary scans or repeated interface enumeration;
- listener/socket/multicast-lock ownership and lifetime;
- cleanup and revocation on Wi-Fi, mobile, VPN, hotspot, and path changes.

Do not claim near-zero energy without measurements or suitable proxies. Separate measured evidence, code-based inference, and unknowns.

### 6. Required output format

Produce a report with these sections:

1. **Executive verdict** — strongest supported conclusion and confidence.
2. **Evidence inventory** — files reviewed and important omissions.
3. **Findings** — severity, evidence path/line, observed fact, impact, and confidence.
4. **Call-path and lifecycle analysis** — only where the supplied excerpts support it.
5. **Test adequacy** — what each relevant test proves and does not prove.
6. **Hotspot and routing proof gaps** — especially host/client symmetry and return path.
7. **Energy/resource assessment** — measured, inferred, and unknown.
8. **Architecture recommendations** — adopt, conditionally adopt, defer, or reject, with rationale.
9. **Unresolved questions** — exact additional evidence required.
10. **Final confidence statement** — distinguish verified facts from hypotheses.

### 7. Independence and conduct

- Challenge the architecture; do not merely endorse its existing abstractions.
- Do not assume a mechanism is correct because a class or test exists.
- Do not assume a mechanism is absent merely because this bounded package omits it.
- Do not invent repository history, runtime behavior, device results, or test outcomes.
- Do not modify code or perform external operations.
- If evidence is insufficient, stop at a precise finding rather than guessing or proposing speculative patches.

### 8. Reviewer roles (when multiple reviewers are used)

- **Primary reviewer:** end-to-end architecture, ownership boundaries, call paths, and proof strength.
- **Android specialist:** Android Network/Socket semantics, hotspot behavior, API-level constraints, and device-specific limits.
- **Adversarial reviewer:** challenge assumptions, identify counterexamples, race conditions, and unsupported claims.

Each reviewer must work from the same package and taskbook. Reconcile disagreements by evidence, not authority or model preference.
