# Building ElegooSlicer on Gentoo (GCC 14/15, CMake 4.x)

This document captures every adjustment required to compile **ElegooSlicer** from
source on **Gentoo Linux** with a modern toolchain. The stock `build_linux.sh`
flow targets Debian/Ubuntu/Arch/Fedora and assumes an older GCC/CMake, so several
fixes are needed for Gentoo + GCC 14/15 + CMake 4.3.x.

> **Result:** a working binary at `build/src/Release/elegoo-slicer`
> (dynamically linked, webview backed by `libwebkit2gtk-4.1` + `libsoup-3.0`).
> First confirmed: 2026-06-22.

---

## 1. Target environment

| Component | Version used |
|-----------|--------------|
| OS        | Gentoo Linux |
| Compiler  | GCC 14 / 15  |
| CMake     | 4.3.3        |
| Toolkit   | GTK3 + WebKit2GTK 4.1 |

The build has two phases, driven by `./build_linux.sh`:

1. `./build_linux.sh -d` — builds the **bundled dependencies** into
   `deps/build/destdir/usr/local/`.
2. `./build_linux.sh -s` — configures and builds the **slicer** against those deps.

---

## 2. System packages (Portage)

Dependencies are managed manually via Portage (the Gentoo descriptor does not
auto-install them — see §3.1). Install at least:

```bash
# Build tools
sudo emerge -av dev-build/cmake dev-build/ninja dev-vcs/git-lfs

# Desktop / GUI stack (GTK3)
sudo emerge -av x11-libs/gtk+:3 media-libs/glew app-crypt/libsecret \
                 media-libs/mesa media-libs/gstreamer media-plugins/gst-plugins-*

# CRITICAL: GTK3 WebKit2 backend for wxWidgets webview
sudo emerge -av "net-libs/webkit-gtk:4.1"
```

### ⚠️ `net-libs/webkit-gtk:4.1` is mandatory

wxWidgets' webview component needs the **GTK3** WebKit2 backend, provided by
pkg-config module `webkit2gtk-4.1` (Gentoo **slot 4.1**, e.g. `webkit-gtk-2.52.3-r411`).

- Slot **6** (`webkitgtk-6.0`, the GTK4 WebKit) does **not** satisfy it.
- Without slot 4.1, wxWidgets silently configures with `wxUSE_WEBVIEW=OFF`
  (`WEBKIT2_INCLUDE_DIR-NOTFOUND`), so `libwx_gtk3u_webview-3.1.a` is never built,
  and the **final slicer link fails** with a missing-library error.
- `libsoup:3.0` is pulled in as a dependency and is also required.

If you build wxWidgets *before* installing slot 4.1, you must force the wx dep to
reconfigure afterwards — see §5.

---

## 3. Special adjustments

All five adjustments below are legitimate upstream-PR material for
Gentoo / modern-toolchain support.

### 3.1 `build_linux.sh` — os-release parsing + Gentoo descriptor

Gentoo's `/etc/os-release` uses **single quotes**: `ID='gentoo'`. The parser only
strips double quotes, so `DISTRIBUTION` becomes the literal string `'gentoo'`
(with quotes) and the script looks for a file literally named `'gentoo'`.

**Fix** — strip single quotes too (`build_linux.sh`, ~lines 131–132):

```diff
-DISTRIBUTION=$(awk -F= '/^ID=/ {print $2}' /etc/os-release | tr -d '"')
-DISTRIBUTION_LIKE=$(awk -F= '/^ID_LIKE=/ {print $2}' /etc/os-release | tr -d '"')
+DISTRIBUTION=$(awk -F= '/^ID=/ {print $2}' /etc/os-release | tr -d "\"'")
+DISTRIBUTION_LIKE=$(awk -F= '/^ID_LIKE=/ {print $2}' /etc/os-release | tr -d "\"'")
```

**Create** `scripts/linux.d/gentoo` (the per-distro dependency descriptor):

