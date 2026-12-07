# AGENTS.md

## Commands (run from repo root; pnpm only)
- The built CLI requires Node.js `>=22.12.0`.
- `CI=true pnpm install --frozen-lockfile` (development requires Node.js `^22.13.0 || ^24.0.0 || >=26.0.0`, with Node.js 24 for local builds)
- `pnpm lint` (Biome 2 checks TypeScript in `src/` and `test/`) and `pnpm lint:fix` (applies safe fixes)
- `pnpm typecheck` and `pnpm build` (both run `tsc -b` over `src/` and `test/` and emit to `dist/`)
- `pnpm test` (Vitest runs `test/**/*.test.ts`)

## Architecture
- `src/cli/` is the release-evidence CLI. `src/core/` validates and digests existing bundle JSON and folds the release-event ledger, and `src/manifest/` builds content manifests.
- `src/promotion/` implements the promotion ledger and GitHub Pages integration. See `docs/promotion-protocol.md` for the protocol.
- `src/shadow/` implements the offline evaluator. `src/shadow-cli/` handles CLI input, output and loading vendored contracts.
- `vendor/playbook-contracts/` and `vendor/playbook-shared/` contain pinned contracts and shared helpers from `ai-agent-skills-playbook`. See the `VENDORED.md` in each directory for provenance.

## Gotchas
- Vitest builds `dist/` once in `test/global-setup.ts` before workers run. CLI and worker tests use those compiled files.
- Set `RELEASE_EVIDENCE_CONTRACTS_DIR` to the local `ai-agent-skills-playbook/contracts/release-evidence/v0` directory to run the schema-backed tests. The optional D13 tests use `RELEASE_EVIDENCE_HARVESTER_DIR` to read the historical `origin/metrics-data` snapshot from a local harvester checkout.
- `biome.json` explicitly enables the v1 recommended rules as errors and keeps import sorting enabled.
