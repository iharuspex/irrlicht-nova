# Upstream Build Baseline

## Overview

This document records the initial build and runtime verification of the original Irrlicht source tree before Irrlicht Nova-specific modernization.

- Upstream version: Irrlicht 1.9.0 alpha
- SVN revision: r6955
- Baseline tag: `upstream-r6955`
- Verification date: 2026-12-29

## Environment

- Operating system: Ubuntu Linux
- Architecture: x86_64
- Kernel: 7.0.0-48-generic
- Desktop session: Wayland
- Windowing backend: X11
- Graphics adapter: AMD Radeon Vega 10
- Graphics driver: Mesa radeonsi
- OpenGL version: 4.6
- GLSL version: 4.6
- Build system: Original GNU Makefiles

## Build results

Both static and shared libraries were successfully built without source code modifications.

| Artifact | Size | Status |
|---|---:|---|
| libIrrlicht.a | 82 MiB | Passed |
| libIrrlicht.so.1.9.0 | 30 MiB | Passed |

Build configuration: Debug.

No compiler warnings were reported by the original build configuration.

## Runtime verification

The original HelloWorld example was successfully executed using:

- OpenGL renderer
- Burning's Video software renderer

Mesh loading, texture loading, window creation, rendering, and application shutdown were verified.

## Shared library

SONAME: `libIrrlicht.so.1.9`

Direct dynamic dependencies:

- libGL.so.1
- libXxf86vm.so.1
- libstdc++.so.6
- libm.so.6
- libc.so.6

Standalone symbol resolution verification is pending.

## Regression tests

The upstream repository contains 74 C++ files in its regression test directory, totaling 10,835 lines of C++ code.

Test infrastructure audit and execution are pending.

## Known limitations

- The Linux device uses X11 rather than native Wayland.
- The original Makefiles reuse object files between static and shared library configurations.
- Build artifacts are generated inside the source tree.
- The OpenGL context profile has not yet been verified.
- Shared library runtime linkage requires additional verification.
- Regression tests have not yet been executed.

## Conclusion

The upstream source tree provides a functional starting point for incremental modernization. No source code fixes were required to establish the initial Linux build baseline.
