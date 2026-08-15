# AI Note

> Public foundation — implementation in progress.

AI Note is a private note-taking direction built around a WSL2-first browser/PWA app. This repository is a concise public foundation for the architecture, security boundary, and delivery sequence. It is documentation, not a claim that the full product is finished.

## Direction

- **WSL2-first app:** The primary self-hosted runtime is intended to run in WSL2, with a browser/PWA as the user-facing surface.
- **Optional BYO Mac mini worker:** A user may add a personally owned Mac mini as an opt-in transcription worker over private networking. The worker is optional and is not the primary app host.
- **Local deterministic summaries:** Summaries are intended to run locally through a predictable, inspectable pipeline rather than an opaque hosted service.
- **Explicit save integrations:** External saves happen only after a user chooses the destination and confirms the action. Automatic publishing is not part of this foundation.
- **Single-owner self-hosting:** The intended deployment is controlled by one owner, including the host, private network, data, and integrations.

## Status

This is a foundation and remains in progress. The app, Mac mini worker, save integrations, and deployment automation are not represented here as completed or production-ready. See [the roadmap](docs/roadmap.md) for the next milestones.

## Security boundary

The intended boundary is a self-hosted WSL2 environment with no public exposure by default. A private-network worker should receive only work the owner explicitly opts into, and an integration should receive data only after an explicit save action. The design assumes least privilege, clear failure states, and owner-controlled access. See [the architecture](docs/architecture.md) and [security notes](SECURITY.md).

## Next Mac mini steps

The next worker milestone is to define a small service contract, install it on a user-owned Mac mini, connect it through a private network, add request authentication and health checks, then test opt-in processing, retries, offline behavior, and safe removal. These steps are planned work, not completed functionality. See [Mac mini worker notes](docs/mac-mini-worker.md).

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before proposing changes. Keep public documentation concise, accurate, and explicit about what is planned versus implemented.
