---
name: peaky-preset
description: >-
  Peaky preset YAML: slim Preset model, config.yaml schema, locked ruamel writes.
  Use when editing presets, site tags, or serve PATCH handlers.
---

# Peaky preset

Read [MEMORY.md](../../../MEMORY.md) first.

## Layout

- Project dir: `config.yaml` plus optional split files `sites.yaml` (`sites:` only) and `land.yaml` (`crates/peaky-preset/src/project.rs`, `ProjectLayout`). Projects are self-contained (`modem_presets` / `environment_presets` in the project; no `$PEAKY_HOME` inheritance).
- Slug fallback: `$PEAKY_HOME/projects/<slug>/` (`PEAKY_PROJECTS` overrides the projects root).
- Test fixture: `tests/fixtures/peaky_home/projects/sample/config.yaml`
- Model / I/O: `crates/peaky-preset/src/` (`model.rs` `Preset`, `io.rs` `load_preset` / `save_preset` / `load_preset_raw`)

## Schema (serve-only slim preset)

| Section | Purpose |
|---------|---------|
| `simulation` | `modem` / `environment` names, `radius_km`, `raster_dimension`, chains |
| `display` | Viewshed colormap / transparency |
| `sites` | `name`, `loc`, optional `tags`, `height_m`, metadata — **no `type`** |
| `land` | Project-only GDB overlay registry (`land.sources`, `land.sidebar`) — attribute filters + style-by-value v2 |

Manual RF overrides are **not** in preset YAML. Use **`links/<a>/<b>.json`** with `manual: true` (see [manual-links](../manual-links/SKILL.md)).

`load_preset` merges `config.yaml` with the split files, then validates. Writes go back to the file that owns each section.

## Land (v2)

Lives in `land.yaml` (or `land:` in `config.yaml`). GDBs live under `projects/<slug>/data/`; import **registers** path + structured layer entries (no file copy).

```yaml
land:
  sources:
    blm_sma:
      path: data/BLM_Nevada_Surface_Management_Agency.gdb
      label: BLM surface management
      layers:
        - name: Land_Status_Dis
          include:
            - field: ABBR
              values: [BLM, FS]
          label_field: NAME
          style_field: ABBR
          style:
            BLM: { color: "#f4a261", opacity: 0.55 }
            FS: { color: "#2a9d8f", opacity: 0.55 }
        - name: admu_ofc_poly
          style: { color: "#4a6cf7", opacity: 0.48 }
  sidebar:
    folders:
      - id: federal
        label: Federal lands
        sources: [blm_sma]
    unfiled_sources: []
```

- `path` — relative to project dir; must resolve under `data/` and end with `.gdb`
- `layers[]` — `LandLayerEntry`: `name`, optional `id`, `include`/`exclude` (`field` + `values`), `label_field`, `style_field`, `style` (flat `{color, opacity}` or per-value map when `style_field` set)
- `sidebar` — optional folder layout: `folders[]` (`id`, `label`, `sources[]` source ids), `unfiled_sources[]` (sources not in any folder). New imports append to `unfiled_sources`.
- Legacy `layers: [str]` + top-level `layer_styles` coerced to layer objects on load
- GeoJSON route key: `layers/<layerKey>/geojson` where `layerKey` = slug(`id`) or slug(`name`)
- Cache: `<project>/.peaky/cache/land/<source_id>/<layerKey>.geojson` + digest (GDB mtime, filters, label/style fields)

## Sites

Optional `tags: [lowercase, …]` — UI filter labels only. Reject `sites.*.type` on load.

See AGENTS.md § Sites and tags and skill `manual-links` (when to add links).

## Path helpers (`crates/peaky-preset/src/paths.rs`)

```rust
resolved_preset_cache_dir(preset_path)               // <project>/.peaky/cache
resolved_viewshed_root(preset_path)                  // …/viewsheds
resolved_skadi_mirror_dir_for_project(project_dir)   // …/skadi
peaky_home()
peaky_projects_dir()
```
