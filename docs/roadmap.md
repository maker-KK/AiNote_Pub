# Roadmap

This roadmap describes a foundation and its next validation steps. Dates and completion are intentionally omitted.

## Current: public foundation

- Publish the WSL2-first direction and single-owner boundary.
- Document the optional Mac mini worker without presenting it as available.
- Keep explicit save behavior and local deterministic summaries as design constraints.

## Next: WSL2 app slice

- Define the smallest browser/PWA capture, review, and local-data flow.
- Add local deterministic summary rules with tests and visible failure states.
- Verify the app stays private by default in a fresh WSL2 setup.

## Then: optional worker

- Implement and test the Mac mini service contract.
- Validate private-network access, authentication, timeout, retry, cancellation, and revocation.
- Confirm the app remains useful when the worker is offline or absent.

## Then: explicit integrations

- Build one save adapter with preview and confirmation.
- Make destination, payload, result, and failure visible to the owner.
- Add tests proving no save occurs without an explicit action.

## Later: single-owner deployment

- Document backups, updates, recovery, and private access.
- Verify least privilege and data-retention defaults.
- Publish only after the real runtime behavior matches the documentation.
