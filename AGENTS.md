# Peaky Finders: agent notes

Rust workspace (`cmd/peaky`, `crates/*`, `splatter/`) with a MapLibre web UI served by `peaky serve`. Build, test and layout basics: [CONTRIBUTING.md](CONTRIBUTING.md). Procedures live in `.claude/skills/` (`peaky-dev`, `peaky-serve`, `peaky-preset`, `splatter`, `manual-links`, `peaky-changelog`, `peaky-release`, `commit`, `webawesome`, `peaky-architecture`).

## MEMORY.md: read first, update always

[MEMORY.md](MEMORY.md) is the living source of truth for current architecture.

- Read it before planning or coding on presets, serve/web UI, splatter RF, CLI, map export, or the dev workflow. Prefer it over assumptions carried from v4 (Python).
- If MEMORY.md and the code disagree, trust the code and fix MEMORY.md in the same change set.
- Update it in the same commit/PR when you change: preset schema (`config.yaml`, `sites.yaml`, `land.yaml`, `boards.yaml`, `nodes.yaml`), workspace crates, artifact paths under `<project>/.peaky/cache/`, CLI surface, web UI modules or serve routes, the dev contract (`./local-run.sh`, `cargo test`, Dockerfile, env vars), splatter/RF behavior, greenfield breaks, or release mechanics.
- Keep it current state only (no roadmap), tables over prose, and delete obsolete rows when breaking changes land.

## Greenfield: break to simplify

Optimize for the cleanest present design, not continuity with past behavior, local caches, or hypothetical old callers.

- Breaking changes are welcome when they remove complexity. Delete old code, flags and formats; do not wrap, alias or deprecate them. One way to do each thing.
- Rename or remove APIs, preset fields, CLI flags and artifact paths when the new shape is clearer. Update all callers, tests, fixtures and MEMORY.md in the same change set.
- Invalidate caches (`<project>/.peaky/cache/`, Skadi mirror) when layout or digests change.
- No backward compatibility, migration scripts, version branching, flags for old behavior, legacy preset formats (e.g. `.json`), old YAML keys, or removed CLI entry points, unless a narrow exception is explicitly requested.
- One-off preset-book maintenance (bulk YAML rewrite, key strip, backfill) is a throwaway Python or shell script run once, not Rust CLI flags or `peaky-preset` APIs. Ship the read/write contract, not migrators (see skill `peaky-dev`).

## Opportunistic refactor (mandatory)

Any change that edits a file also owns one incremental extraction or dedup in the same change set when the opportunity exists: duplicated pure logic, duplicated constants, URL builders / geo math / data normalizers embedded in a large file, or a function with no closure over live UI/map state.

- Safe split order: pure leaves (`geo.js`, `api/urls.js`, `stores/simulation.js`, `viewshed-raster.js`, `constants.js`) → map helpers in `map/` taking `map`/`mapReady` as args → static config (`map/basemap.js`, `constants.js`) → data models (sidebar normalization, cache helpers) → stateful domains only when that feature is being rewritten, with explicit factories (never mechanical closure splits).
- Rust: extract pure helpers to the nearest crate module when editing a file over ~300 lines or duplicating logic you can name in one line.
- One extraction per touch. Do not block a bugfix on a large rewrite. Never leave "TODO: extract later" without doing it or recording it in MEMORY.md.
- Refactor-only work commits as `refactor(<scope>): …`.

### Map UI (`assets/static/project-map/`)

- `boot.js` orchestrates Vue stores and domain factories. `domains/app.js` is wiring only; new code goes in `stores/`, `map/`, `api/`, or `domains/*.js`.
- Vue panels (`panels/`) own sidebar list rendering; no manual `innerHTML` sync fan-out.
- Import shared modules; do not copy constants or helper bodies inline. After adding a module, update MEMORY.md § Workspace layout.
- Frontend edits need no rebuild: `./local-run.sh` and debug builds serve `assets/static` from disk (`PEAKY_STATIC_DIR`); a release binary without it uses rust-embed.

## Parallelism

