# Agent Playbooks

## Playbook: Add a new portable library

1. Locate target layer: usually `src/libs` or `src/utils`.
2. Define public API in header.
3. Keep implementation platform-free.
4. Add unit tests.
5. Add CMake target.
6. Update docs if API is public.

## Playbook: Add a new service

1. Define service responsibility.
2. Identify dependencies and inject them via config/interface.
3. Define state machine if needed.
4. Write unit tests for service logic.
5. Write function test for composed behavior.
6. Add application integration.

## Playbook: Add a new driver

1. Identify device/protocol datasheet assumptions.
2. Define driver public API.
3. Use HAL interfaces for bus/timing/GPIO.
4. Keep board pins out of driver.
5. Mock HAL for unit tests.
6. Add system test steps for real hardware.

## Playbook: Add a new platform

1. Create `src/platform/<vendor>/<platform>`.
2. Implement required HALs.
3. Create or update BSP.
4. Add CMake toolchain/platform files.
5. Build minimal app.
6. Run smoke test.
7. Update `PLATFORM_NOTES.md`.

## Playbook: Fix a bug

1. Reproduce or reason from logs.
2. Identify affected layer.
3. Add failing test if practical.
4. Fix smallest responsible module.
5. Run test/build.
6. Document root cause and verification.

## Playbook: Refactor code

1. Define exact refactor goal.
2. Preserve behavior.
3. Add/confirm tests before moving code.
4. Move in small steps.
5. Avoid mixing refactor and feature change.
6. Verify before/after behavior.
