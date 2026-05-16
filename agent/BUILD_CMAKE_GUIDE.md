# CMake Build Guide for Cross-platform Embedded Firmware

## Goal

Use CMake targets and toolchain files to support multiple platforms with minimal source-level macros.

## Preferred structure

```text
cmake/
  toolchains/
    gcc-arm-none-eabi.cmake
    ti-c2000.cmake
    clang-host.cmake
  platforms/
    linux.cmake
    windows.cmake
    stm32.cmake
    ti.cmake
    nxp.cmake
src/
  CMakeLists.txt
```

## Target model

Prefer target-based CMake:

```cmake
add_library(common_utils ...)
target_include_directories(common_utils PUBLIC ...)
target_compile_definitions(common_utils PUBLIC ...)
target_link_libraries(common_utils PUBLIC ...)
```

Avoid global settings where possible:

```cmake
include_directories(...)        # avoid
add_definitions(...)            # avoid
set(CMAKE_C_FLAGS "...")        # avoid unless toolchain-level
```

## Macro minimization strategy

Prefer this order:

1. Separate target/source file per platform.
2. Interface library exposes platform capability.
3. Generated config header per target.
4. HAL ops table/function pointer injection.
5. Compile definition only at platform boundary.
6. Source-level `#if` only when unavoidable.

## Platform selection

Suggested variables:

```cmake
-DPROJECT_PLATFORM=linux
-DPROJECT_BOARD=f28p65x_launchpad
-DPROJECT_TOOLCHAIN=ti-c2000
-DPROJECT_APP=robot_hand
```

## Build command examples

Host function test:

```bash
cmake -S . -B build/host -DPROJECT_PLATFORM=linux -DBUILD_TESTING=ON
cmake --build build/host
ctest --test-dir build/host --output-on-failure
```

MCU build:

```bash
cmake -S . -B build/f28p65x \
  -DCMAKE_TOOLCHAIN_FILE=cmake/toolchains/ti-c2000.cmake \
  -DPROJECT_PLATFORM=ti_f28p65x \
  -DPROJECT_BOARD=<board_name>

cmake --build build/f28p65x
```

## Agent rules

When editing CMake:

- Do not add global include paths if target include works.
- Do not leak vendor include directories into host tests.
- Keep platform macros private to platform targets unless public API needs them.
- Host tests must not link MCU-only startup/system files.
- MCU targets must not link host mocks unless explicitly building test firmware.