```bash
#!/bin/bash
# Minimal Gentoo dependency descriptor for ElegooSlicer build_linux.sh
# Dependencies are managed via Portage; this file just signals their presence.

FOUND_GTK3=$(pkg-config --exists gtk+-3.0 && echo 1)
FOUND_GTK3_DEV=$(pkg-config --exists gtk+-3.0 && echo 1)

if [ -n "${UPDATE_LIB}" ]; then
    echo "On Gentoo, install dependencies via emerge (see comments in this file)."
    echo "Skipping automatic package installation."
fi
```

> **Cleanup:** delete the stop-gap file literally named `scripts/linux.d/'gentoo'`
> (created before the parser fix) — `rm "scripts/linux.d/'gentoo'"`. Once the
> parser strips single quotes, only the normally-named `gentoo` file is used.

### 3.2 elegoolink — missing `<algorithm>` (GCC 14/15)

`elegoo-link`'s `include/events/event_system.h` calls `std::find_if` without
including `<algorithm>`. Older GCC pulled it in transitively; GCC 14/15 do not, so
the build fails with `'find_if' is not a member of 'std'`.

elegoolink is an `ExternalProject`, so editing the extracted source is reverted on
every re-run. The durable fix is a `PATCH_COMMAND`.

**Create** `deps/elegoolink/0001-gcc14-missing-algorithm-include.patch`:

```diff
diff --git a/include/events/event_system.h b/include/events/event_system.h
--- a/include/events/event_system.h
+++ b/include/events/event_system.h
@@ -1,4 +1,5 @@
 #pragma once
+#include <algorithm>
 
 #include <functional>
 #include <unordered_map>
```

**Wire it in** `deps/elegoolink/elegoolink.cmake` (after `GIT_TAG`):

```cmake
    GIT_REPOSITORY      https://github.com/ELEGOO-3D/elegoo-link.git
    GIT_TAG             v1.0.0

    PATCH_COMMAND git apply --verbose --ignore-space-change --whitespace=fix ${CMAKE_CURRENT_LIST_DIR}/0001-gcc14-missing-algorithm-include.patch
```

This matches the convention already used by OpenVDB / CGAL / OCCT in `deps/`.

### 3.3 nlohmann/json version clash — `PrinterNetworkInfo.hpp`

If a system `nlohmann/json` (e.g. `/usr/include/nlohmann`, v3.12) is installed, it
collides with the bundled copy (`deps_src/nlohmann`, v3.10.4). `PrinterNetworkInfo.hpp`
used `#include "../nlohmann/json.hpp"` — but `src/nlohmann/` does not exist, so the
top-level header resolved to the **system** v3.12 while its sub-includes resolved to
the **bundled** v3.10.4. The result is ~400 errors: `reference to 'detail' is
ambiguous`, `incomplete type 'const nlohmann::json'`, etc.

**Fix** (`src/libslic3r/PrinterNetworkInfo.hpp`, line 7) — match the include style
used by the other 8 files in `src/libslic3r`, which resolves to the bundled copy via
`-isystem deps_src`:

```diff
-#include "../nlohmann/json.hpp"
+#include "nlohmann/json.hpp"
```

### 3.4 Static libcurl needs `libzstd` at link time

The bundled static `libcurl.a` is built with zstd content-encoding, so it references
`ZSTD_decompressStream` / `ZSTD_isError`, but zstd is not on the slicer's link line.
This surfaces as undefined-reference link errors on the final executable.

**Fix** (top-level `CMakeLists.txt`, in the Linux static-curl block, ~line 612,
alongside the existing `OPENSSL_LIBRARIES` line):

```cmake
        target_link_libraries(libcurl INTERFACE ${OPENSSL_LIBRARIES})
        # The bundled static libcurl is built with zstd content-encoding support and
        # references libzstd symbols (ZSTD_decompressStream, ZSTD_isError). Link the
        # system libzstd dynamically so the final executable link resolves them.
        find_library(ZSTD_LIBRARY NAMES zstd)
        if (ZSTD_LIBRARY)
            target_link_libraries(libcurl INTERFACE ${ZSTD_LIBRARY})
        endif()
```

### 3.5 Static OpenVDB needs `Blosc::blosc` on the link line

