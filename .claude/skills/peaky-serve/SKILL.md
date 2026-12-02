---
name: peaky-serve
description: >-
  Peaky web UI (`peaky serve`): on-demand viewsheds, links, preset editing.
  Use when adding serve routes, map overlays, or HTTP APIs.
---

# Peaky serve

Read [MEMORY.md](../../../MEMORY.md) first.

## Model

**Serve-only product.** `crates/peaky-preset` owns the preset model and YAML I/O, `splatter/` owns RF, and `crates/peaky-serve` is the Axum HTTP + MapLibre shell. Work runs per user action (toggle viewshed, add site, scan) plus the background warm queue, not via batch build.

Runtime: `peaky serve <project-dir>` (CLI in `cmd/peaky/`). Docker: mount the project at `/project`.

## Layout (`crates/peaky-serve/src/`)

| Module | Role |
|--------|------|
| `app.rs`, `api.rs` | Axum app; page and API routes |
| `state.rs`, `events.rs` | Shared state; SSE hub for project updates |
| `static_files.rs`, `embed.rs`, `html.rs` | Static assets (disk in debug or with `PEAKY_STATIC_DIR`, rust-embed otherwise), page builders |
| `viewshed.rs`, `viewshed_index.rs`, `viewshed_sim.rs` | On-demand viewsheds, cache index / overlay metadata, query-param sim overrides |
| `warm.rs` | Background viewshed queue and project warm scheduler |
| `rf.rs` | Preset simulation → splatter request |
| `links.rs` | Mutual site links (P2P), manual overrides |
| `link_solver.rs`, `fortify.rs`, `alternates.rs`, `scan_progress.rs` | Multi-hop scans and their polled progress |
| `peaks.rs`, `peaks_cache.rs` | Eligible-peaks catalog and access API |
| `land.rs`, `roads.rs`, `network_geo_cache.rs` | Land GeoJSON layers, access network and `roads.yaml` API |
| `sites.rs`, `site_prefetch.rs`, `site_kmz.rs` | Site creation, placement prefetch, KMZ export |

Frontend: `assets/static/project-map/` (see AGENTS.md § Map UI). Templates: `assets/templates/`. UI components: skill `webawesome`.
