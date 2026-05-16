# Platform Porting Guide

## Porting objective

Port between Linux, Windows, STM32, TI, NXP, Renesas, ESP32, and other MCU platforms by changing platform modules and build targets, not application logic.

## Porting layers

```text
Application code
  uses
Services / SDK APIs
  uses
HAL contracts
  implemented by
Platform port + BSP + Drivers
```

## New platform checklist

### 1. Identify platform facts

- CPU architecture.
- Compiler/toolchain.
- Endian.
- Word size and alignment restrictions.
- RTOS/no-RTOS.
- Interrupt model.
- DMA/cache behavior.
- Flash erase/write constraints.
- Clock/timer resolution.
- Peripheral availability.
- Debug/log method.

### 2. Create platform port

Suggested path:

```text
src/platform/<vendor_or_os>/<platform_name>/
```

Example:

```text
src/platform/ti/f28p65x/
src/platform/stm32/stm32g4/
src/platform/linux/posix/
```

### 3. Implement HAL contracts

Implement only the HALs needed by the application:

- GPIO.
- UART.
- I2C.
- SPI.
- CAN/MCAN.
- Timer.
- Clock.
- Flash.
- Critical section/lock.
- Timebase.
- RTOS adapter.
- Log output.

### 4. Add BSP

Suggested path:

```text
src/bsp/<board_name>/
```

BSP owns:

- Pin map.
- Clock setup.
- Peripheral instance mapping.
- External device binding.
- Board revision quirks.

### 5. Add CMake target

Add platform-specific object/library target and link to app target.

Do not scatter platform macros across application code.

### 6. Validate

Minimum validation:

- Build platform target.
- Run portable unit tests on host.
- Build platform HAL.
- Run smoke test on board.
- Verify log/CLI/debug channel.

## Porting anti-patterns

Avoid:

- `#ifdef STM32` inside application logic.
- Application including vendor SDK headers.
- Board pin numbers inside drivers.
- Duplicating business logic per platform.
- Mixing BSP init and service logic.
- Silent fallback when peripheral is unavailable.

## Recommended abstraction patterns

### Interface struct

```c
typedef struct {
    int (*write)(void *ctx, const uint8_t *data, uint32_t len);
    int (*read)(void *ctx, uint8_t *data, uint32_t len);
    void *ctx;
} hal_stream_if_t;
```

### Capability config

```c
typedef struct {
    bool has_dma;
    bool has_hw_crc;
    uint32_t max_transfer_len;
} platform_capability_t;
```

### Platform ops

```c
typedef struct {
    int (*init)(void);
    uint32_t (*get_tick_ms)(void);
    void (*critical_enter)(void);
    void (*critical_exit)(void);
} platform_ops_t;
```