The bundled `FindOpenVDB.cmake` records Blosc only via
`IMPORTED_LINK_DEPENDENT_LIBRARIES` — a property that applies to **runtime**
resolution of a *shared* OpenVDB. The bundled OpenVDB is **static** (`libopenvdb.a`),
so the blosc objects never reach the link line and `blosc_*` symbols go unresolved
on the final executable (`blosc_compress_ctx`, `blosc_init`, …).

**Fix** (top-level `CMakeLists.txt`, inside `if(OpenVDB_FOUND)`, after the
`slic3r_remap_configs(Blosc::blosc …)` line):

```cmake
    slic3r_remap_configs(Blosc::blosc RelWithDebInfo Release)
    # The bundled OpenVDB find module records Blosc only as an
    # IMPORTED_LINK_DEPENDENT_LIBRARIES entry, which applies to runtime resolution
    # of a *shared* OpenVDB. The bundled OpenVDB is static (libopenvdb.a), so the
    # blosc objects never reach the link line and blosc_* symbols go unresolved.
    # Add Blosc to OpenVDB's link interface so every consumer links it after openvdb.
    if (TARGET Blosc::blosc)
        target_link_libraries(OpenVDB::openvdb INTERFACE Blosc::blosc)
    endif ()
```

> **General pattern (3.4 + 3.5):** bundled *static* libs don't propagate their
> transitive deps onto the static link line. Add the missing dep explicitly to the
> consuming `INTERFACE` target, ordered **after** the dependent library.

---

## 4. Required environment variables

CMake 4.x and Gentoo's lib64 layout require these overrides.

```bash
# CMake 4.x removed compatibility with cmake_minimum_required < 3.5, which several
# bundled deps (e.g. wxWidgets) still request. This env var lets them configure.
export CMAKE_POLICY_VERSION_MINIMUM=3.5

# Gentoo installs cmake configs under lib64 (OpenVDB) and lib (elegoolink), not where
# the build probes by default — point the slicer config at the right locations.
export ELEGOO_EXTRA_BUILD_ARGS="-DOPENVDB_FIND_MODULE_PATH=$PWD/deps/build/destdir/usr/local/lib64/cmake/OpenVDB -Delegoolink_DIR=$PWD/deps/build/destdir/usr/local/lib/cmake/elegoolink"
```

- `CMAKE_POLICY_VERSION_MINIMUM=3.5` should be exported for **both** `-d` and `-s`
  when building from scratch with CMake 4.x (many bundled deps trip the policy
  check, not just wxWidgets).
- `ELEGOO_EXTRA_BUILD_ARGS` is appended by `build_linux.sh` to the slicer's cmake
  invocation, so it only matters for the `-s` phase.

---

## 5. Build procedure

```bash
cd /path/to/ElegooSlicer
export CMAKE_POLICY_VERSION_MINIMUM=3.5

# Phase 1: bundled dependencies (only needed once, or after dep changes)
./build_linux.sh -d

# Phase 2: the slicer
export ELEGOO_EXTRA_BUILD_ARGS="-DOPENVDB_FIND_MODULE_PATH=$PWD/deps/build/destdir/usr/local/lib64/cmake/OpenVDB -Delegoolink_DIR=$PWD/deps/build/destdir/usr/local/lib/cmake/elegoolink"
./build_linux.sh -s
```

### Forcing a wxWidgets rebuild (if webkit-gtk:4.1 was installed late)

If wxWidgets was already built without webview (no `libwx_gtk3u_webview-3.1.a`),
install `net-libs/webkit-gtk:4.1`, then invalidate and rebuild just that dep:

```bash
STAMP=deps/build/dep_wxWidgets-prefix/src/dep_wxWidgets-stamp
BUILD=deps/build/dep_wxWidgets-prefix/src/dep_wxWidgets-build
rm -f "$STAMP"/dep_wxWidgets-{configure,build,install,done} "$BUILD/CMakeCache.txt"

export CMAKE_POLICY_VERSION_MINIMUM=3.5
cmake --build deps/build --target dep_wxWidgets
```

Verify the webview library now exists:

```bash
ls -la deps/build/destdir/usr/local/lib/libwx_gtk3u_webview-3.1.a
```

---

## 6. Verification

