# World Travel ASI Fork for ealier versions

Fork from **(https://github.com/Splatcrafter/worldTravelASI)**

## Backwards Compatibility Fork (GTA V v1.68 / Build 3095)

This fork makes `WorldTravelPatches.asi` work on older GTA V builds — verified on **v1.68 (build 3095)**, fixing the floating ocean / flooded tunnels issue in LCPP.

### What Changed
1. **Disabled `RockstarEditor::Patch()` (`WorldTravelPatches/src/dllmain.cpp`)**: On build 3095, the Rockstar Editor pattern patch failed and aborted `Main()` early, silently skipping `Water::Init()`, `mojito::Init()`, and `MH_EnableHook(MH_ALL_HOOKS)`. Commenting it out allows the rest of the init chain — including the `switchWater` bounding-box fix — to run normally.
2. **MSVC Build Fix (`WorldTravelPatches/src/Water.cpp`, line 60)**: Removed a redundant `reinterpret_cast<uintptr_t>` on `hook::get_call(callingAddress)` so the project compiles cleanly with MSVC (`windows-2022` / GitHub Actions).

### Verified on Build 3095
- `PopZones` (all 3 patterns) — OK
- `Water::Init` (all 6 pointers + hook installed; LCPP tunnels dry) — OK
- `Mojito FW` — OK

### Known Trade-off
- Rockstar Editor patches for Liberty City are disabled in this build.
