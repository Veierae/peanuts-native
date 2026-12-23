# Endless Ocean Luminous

Switch base `1.0.0` (`010067B017588000`), SDK 17.5.0. NintendoWare Bezel Engine 2.x on NVN.

## Status

- **Retroid Pocket 6 (Snapdragon 8 Gen 2, Adreno 740, Turnip 2648b2059f):** Playable at locked 29.8 FPS (30 Hz cap, 0 dropped frames) in both Handheld (1280x720) and Docked (1920x1080) modes across the Main Lobby, Sea 1-1, and Sea 1-2.
- **Shaders:** 2,868 validated Vulkan shaders (`10` compute, `12` geometry, `1,982` pixel, `864` vertex) extracted from `main` and RomFS `.bea` archives (`packer/shader_split.py`).
- **Performance tuning:** `game_env` sets `DM_VK_SB_GW=0` and `DM_VK_SB_UNBOUNDED=0` to prevent per-draw RW-SSBO GPU-write list bloat and full-range sparse virtual-pool scans in the Main Lobby (lifting Main Lobby from ~3 FPS to 29.8 FPS).

<!-- games table row: sdk=17.5.0 | engine=NintendoWare Bezel Engine 2.x -->
