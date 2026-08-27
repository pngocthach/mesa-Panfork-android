`Mesa <https://mesa3d.org>`_ - The 3D Graphics Library
======================================================

# All credits -
`@icecream95 (Panfrost dev)`

`@mesa Gpu driver development team`

# Panfrost GPU driver credits without root

`@icecream95 (Panfrost dev)`

```
git clone -b Panfork-kbase --depth 1 https://github.com/anonymususer04/mesa-Panfork-android
cd mesa-Panfork-android
mkdir build
cd build

CFLAGS="-O3" meson -Dgallium-drivers=panfrost,swrast -Dvulkan-drivers= -Dbuildtype=release -Dllvm=disabled -Dprefix=/usr

ninja -j8

ninja install
```
![Screenshot_2024-01-10-16-12-23-027_com termux x11](https://github.com/Saikatsaha1996/mesa-Panfrost-G610/assets/72664192/3e37849b-fca4-4046-b97e-9b592271cfe0)

# Note :- you must disable sys call with `--no-sysvipc` proot loging time..

---

# Mali-G57 (Bifrost v9) bring-up notes

This fork extended to run panfrost on **Mali-G57** (Bifrost v9, MediaTek
Dimensity 820, ARM kbase `/dev/mali0`). The baseline panfork was tuned for
Valhall (G610/G615/G710); bringing it up on Bifrost v9 surfaced a set of
integration fixes.

> Verified on Mali-G57 r1 (Panfrost), Mesa 23.0.0-devel. `glmark2` scenes
> render correctly; `glxgears` ~287 FPS.

## Notable fixes

- **Tiler context for Bifrost v9**: the Valhall-tuned values
  `tiler.hierarchy_mask = 0xFE` and `tiler.state.word1/word3 = 31 / 0x10000000`
  made the Bifrost v9 tiler treat its own state as invalid, producing
  `BASE_JD_EVENT_DATA_INVALID_FAULT (0x58)`. Reverted to the upstream panfrost
  23.0 values (`0xFF`, state = 0). This was the root cause of the pulsar
  hard-fail.
- **Tiler heap base**: removed the fork-only `heap.bottom = base + 64` offset
  that corrupted geometry after fully culled draws (missing faces / single
  corner).
- **AFBC disabled for G57** (`PAN_BASE_QUIRK_NO_AFBC`): this Bifrost AFBC path
  triggers `DATA_INVALID_FAULT`.
- **Kbase JM shim**: serialise submissions with a `jm_submit_lock` and drain
  outstanding atoms before the 8-bit atom IDs wrap, so a new generation never
  aliases a stale in-flight atom.
- **batchsync on by default**: wait once per batch instead of per atom. The
  fully-asynchronous path raced ahead of its data on multi-batch / multi-level
  scenes (mipmap), causing sporadic `0x58 / 0x59 / 0x42` and texture
  corruption. Now serialised; `PAN_MESA_DEBUG` can still override.

## Build

Same as above, e.g.:

```sh
cd mesa-Panfork-android
mkdir build && cd build
CFLAGS="-O3" meson \
  -Dgallium-drivers=panfrost,swrast \
  -Dvulkan-drivers= \
  -Dbuildtype=release \
  -Dllvm=disabled \
  -Dprefix=/opt/panfrost
ninja -j8 && ninja install
```

Then run with the panfrost path on your `LD_LIBRARY_PATH` and
`LIBGL_DRIVERS_PATH`.

## Known limitations

- **Vulkan**: this fork's `panvk` supports only arch 6/7 (Midgard / Bifrost v7).
  Mali-G57 (arch 9) hits `unreachable("Unsupported architecture")`. For Vulkan,
  use the vendor Mali driver via hybris.
- **OpenCL (clover)**: requires LLVM (disabled in the build above) and the
  Bifrost v9 compute path is unverified. Not recommended for now.

## Credits

This fork is based on [tokokudo/panfork](https://github.com/tokokudo/panfork)
and Mesa (MIT). The G57 bring-up work is contributed on top; see commit history
for the individual fixes.
