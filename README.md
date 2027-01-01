# OintPanVK — Universal Mali / MediaTek PanVK Driver Pack

Ready-to-import **Adrenotools `.zip`** package of **Mesa PanVK Zenith v27.0.0 (`mali_kbase` / `/dev/mali0`)** for ARM Mali / MediaTek Android devices (Mali-G57, Valhall, Bifrost), tested on **Redmi Note 15 Pro 4G (Helio G200-Ultra / Mali-G57 MC2, Android 16)**.

## Compatible Emulators & Launchers
- **Windows on Android:** [OintNT](https://github.com/ervinnasiri-99/OintNT), Winlator Cmod, Winlator Ludashi, Bannerlator, GameNative
- **PS3:** RPCSX / ARMSX3
- **PS2:** ARMSX2
- **Switch:** Eden (bypass Mali warning)
- **GameCube / Wii:** Dolphin
- **PS Vita:** Vita3K+
- **PSP:** PPSSPP 2.0+ (`Settings > Tools > Developer tools > Install custom driver`)

## Key Discovery for Mali-G57 (`JM arch==9`): `PANVK_KBASE_IMPORT_SYNC=0`
When profiling Mali-G57 MC2 (`mt6789`) under `simpleperf`, PanVK JM v9's whole-buffer `DMA_BUF_IOCTL_SYNC` on every `vkQueueSubmit` caused an **`89.18%` CPU stall in `__pi_dcache_clean_poc`**.

For hosts that already manage dirty-span cache coherence (like **OintNT**), setting:
```bash
PANVK_KBASE_IMPORT_SYNC=0
```
eliminated `__pi_dcache_clean_poc` completely (`89.18% -> 0.00%`) and boosted live 3D gameplay on **Helio G200 / Mali-G57 MC2** from `32–56 FPS` to **`117.5 FPS`** (120 Hz cap), and *SuperTuxKart 1.5* (720p) to **`105.25 FPS`** (beating Stock Mali `v1.r54p1` at `77.74 FPS`).

> **Warning for MediaTek `mt6789` / Mali-G57:** Do **not** force `POCKETNT_GPU_MEMORY=imported` (dma-buf heap import) on `mali_kbase_mt6789_a16w_jm.ko` — it can trigger a kernel panic. Keep default exported memory.

## Credits
- **[Mesa 3D Panfrost / PanVK](https://docs.mesa3d.org/drivers/panfrost.html)** — upstream open-source Mali Vulkan driver
- **[zenithblue-oss/panvk-kbase-android](https://github.com/zenithblue-oss/panvk-kbase-android)** — Android `mali_kbase` port and Zenith v27.0.0 build
- **[OintNT](https://github.com/ervinnasiri-99/OintNT)** — Windows-on-Android fork with built-in PanVK support