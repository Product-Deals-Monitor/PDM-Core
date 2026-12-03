# PDM-Core

**Product Deals Monitor — public core and documentation**

PDM-Core is the planned public source distribution of the reusable, platform-neutral components of **Product Deals Monitor (PDM)**. PDM is designed to normalize promotion data from reviewed providers, compare observations with durable baselines, identify offer and price changes, and expose structured events for a separate delivery layer.

> **Status: preliminary repository / pre-release.** This repository currently contains the initial project documentation and license only. The reviewed implementation remains in the private development history and has not yet been imported into this public repository. Do not treat this repository as an executable or production-ready release.

## Project scope

The first product target is Steam game promotions. The core is intended to remain independent of any single storefront's response format.

The current private review baseline (`0.1.0a5.post1`) contains the following reusable areas:

- **Domain models:** normalized products, offers, market/currency context, provider identity, and source observations.
- **Provider boundary:** strict input validation and an explicit allowlist boundary between approved provider inputs and core processing.
- **Offer processing:** Free-to-Keep baseline comparison, safe source diffs, discount and historical-price predicates, and player-list association primitives.
- **Promotion lifecycle:** stable event identity and start, ending-soon, and ended stages with conservative evidence handling.
- **State and delivery contracts:** SQLite-backed state, revision checks, pending stages, handoff records, ACK validation, and baseline recovery.
- **Offline verification:** synthetic fixtures, schema validation, regression tests, and a guarded local verification runner.

These are capabilities in the private review baseline; their presence in the private codebase does not mean that corresponding live data providers are approved or available in this public repository.

## Current Steam provider status

| Capability | Current status | Meaning |
|---|---|---|
| SteamDB Free to Keep (A1) | **Blocked** | Automated collection is not enabled under the current project policy. |
| Public Steam wishlist (A2) | **Pending review** | The existing private wishlist Worker is not a public PDM-Core provider adapter. |
| Price and historical-price data (A3) | **Pending review** | A source must pass its own permission, coverage, caching, and reliability review. |
| Official Steam GetOwnedGames (A4) | **Separate local diagnostic only** | The current review baseline includes a gated one-time local diagnostic; it is not a production cloud inventory adapter. |

The current cloud shadow runner uses synthetic fixtures only (`synthetic_only=true`, `network_enabled=false`). Production mode remains closed. A successful synthetic run is not evidence of real Steam coverage or a real promotion.

## Design and safety principles

- A failed, blocked, partial, stale, or unverified source is never silently converted into an empty result.
- An invalid or incomplete observation must not overwrite the last verified baseline.
- Provider permission is capability-specific: approval for one endpoint or data type does not imply approval for another.
- Account credentials and personal data do not belong in public source, fixtures, logs, or issue reports.
- PDM does not implement Steam Families access, QR-login emulation, Cookie or Refresh Token replay, unofficial private-session APIs, or access-control bypasses.

## Planned repository layout

When the reviewed source package is published, the repository is expected to contain the reusable package, schemas, synthetic examples, tests, and documentation at the repository root. Deployment-specific GitHub Actions, secrets, personal configuration, and runtime state belong in a separate private instance and are intentionally excluded from PDM-Core.

```text
PDM-Core/
├── pdm/          # Domain models, processing, lifecycle, state contracts
├── tools/        # Offline verification and developer tools
├── schemas/      # JSON schemas
├── examples/     # Synthetic examples only
├── tests/        # Automated tests
├── docs/         # Public design and user documentation
├── pyproject.toml
├── README.md
└── LICENSE
```

**This repository intentionally does not contain production GitHub Actions workflows, personal deployment configuration, credentials, or runtime-state branches.**

## Requirements and local verification

The reviewed core targets **Python 3.12 or newer** and uses the Python standard library for its core runtime.

After the source package has been published, the intended verification commands are:

```bash
python --version
python -m tools.verify_local --verbose
python -m unittest discover -s tests -v
```

These commands are documented for the upcoming source release; they cannot be run from this documentation-only repository yet.

## License

PDM-Core is licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE). It allows use, modification, and redistribution only for purposes permitted by that license. **Commercial use is not granted.** Anyone redistributing any part of the software must pass along the license terms or the official license URL, as well as any `Required Notice` lines supplied with the software.

This is a source-available noncommercial license, not an OSI-approved open-source license. Please read the complete license before using or redistributing the project.

## Third-party names

PDM is an independent project and is not affiliated with or endorsed by Valve Corporation, Steam, SteamDB, or other providers. All third-party names and trademarks belong to their respective owners.
