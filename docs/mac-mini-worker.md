# Optional Mac mini worker

> Planned integration — not implemented in this foundation.

The Mac mini worker is an optional BYO component for transcription. It is not the primary app host, and it is not required for the WSL2-first direction.

## Security boundary

The worker should be reachable only over a private network controlled by the owner. It should expose the smallest possible service surface, accept work only from the WSL2 app host, retain no input by default, and return only the result needed by the current job. Public internet exposure is out of scope.

## Next steps

1. Define a versioned request, result, error, timeout, and cancellation contract.
2. Implement a minimal worker service on a user-owned Mac mini.
3. Add strong request authentication, least-privilege permissions, and revocation.
4. Connect the worker through private networking and verify that the WSL2 host is the only intended caller.
5. Test opt-in processing, duplicate requests, retries, offline behavior, and safe shutdown.
6. Document installation, updates, removal, and data-retention defaults without exposing device identities.

Until these steps are implemented and tested, the worker remains a documented option rather than an available feature.
