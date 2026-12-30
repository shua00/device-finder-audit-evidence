# Device Finder — Independent Audit Evidence

This repository stores a review snapshot for independent architecture auditing. It is **not** the authoritative source tree and is not a fork or replacement for the project repository.

## Authority and scope

- Authoritative code: [shua00/rebackmyphone3](https://github.com/shua00/rebackmyphone3) at fixed Integration commit [`760615d1740aa4e4aa2b47c68bb42bc2ed28789b`](https://github.com/shua00/rebackmyphone3/tree/760615d1740aa4e4aa2b47c68bb42bc2ed28789b) on `integration/device-finder-mainline`.
- This evidence repository is a convenience snapshot for external reviewers. Any discrepancy must be resolved against the authoritative upstream commit.
- The production branch remains frozen for runtime changes. No production or Integration source was modified in preparing this evidence.
- This batch contains the Android LAN network-path foundation implementation and tests, plus clearly labeled TrackingService excerpts.

## Evidence layout

- `MANIFEST.md`: upstream paths, blob SHAs, line counts, and completeness notes.
- `01-network-path/source/`: implementation files and TrackingService excerpts.
- `01-network-path/tests/`: associated unit tests.

## Review discipline

Distinguish code presence, reachable call chains, mechanism closure, automated-test proof, and real-device proof. Do not infer OEM hotspot behavior or end-to-end reachability from API presence or unit tests. The current batch does not establish socket routing, bidirectional discovery, message/ACK closure, or device-level hotspot acceptance.
