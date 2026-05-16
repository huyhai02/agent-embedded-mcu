# Codebase Map

## Layer overview

```text
src/app        Application examples and product entry points
src/services   Reusable services and middleware
src/libs       SDK libraries, algorithms, protocol stacks, portable modules
src/utils      Small reusable utilities
src/commons    Common types, configs, status codes, macros, shared contracts
src/hals       Hardware abstraction layer interfaces and portable HAL adapters
src/drivers    Device/peripheral drivers
src/bsp        Board support package: board pins, clocks, board resources
src/platform   Platform ports: Linux, Windows, STM32, TI, NXP, Renesas, ESP32, etc.
src/boot       Bootloader/startup/update/flash handoff logic
src/testing    Test harness, mocks, fixtures, host test platform
```

## Dependency direction

Allowed direction:

```text
app → services → libs/utils/commons → hals → drivers/bsp/platform
```

Forbidden or suspicious direction:

```text
drivers → services
platform → app
hals → app
commons → platform-specific implementation
app → vendor register headers
```

## Folder intent

### `app/`

Purpose:

- Product firmware entry points.
- Example applications.
- Composition of services.
- High-level behavior and integration logic.

Rules:

- May select services and configs.
- Should not implement low-level protocol timing.
- Should not directly access registers/vendor SDK when HAL/service exists.
- Should keep application state explicit.

### `services/`

Purpose:

- Long-lived reusable features.
- Protocol services, command handlers, device managers, logger, storage service, communication service.
- Can orchestrate multiple lower-level modules.

Rules:

- Public API must be stable and testable.
- Dependencies should be injected via interface structs or init config.
- Avoid direct board/platform dependency.

### `libs/`

Purpose:

- Portable algorithms and SDK-style reusable code.
- Protocol parser/serializer, filters, math, storage algorithms, state machines.

Rules:

- Prefer pure C/C++ with no platform includes.
- Easy to unit test.
- No RTOS dependency unless explicitly isolated.

### `utils/`

Purpose:

- Small utilities: ring buffer, checksum, endian helper, string helper, time conversion.

Rules:

- Keep generic.
- No hidden platform dependency.
- Strong unit test coverage.

### `commons/`

Purpose:

- Common types, status enum, API contracts, compile-time config defaults.

Rules:

- Must not become a dumping ground.
- Avoid platform-specific behavior.
- Keep macro namespace clean.

### `hals/`

Purpose:

- Abstract hardware/API interface.
- Define contracts for UART/I2C/SPI/CAN/GPIO/TIMER/FLASH/RTOS/LOCK/TIME/etc.

Rules:

- HAL header describes behavior, timeout model, ISR safety, return code.
- Implementation can live under `platform/` or `drivers/`.
- Application should use HAL/service API, not vendor SDK directly.

### `drivers/`

Purpose:

- Device drivers and protocol drivers.
- Can depend on HAL interface.
- Examples: EEPROM, sensor, motor, PHY, flash, display.

Rules:

- Driver should receive interface object/config.
- No hard-coded board pins.
- No product behavior.

### `bsp/`

Purpose:

- Board resource declaration.
- Pinmux, clock tree, peripheral instance binding, board-level init.

Rules:

- Keep board-specific.
- Do not place reusable driver logic here.
- Avoid application policy.

### `platform/`

Purpose:

- Platform ports for OS/MCU/toolchain/vendor SDK.
- Linux/Windows host port.
- MCU ports: STM32, TI, NXP, Renesas, ESP32, etc.

Rules:

- Implement HAL contracts.
- Keep platform quirks documented in `agent/PLATFORM_NOTES.md`.
- Prefer CMake target isolation over scattered macros.

### `boot/`

Purpose:

- Startup, bootloader integration, firmware update, flash layout, image validation.

Rules:

- Treat as safety-critical.
- Document memory map and handoff contract.
- Avoid application dependencies.

### `testing/`

Purpose:

- Unit test mocks.
- Host platform stubs.
- Test fixtures.
- System test scripts.

Rules:

- Tests must not require real hardware unless labeled system test.
- Test APIs should be deterministic.
