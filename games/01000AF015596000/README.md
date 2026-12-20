# Pocky & Rocky Reshrined (`01000AF015596000`)

Update 1.0.1 (`v65536`) over the base game, SDK 12.3.9. Unity 2020.3.17f1 (IL2CPP) with FMOD on NVN. Modules `main`, `subsdk0` (`NintendoSDK_movie`), and `sdk`.

## Status

- Plays on Android through the title screen, menus, story cutscenes, stage gameplay, controller input, and transactional saves (`MySaveData`).
- Frame rate (Game owned): **60 fps** (`59.5`--`60.0 fps` on `59.53 Hz` panel, `present_interval 1`) at 1080p.
- Audio runs cleanly at 48 kHz with 0 underruns across 292,000+ callbacks.
- Memory peak: `930 MiB` resident footprint (`1.03 GB` alias region mapped under `3.21 GB` limit).
- All 4,134 Vulkan shaders (`5,249` SPIR-V modules) compile cleanly with 0 failed pipelines (`94` graphics + `100` compute pipelines built in-session; `2,021` shader part programs prepared in `5.4 s` cold start, `0.2 s` warm cache).

## Tested on

- **Retroid Pocket 6** (Snapdragon 8 Gen 2, Adreno 740, 12 GB RAM, Android 13 / SDK 33, Docked 1080p, `sgsr1`):
  - **Turnip-8Gen3-Peanuts-2648b2059f** (`Mesa 27.0.0-devel git-2648b2059f`, Vulkan `1.4.367`, `peanuts-native-0.2.1-dev`, commit `0bc72ec3299f`): 18.3-minute cold-start run (`65,700+` frames) and 9.4-minute warm-cache run (`33,616+` frames) covering boot, story scenes, gameplay, and 5 atomic `MySaveData` commits with 0 crashes and 0 graphical issues.

## Builds

- `v65536` (`1.0.1`): `main=318a1ac4220823c0bd979635becb550b`, `subsdk0=be1ee79a9968a35a6b63fc8f1036a6d4`, `sdk=e8cdceb1e77a8465fe20f21928e8d296` (4,134 shaders in `Data/sharedassets1.resource` / `Data/*.assets` and `main`).

## Open

- Base `1.0.0` (`v0`) build IDs, Qualcomm system driver validation, and iOS / macOS runtime validation.

<!-- games table row: sdk=11.4.0 | engine=Unity -->
