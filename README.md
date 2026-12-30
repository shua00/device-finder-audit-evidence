# Device Finder — Independent Audit Evidence

This repository contains bounded evidence packages for independent technical review.

## Review rules

- Use only the source excerpts, tests, manifests, and task instructions explicitly supplied for the current audit batch.
- Do not search for, identify, or access any external source repository.
- Do not infer repository ownership, branch names, commit identifiers, or deployment details from package contents.
- Separate directly observed code facts, reachable call paths, test evidence, device evidence, and unverified assumptions.
- Missing evidence is an evidence gap; it is not proof that a mechanism does not exist.
- Do not modify any external project, source repository, branch, CI workflow, deployment, or device.

See `MANIFEST.md` for the contents and limits of L3 Batch 01.
