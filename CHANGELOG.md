# Changelog

All notable changes to this package are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the package uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed

- README: the example catalog link now points to the live Craigslist Listings API (the Craigslist Job Listings API was withdrawn).
## [0.2.0] - 2026-12-05

### Added

- Run > Get Changes: reads `GET /v1/runs/{run_id}/changes` (what is new, changed or removed since the previous finished run of the same request, or an Against Run ID) with Fields and Change Types, one n8n item per event. A run with no events (including the first, baseline run) outputs no items; the Full Response output returns `baseline`, `counts`, `removed_checked` and `removed_note`.
- Only Changes option (with Only Changes: Fields and Only Changes: Change Types) on Run Catalog Endpoint and Run Source: after the run ends, the node emits that run's change events instead of its records.
- Hints for the 409 codes `run_not_finished`, `identity_unknown` and `identity_changed`.
- Example workflow `examples/price-drops-and-new-listings.json`.

### Changed

- Requires Node.js 22 or newer (`engines.node`): the dev toolchain (`@n8n/node-cli`, `release-it`) no longer installs on Node 20.
- Dev toolchain: `@n8n/node-cli` 1.4, ESLint 10, Prettier 3.10, TypeScript 6.0. No change to the published code.

## [0.1.1] - 2026-11-21

### Changed

- Published from GitHub Actions through npm trusted publishing, with provenance. No code changes.
- README installs from npm.

## [0.1.0] - 2026-11-21

First release on npm.

### Added

- Credential `CleanedWeb API` (API key sent as a Bearer token, optional run origin) with a
  credential test against `GET /v1/runs?limit=1`.
- Node `CleanedWeb` (usable as an AI agent tool) with:
  - Catalog: List APIs, Get API Contract (no API key needed).
  - Run: Run Catalog Endpoint, Get, Get Items, Abort.
  - Private API: Run Source.
- API and endpoint pickers loaded from the live catalog.
- Run options: input JSON, max items, Idempotency Key (default `{{ $execution.id }}-{{ $runIndex }}-{{ $itemIndex }}`),
  wait for result with polling that honors `Retry-After`, major version pin, output field selection, null filling,
  run timeout and per-request wait.
- One n8n item per record; full-response output as an option.
- Result check from the run reference: partial or out-of-scope results fail the node unless switched off.
- Example workflows in `examples/`.
