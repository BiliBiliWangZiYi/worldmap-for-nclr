# World Map for NCLR

A self-writing full-screen map for the Horizon mod API, built for the current
NCLR engine (`69ab572` + NCLR's 45 iOS patches + NclRf's engine series).

- Mod id: `worldmap`
- Version: `0.3.0`
- License: `MIT` — see `LICENSE`.

Opens with `M`. One 1024x1024 image of the world around the player, composed from
the chunks the client holds at four detail levels (2, 1, 1/2 or 1/4 pixels per
block), coloured by vanilla's own map colour and shaded the way `MapItem.update`
shades it.

Waypoints: `N` adds one at the cursor, `X` removes one, and they persist per world
and dimension in the mod's own data folder; a death adds one where the player died.
`V` toggles cave mode. `fair_play` turns cave mode, the world beams and the cursor
coordinates off, so the map shows only what vanilla would.

## Build

Place this directory at `mods/worldmap/` in the engine checkout, then:

```sh
cargo-horizon-mod build --wasm
```

The relative path dependency in `Cargo.toml` expects `crates/horizon-mod-api`.
