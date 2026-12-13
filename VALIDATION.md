# D7VK XP validation

Validation is limited to **Kao the Kangaroo**, as requested. This is an experimental fork, not a claim of compatibility with every game or rendering pipeline.

## XP 0.3 (upstream devel after v2.5, DXVK 3.2.1)

XP 0.3 replays the fork's changes, including the unreleased XP 0.2.1 fixes, on upstream D7VK `devel` `74eb356e1`. All game runs used temporary copies of the games in throwaway Wine prefixes inside a headless `gamescope` session, so nothing was shown on the real desktop. 32-bit build, RADV / Mesa, Wine mode emulation (`EmulateModeset=Y`) on, real fullscreen.

### Build and source checks

Both architectures build all six DLLs with LLVM-MinGW 20261006 / Clang 23.1.3 without errors. The graphics-options unit test passes under Wine in both architectures. An independent review compared every fork change on the old and new base (`git range-diff`): all fork hunks are present; the differences are upstream whitespace, moved code and the rename of the wrapped DirectDraw object member. Upstream's new mode options (32-bit mode masking, 8-bit mode reporting, alternate mode ordering) do not overlap the fork's resolution and refresh overrides.

### Game checks

| Check | Wine | Result |
| --- | --- | --- |
| `EnumSurfaces` reproducer (CANBECREATED through IDirectDraw7/4/1, DOESEXIST, cancel, callback returning 2) | 11.21 | Output identical to Wine's own ddraw. Upstream D7VK still crashes here. |
| Roller Coaster World (D3D7), 1920×1440×32, `d7vk.msaa = 8`, `d7vk.filtering = 16` | 11.21, 11.23 | Full-height 4:3 title menu, 1920×1440 back buffer, 8-sample attachments, no errors. |
| Roller Coaster World, same with `d7vk.resolution = 2x`, MSAA 4, generated bilinear mips | 11.23 | Menu renders; 1920×1440 logical → 3840×2880 physical. |
| Roller Coaster World 2 (D3D7), same as the first row plus `ddraw.supportBumpFormats = False` | 11.21, 11.23 | Title menu with correct colours; with the default `True` the colours are wrong (also under Wine's own ddraw). No errors. |
| Roller Coaster World 3D (D3D8 through the bundled `d3d8.dll` + `d3d9.dll`), 1920×1440×16, MSAA 8, AF 16 | 11.23 | Title menu identical to Wine's own d3d8/d3d9; 8-sample attachments and AF16 sampler state. With `d7vk.resolution = 2x` and MSAA 4: 3840×2880 physical, 4-sample attachments. |

### Limits of the 0.3 validation

- Kao the Kangaroo, the game earlier releases were validated with, could not be tested: the GOG install used before has been removed, and the retail copy's CD protection (LaserLock checks in `Kaodll32.dll`) cannot be satisfied under Wine.
- Only title menus were reached; in-game 3D (building or riding a coaster) was not exercised.
- No run on the real KDE desktop, the x64 build was compiled but not run, and there was no Windows test.

## XP 0.2.1 (test build, never released)


XP 0.2.1 adds the `EnumSurfaces` NULL-surface fix and the `ddraw.supportBumpFormats` option to XP 0.2. All runs below used test build `xp-0.2-1-gd6bebf6fb+` (the final 0.2.1 source), 32-bit, Lutris Wine 11.21 on RADV / Mesa 26.2.7, in a headless `gamescope` session on temporary copies of the games, so nothing was shown on the real desktop.

| Check | Result |
| --- | --- |
| Reproducer calling `EnumSurfaces(DDENUMSURFACES_CANBECREATED \| DDENUMSURFACES_MATCH)` through IDirectDraw7, 4 and 1, plus `DOESEXIST`, a cancel after the first entry and a callback returning 2 | XP 0.2 crashes on the first call (NULL read in the `DDraw7Surface` constructor). The 0.2.1 build gives output identical to Wine's own ddraw for every case. |
| Roller Coaster World (DDraw7/D3D7, RenderWare): 1920×1440×32 set in `data/setup.bin`, Wine `EmulateModeset=Y`, real fullscreen, `d7vk.msaa = 8`, `d7vk.filtering = 16` | No crash. Full-height 4:3 title menu, 1920×1440 X8R8G8B8 with 8-sample attachments, no errors logged. |
| Roller Coaster World 2, same setup plus `ddraw.supportBumpFormats = False` | No crash. Title menu with correct colours (with the default `True` the menu art shows swapped/wrapped colours, also under Wine's own ddraw). 8-sample attachments, no errors logged. |
| Kao the Kangaroo, preset settings (2560×1440, MSAA8, AF16) | Menu, save map, level and movement unchanged from XP 0.2; no errors logged. |

Findings that led to the documentation changes: with `d7vk.resolution` set, the automatically enabled `ddraw.backBufferResize` shows only an enlarged part of these menus (huge cursor on a blank background); without it and without mode emulation the menu stays small in one corner, with Wine's own ddraw as well.

### Limits of the 0.2.1 test build validation

Only the title menus of both Roller Coaster World games were reached; building or riding a coaster (in-game 3D) was not exercised, and the games were not run on the real KDE desktop by this validation. `ddraw.supportBumpFormats = False` was checked only for Roller Coaster World 2 and 1. The x64 build was compiled, not run. No Windows test.

## XP 0.2 (upstream v2.5 sync)

XP 0.2 replays the fork's changes on upstream D7VK v2.5 (`9fb6a2d50`). The checks below were repeated on that source; the XP 0.1 results further down were obtained on the older base and are kept as history, not as proof for 0.2.

### Environment

- AMD Radeon RX 6700 XT, RADV / Mesa 26.2.7; Lutris Wine 11.15 amd64 runner.
- Headless `gamescope` 3.16.31 session with its own Xwayland and a 2560×1440 Wine virtual desktop, so nothing was displayed on or sent to the real desktop. Input through XTEST, screenshots through X11 `GetImage`.
- A temporary copy of the 32-bit game (D3D6 renderer, application configuration 1920×1080 windowed) in a throwaway Wine prefix. The installed game, its prefix, configuration and saves were not touched.
- LLVM-MinGW 20261006 / Clang 23.1.3; release builds for x86 and x64.

### Build and source checks

Both architectures build `ddraw.dll`, `d3d8.dll`, `d3d9.dll`, `d3d10core.dll`, `d3d11.dll` and `dxgi.dll` from the synced source. The graphics-options unit test passes under Wine in both architectures. `git diff --check` and `bash -n package-release.sh` pass. A patch-level comparison (`git range-diff`) of the original XP 0.1 commit against the replayed commit shows every added line carried over, apart from the conflict resolutions listed in [CHANGELOG-XP.md](CHANGELOG-XP.md).

### Game checks

| Path / settings | Observed result |
| --- | --- |
| DDraw → Vulkan; no `d7vk.*` settings | Intro skips, main menu renders at the application's 1920×1080. No override lines and no errors in the log. |
| DDraw; 2560×1440, MSAA8, AF16 (the Kao preset) | Main menu, save-selection map and a loaded level render; movement and jumping respond. Log shows 1920×1080 logical → 2560×1440 physical, 8-sample color/depth attachments and AF16 sampler state. No errors logged. |
| DDraw; bilinear mip generation, MSAA4, depth32, preserve point filtering | Menu renders. Log confirms 4 samples and 27 added mip tails, including 256×256 textures extended from 1 to 9 levels. |
| DDraw; point mip generation, MSAA2, 2× resolution, forced vSync, depth24 | Menu renders. Log shows 3840×2160 rasterization, 2-sample attachments and FIFO presentation (the other runs use IMMEDIATE). Minimum-24-bit depth uses D32 on this GPU. |
| DDraw; forced centered window, MSAA off, 3× resolution, point filtering, mipmapping disabled | Complete menu in a decorated 1920×1080 window centered on the 2560×1440 desktop. Log shows 5760×3240 single-sample attachments and the point-filter override. |
| dgVoodoo 2.87.5 with its resolution/AA/filter overrides disabled → this fork's D3D11/DXGI; 2560×1440, MSAA8, AF16, depth32, bilinear mip generation | The animated intro scene renders in its window; the Escape key did not skip it in this run, so the menu was not reached on this path. Log confirms 8× attachment MSAA with resolved shader views, AF16 samplers, 32-bit depth, 2560×1440 scene scaling and 175 generated mip tails. The only errors are DXGI EDID/colorimetry messages, expected without a monitor. |

### Limits of the 0.2 validation

Only the 32-bit game was run; the x64 DLLs and the D3D8/9/10 frontends were compiled, not exercised. The run is a short smoke test (intro skip, main menu, save map, one level, a few seconds of movement), not a playthrough or benchmark. Because the session is headless and uses a Wine virtual desktop, exclusive fullscreen, the refresh-rate override, real monitor mode switching and behaviour on the KDE Wayland desktop were **not** re-tested for 0.2. Upstream's new adapter-group and arm64x paths were not exercised. No Windows runtime test.

## XP 0.1

### Environment

- Linux KDE Wayland/Xwayland; AMD Radeon RX 6700 XT.
- RADV, Mesa 26.2.4; Lutris Wine 11.15 amd64 runner.
- 32-bit Kao, D3D6 renderer, application configuration 1920×1080.
- Upstream source base: `d5388d4b7` from WinterSnowfall/d7vk.
- LLVM-MinGW 20261006 / Clang 23.1.3; release builds for x86 and x64.

### Build and source checks

Both architectures build `ddraw.dll`, `d3d8.dll`, `d3d9.dll`, `d3d10core.dll`, `d3d11.dll`, and `dxgi.dll`. PE architectures and exports were checked against the module definitions. Imports require Windows/UCRT libraries, with no separate MinGW C++ or threading runtime DLLs. D3D8 uses the included D3D9 DLL; D3D10Core uses D3D11 and DXGI.

The graphics-options test passes under Wine in both architectures. It checks application defaults, malformed/oversized configuration, all sampler override modes, point-sampler preservation, mip disabling, generated mip availability, and modern screen-relative attachment selection. `git diff --check` and `bash -n package-release.sh` pass. Existing compiler warnings remain; the builds do not use `-Werror`.

### Game checks

| Path / settings | Observed result |
| --- | --- |
| Original dgVoodoo 2.87.5 fixed + DXVK 3.1.1 | Baseline starts and displays the animated scene at 2560×1440. Original configuration requests 8× MSAA and AF16. |
| This fork's DDraw → Vulkan; 2560×1440, MSAA8, AF16 | Intro, main menu, save-selection map and a loaded snow level render. Movement and jumping respond. Logs show 1920×1080 logical resources and viewport → 2560×1440 physical, matching 8-sample color/depth attachments and AF16 sampler state. |
| DDraw; bilinear mip generation, MSAA4, depth32, preserve point filtering | Menu renders, clean exit. Log confirms 4 samples and added mip tails, including 256×256 textures extended from 1 to 9 levels. |
| DDraw; point mip generation, MSAA2, 2× resolution, forced vSync | Menu renders. Logs show 3840×2160 rasterization, 2-sample attachments and FIFO presentation. Minimum-24-bit depth uses D32 on this GPU. |
| DDraw; 3× and 4× resolution with MSAA2 | Menus render at 5760×3240 and 7680×4320 internally. The 4× case also exercises bilinear filtering and disabled mipmapping. |
| DDraw; MSAA off, custom resolution and 3× resolution | Complete menus render and exit cleanly. The 3× case also exercises forced point filtering and disabled mipmapping. |
| DDraw; forced centered window | Complete menu fits a 1920×1080 decorated client, centered at (320, 193) on the 2560×1440 desktop. Win32 and X11 geometry agree; Wine's fullscreen flag is cleared. |
| Original dgVoodoo with its resolution/AA/filter overrides disabled → this fork's D3D11/DXGI | Menu renders with this fork applying 2560×1440, MSAA8, AF16, depth32 and bilinear mip generation. Logs confirm multisampled attachments, resolved shader views and generated mip tails. |

The temporary D3D11 test uses the **same game**, not another title. Its original dgVoodoo configuration and DXVK DLLs are restored afterward. The final installed renderer is this fork's standalone DDraw DLL.

### Fixes found through testing

- Present-timing initialization could crash inside Wine's native query even without graphics overrides. Timing is now opt-in, with additional initialization fallback checks.
- A legacy surface copy could write 1440 physical rows into a 1080-row CPU buffer. Transfers are bounded by both surface descriptions.
- Depth/stencil scaling required separate aspect transfers, depth/stencil attachment shaders on formats without native blit support, and an MSAA-aware resolve/broadcast path. This also fixes missing scene geometry when MSAA is off.
- Modern render-target texture atlases using integer texel addressing were corrupted by unconditional scaling. Screen-aspect matching preserves these unrelated textures while scaling scene attachments.
- Wine's native DirectDraw uses a separate per-window fullscreen presentation rectangle; forced window mode must clear that state in addition to changing Win32 window styles.

### Limits of this validation

Only the 32-bit game was exercised; x64 and the other API frontends were compiled and reviewed. This is not a full campaign playthrough or a performance benchmark. There was no physical monitor refresh-rate measurement on the Wayland compositor and no Windows runtime test.

Unsupported mip-generation formats retain their original chains. Shared, sparse/tiled, CPU-accessible, UAV and application-authored multi-mip attachments can retain their original layout. Mixed incompatible attachments, shader integer texel coordinates, and unusual post-processing pipelines can still require application-specific work. Existing shader-visible multisample resources keep enough samples for the application's literal sample indices, including when a lower override is requested. See the README for the supported configuration and deployment combinations.

Local test logs and screenshots are retained in `.local/evidence/` and excluded from Git, along with backups and proprietary game/wrapper files. The repository and binary package contain no game assets or dgVoodoo binaries.
