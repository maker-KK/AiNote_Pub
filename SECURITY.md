# Security

AI Note is a public foundation and is still in progress. The documented WSL2-first design is intended for a single owner and private use; it is not a promise of production security.

## Boundary

The planned boundary is a self-hosted WSL2 app with no public exposure by default. An optional Mac mini worker should be reachable only through owner-controlled private networking. Data should cross that boundary only for a user-selected job. External integrations should receive data only after a user explicitly saves it.

## Reporting

Please report suspected security issues privately to the repository owner before opening a public issue. Do not include private data in a report. Until a maintained reporting channel is published, use the project discussion channel available to the owner.

## Security work before broader use

- Define the worker protocol and authentication model.
- Minimize worker permissions and stored data.
- Add failure, timeout, retry, and revocation behavior.
- Test that integrations require an explicit user action.
- Document backup, update, and recovery procedures.
