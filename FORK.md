# Fork: eye-tracked foveated rendering on Linux (Steam Frame)

This branch (`layered-swapchain`) is a small change to openRBRVR 3.0.1 (upstream e424931). With it, Valve's
foveation layer can give Richard Burns Rally eye-tracked foveated rendering on the Steam Frame. The game runs under
SteamOS on ARM64 through FEX and Proton/DXVK, and the GPU driver is Turnip (Mesa). It is not a PR yet.

Result on the Frame, 2160 px per eye, multiview, foveation `hi`: a steady 72 fps on a real stage, where the same
settings without foveation drop to about 54 fps. The sharp area follows the eyes (tested worn, on a real drive).

## The change

Upstream draws each eye into its own D3D11 texture and copies each one into its own OpenXR swapchain
(`arraySize = 1`). SteamVR's foveation layer (`VK_LAYER_VALVE_fdm_injection`) only attaches a per-eye fragment density
map when the app renders into a layered image, one layer per eye. That is what multiview needs, so with two separate
swapchains it never foveates.

With `multiViewRendering = true` in any graphics profile and two views (not quad views), the fork:

- creates **one** eye swapchain with `arraySize = 2` instead of two swapchains;
- points each eye's `XrCompositionLayerProjectionView` at swapchain 0 with `imageArrayIndex = eye`;
- copies each eye's shared texture into subresource `eye` of that one image, in `copy_swapchain_images`.

Nothing changes when multiview is off or quad views are on. The diff is about 17 lines in `src/OpenXR.cpp` and
`src/OpenXR.hpp`.

## Building

As upstream: Zig 0.16.0 and `glslangValidator` on `PATH`. Zig cross-compiles to Windows, so it builds natively on an
ARM64 Linux host (tested on the Steam Frame):

```sh
zig build --release=fast --prefix /some/out/dir
```

Install **only** `Plugins/openRBRVR.dll` from the output into the game's `Plugins/` folder. Keep RSF's own
`d3d9.dll`: the RSF launcher turns openRBRVR off if it doesn't recognize the `d3d9.dll`.

## Setup outside this repo

The plugin alone is not enough. These pieces live in a separate setup repo (`rbr-setup`, private for now):

- **Valve's foveation layer**, `FDM_DEBUG=enable,hi,yflip`. The `yflip` matters: RBR draws with a negative viewport
  height, so without it the sharp area moves the opposite way vertically (down when you look up).
- `multiViewRendering = true` in `openRBRVR.toml`.
- DXVK `dxvk.tilerMode=False` while foveated: with tiler mode on, the cockpit draws black outside the sharp area.
- Unset `TU_AUTOTUNE_FLAGS` (Steam's launch wrapper sets `preempt_optimize`, which made RBR's GPU work about 3x slower).
- FEX `SMCChecks=none` for `RichardBurnsRally_SSE.exe` only (the RSF .NET launcher hangs with it).

## Known issues

- One GPU fault followed by a SteamVR restart, 0.8 s after the Steam menu was opened over the game. Not reproduced;
  the fork is not proven to be the cause.
- Some loading freezes, seen at similar rates with and without the fork.
