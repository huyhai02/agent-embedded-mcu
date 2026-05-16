# Testing Strategy for Embedded MCU

## Testing pyramid

```text
Many unit tests
  ↓
Focused function tests
  ↓
Selective system tests on real hardware
```

## Unit test

Goal:

- Test one API/module directly.
- Abstract all external callstack inputs.
- No real hardware dependency.

Recommended for:

- Parsers.
- State machines.
- Algorithms.
- Protocol encode/decode.
- Ring buffers.
- Storage logic with flash mock.
- Driver logic with HAL mock.

C test framework:

- Unity is suitable for embedded C because it is lightweight and designed for embedded toolchains.

C++ test framework:

- GoogleTest/GoogleMock for C++ modules, mocks, fixtures, and richer assertions.

Unit test checklist:

- Happy path.
- Boundary values.
- Invalid arguments.
- Timeout/busy/fault return from dependency.
- State transition.
- Reentrant/ISR-related behavior if applicable.
- Buffer ownership and overflow behavior.

## Function test

Goal:

- Test application behavior on a dev platform such as Linux or Windows.
- Use platform port/mocks to emulate hardware.
- Validate service composition.

Examples:

- CLI command produces expected response.
- Protocol request updates state correctly.
- Storage service handles simulated power-loss sequence.
- Communication service handles reconnect/timeout.
- Application state machine handles events in correct order.

## System test

Goal:

- Test on real hardware with actual build, flash, log, CLI, and instrumentation.

System test should define:

- Board/platform.
- Build command.
- Flash command.
- Test input method: CLI, script, CAN, UART, EtherCAT, MQTT, etc.
- Expected log or measurement.
- Pass/fail criteria.
- Recovery steps.

## Test naming

Suggested pattern:

```text
test_<module>_<api>_<condition>_<expected_result>
```

Example:

```text
test_ring_buffer_push_when_full_returns_no_space
test_cli_parse_when_crc_invalid_rejects_frame
```

## Mocking rule

Mock only the dependency boundary, not the behavior under test.

Good:

```text
storage_gc_test → mock flash_hal_erase/write/read
```

Bad:

```text
storage_gc_test → mock storage_gc_internal_select_block()
```

## Coverage priority

Highest priority:

1. Safety-critical state transitions.
2. Flash/write/erase/update logic.
3. Communication parser and frame validation.
4. Buffer and memory boundary.
5. ISR/RTOS synchronization.
6. Platform abstraction behavior.

## Test result format

Use this format in PR/task summary:

```text
Verification:
- Build: <command/result>
- Unit test: <command/result>
- Function test: <command/result>
- System test: <board/tool/result or N/A>
- Notes: <limitation or next action>
```