Treat multi-core use as a design requirement for new or reshaped pipelines, not a later optimization. The workspace uses `rayon`.

- Name the unit of work (tile, site, footprint, raster slice, file fetch) and fan out at the coarsest natural boundary. Use wave scheduling when units depend on each other.
- Keep workers pure (inputs in, results out) and aggregate in the caller. If output order matters, collect then sort/merge; never rely on completion order.
- Expose the worker cap in preset YAML (e.g. `simulation.max_workers`, `resolved_coverage_max_workers`, `resolved_dem_fetch_max_workers`) or a narrow CLI flag, not a hard-coded serial loop. Cap at `min(max_workers, units)`; cap further when each worker holds large rasters.
- Serial fallback must stay correct. Stay serial for tiny inputs, inseparable side effects, or fragile external backends (still expose a modest cap), and say why in one line.
- Splatter viewsheds are cheap (often under 0.5 s). Parallelize at site/tile batch level, not by micro-batching single viewsheds.

## Logging and progress

- Any loop that can run seconds or minutes per unit (land preview/pipeline warm, GDB export, downloads, splatter batches, boot and cache warm) logs at default INFO, not only under `--verbose`: phase start (job count, workers), per-unit start before slow work, per-unit done with `[done/total]` and elapsed seconds, phase summary. For parallel work, log as units complete.
- Reuse `LandBootProgress` (`crates/peaky-geo/src/land_boot.rs`) for land boot phases and the `land cache: export start/done` pattern for serial steps.
- `--verbose` means operation tracing (start, progress, end with counts and elapsed), with a stable per-phase prefix. Pass progress callbacks into helpers that own the loop instead of scattering `if verbose` checks. Batch or sample when there are thousands of trivial items.

## Tests

- `cargo test --locked` from the repo root (or `-p splatter`, `-p peaky-serve`, `-p peaky-geo`). Run it before marking link solver, links, eligible-land, or splatter peak-scan work done.
- Interactive hot paths (link solver scan, peak scan, eligible build on small fixtures) carry timing assertions with budgets in the test module (e.g. `PEAK_SCAN_BUDGET` in `splatter/src/peak_links.rs`).
- RF scans must not boolean-intersect full-state eligible land; use the hop disc plus viewport bbox and point-check sites.

## Sites and tags

- One `sites:` map. Each entry: `name`, `loc: [lat, lon]`, optional `tags`, optional metadata (`height_m`, `description`, `node`, …).
- No `type` field (load rejects `sites.*.type`) and no goals: every site participates in viewsheds and P2P links. `tags` are freeform lowercase UI filter labels, not RF switches. Roles like `installed` or `planned` are tags.
- Manual RF overrides live on `links/<a>/<b>.json` with `manual: true` (optional `fieldAt`); the same file holds computed RF. Preset `links:` and `links.json` are removed. Add a manual pair only when the serve map omits a hop that field reality requires (skill `manual-links`).

## Search scope

Pass an explicit path to every search.

| Topic | Path |
|-------|------|
| RF engine, coverage, links, DEM | `splatter/` |
| HTTP serve, warm queue, viewshed | `crates/peaky-serve/` |
| Preset YAML model, init | `crates/peaky-preset/` |
| `peaky find path` | `crates/peaky-finder/` |
| Link solver | `crates/peaky-serve/src/link_solver.rs`, `assets/static/project-map/domains/link-solver.js` |
| Geo / eligible land | `crates/peaky-geo/` |
| Peaks catalog | `crates/peaky-peaks/` |
| CLI entry | `cmd/peaky/` |
| Static UI | `assets/` |

Project data (sites, `config.yaml`, land caches) lives in the project's own directory, not in this repo.

## Commits and changelog

- Conventional Commits, subject ≤ 50 chars, imperative, lowercase (CONTRIBUTING.md § Commit messages). On a commit request, follow skill `commit`.
- Release notes come from `CHANGELOG.md`, not commit subjects. User-visible changes add a grouped bullet under `## [Unreleased]` in the same change set (skill `peaky-changelog`). Release cuts: skill `peaky-release`, policy in `docs/change-management.md`.
