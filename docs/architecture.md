# Architecture

> Foundation only: this is the intended shape, not a report of completed runtime behavior.

## Components

1. **Browser/PWA:** the user-facing note capture and review surface.
2. **WSL2 app host:** the primary self-hosted application boundary and local processing environment.
3. **Local summary pipeline:** a deterministic, inspectable step that turns reviewed note material into a summary on the owner-controlled host.
4. **Optional Mac mini worker:** a user-owned, private-network service for opt-in transcription work when local WSL2 resources are not the preferred choice.
5. **Explicit save adapters:** integrations that run only after the user selects a destination and confirms the save.

## Intended flow

```text
Browser/PWA -> WSL2 app host -> review -> local deterministic summary
                         \-> explicit save adapter (only after confirmation)
                         \-> optional private-network Mac mini worker
```

The worker path is optional. It should accept only an explicitly selected job, return a bounded result, and remain unavailable from the public internet. The WSL2 host remains the primary application and data boundary.

## Ownership and trust

This direction assumes one owner controls the WSL2 host, the private network, the optional Mac mini, and any save destinations. The design should fail closed when a worker or integration is unavailable. No component should silently publish or forward data.

## Open implementation questions

- What is the smallest stable worker request and result contract?
- How are jobs authenticated, cancelled, retried, and revoked?
- Which local summary rules are deterministic enough to test and explain?
- How are explicit saves previewed, confirmed, and audited without collecting unnecessary data?
