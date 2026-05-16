# Coding Standard for Embedded MCU

## Base policy

Follow the repository `.clang-format` and project-specific coding rules. If a rule conflicts with existing project style, preserve local consistency and document the conflict.

## C/C++ style

- Use fixed-width integer types for firmware-visible data.
- Use explicit ownership for buffers and handles.
- Avoid hidden dynamic allocation.
- Avoid recursion unless explicitly allowed.
- Avoid blocking operations inside ISR.
- Keep functions small and single-purpose.
- Validate public API arguments.
- Use clear status/error enum.
- Keep macros uppercase and namespaced.
- Prefer `static` for file-local functions/data.
- Keep global variables minimal and documented.

## Comment policy

Always comment:

- Public API contract.
- Non-obvious timing behavior.
- ISR/thread safety.
- Hardware limitation or silicon errata workaround.
- Memory alignment requirement.
- Flash erase/write safety.
- Protocol field meaning if not obvious.

Avoid comments that only repeat code.

## Public API comment template

```c
/**
 * @brief Short action-oriented summary.
 *
 * @param[in]  arg_name Description and valid range.
 * @param[out] out_name Description and ownership.
 *
 * @return PROJECT_OK on success, otherwise project_status_t error.
 *
 * @note ISR-safe: yes/no.
 * @note Thread-safe: yes/no.
 */
```

## Header rules

Header files should contain:

- Public types.
- Public constants.
- Public function declarations.
- API documentation.

Header files should avoid:

- Private data structure details unless required.
- Platform-specific include leakage.
- Large inline implementation unless justified.

## Error handling

Preferred pattern:

```c
typedef enum {
    PROJECT_OK = 0,
    PROJECT_ERR_INVALID_ARG,
    PROJECT_ERR_TIMEOUT,
    PROJECT_ERR_BUSY,
    PROJECT_ERR_NO_MEMORY,
    PROJECT_ERR_HW_FAULT,
} project_status_t;
```

## Clang-format

Before finalizing code:

```bash
clang-format -i <changed_files>
```

If repo has script:

```bash
./tools/format_changed_files.sh
```