```bash
# Binary exists and is a complete ELF executable
file build/src/Release/elegoo-slicer

# No unresolved shared libraries
ldd build/src/Release/elegoo-slicer | grep -i 'not found'   # (expect: no output)

# Webview backend is linked
ldd build/src/Release/elegoo-slicer | grep -iE 'webkit|soup'
#   libsoup-3.0.so.0       => /usr/lib64/libsoup-3.0.so.0
#   libwebkit2gtk-4.1.so.0 => /usr/lib64/libwebkit2gtk-4.1.so.0
```

---

## 7. Summary of changed/added files

| File | Change |
|------|--------|
| `build_linux.sh` | Strip single quotes from `ID=` / `ID_LIKE=` (§3.1) |
| `scripts/linux.d/gentoo` | New Gentoo dependency descriptor (§3.1) |
| `deps/elegoolink/0001-gcc14-missing-algorithm-include.patch` | New patch adding `<algorithm>` (§3.2) |
| `deps/elegoolink/elegoolink.cmake` | Add `PATCH_COMMAND` for the patch (§3.2) |
| `src/libslic3r/PrinterNetworkInfo.hpp` | Use bundled-nlohmann include form (§3.3) |
| `CMakeLists.txt` | Link `libzstd` into the `libcurl` interface (§3.4) |
| `CMakeLists.txt` | Link `Blosc::blosc` into the `OpenVDB::openvdb` interface (§3.5) |

**Remove:** `scripts/linux.d/'gentoo'` (stop-gap, superseded by the parser fix).

---

## 8. Running the app

After a successful build:

```bash
cd /path/to/ElegooSlicer
./build/src/Release/elegoo-slicer
```

- Run it with the **full path from the repo root** (as above). The binary locates
  its assets via a relative path that lands on `build/resources` (a symlink to the
  repo's `resources/`); launching from inside `build/src/Release/` breaks that lookup.
- No `LD_LIBRARY_PATH` is needed — the bundled deps and Agora libraries are baked
  into the binary's RUNPATH.
- Benign `Gtk-CRITICAL` / `Cannot register URI scheme` warnings on stderr are normal
  for this wxGTK-based app and do not affect functionality.

To build a portable, self-contained `.AppImage`:

```bash
cd build/src/Release && ./build_linux_image.sh
```

---

## 9. Updating from upstream (fork workflow)

This repo is maintained as a fork so upstream ELEGOO-3D changes can be pulled in and
rebuilt. The changes in §3 live on a dedicated branch (`gentoo-build`); `main` stays a
clean mirror of upstream.

**Remote layout** (`git remote -v`):

| Remote | Points to | Used for |
|--------|-----------|----------|
| `origin` | your fork (`github.com/<you>/ElegooSlicer`) | pushing your work |
| `upstream` | `github.com/ELEGOO-3D/ElegooSlicer` | pulling new changes |

First-time setup (if cloning fresh):

```bash
gh repo fork ELEGOO-3D/ElegooSlicer --clone=false      # create your fork
git remote rename origin upstream
git remote add origin git@github.com:<you>/ElegooSlicer.git
```

**Pull in new upstream changes and rebuild:**

```bash
git fetch upstream
git checkout gentoo-build
git rebase upstream/main          # replay the §3 changes on top of latest upstream
# resolve any conflicts (most likely only in CMakeLists.txt / build_linux.sh)
git push --force-with-lease       # update your fork's branch

# rebuild (see §4–§5)
export CMAKE_POLICY_VERSION_MINIMUM=3.5
export ELEGOO_EXTRA_BUILD_ARGS="-DOPENVDB_FIND_MODULE_PATH=$PWD/deps/build/destdir/usr/local/lib64/cmake/OpenVDB -Delegoolink_DIR=$PWD/deps/build/destdir/usr/local/lib/cmake/elegoolink"
./build_linux.sh -d               # only if bundled deps changed upstream
./build_linux.sh -s
```

> **Tip:** If a fix from §3 gets merged upstream, drop it from `gentoo-build` during
> the next rebase — upstream then carries it and your branch shrinks to the
> still-needed Gentoo-specific bits.
