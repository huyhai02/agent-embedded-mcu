# Firmware Development Workflow

## Standard loop

```text
1. Analyze feature
2. Define input/output and contracts
3. Design test cases
4. Implement code
5. Build + test + debug
6. Repeat until pass
7. Update agent/project knowledge
```

## 1. Analyze feature

Agent must answer before coding:

- What problem is being solved?
- Which layer owns the feature?
- Which existing APIs/modules are related?
- Which platform/build targets are affected?
- Is this feature portable or platform-specific?
- What timing, concurrency, ISR, RTOS, memory, flash, DMA, endian, alignment constraints exist?

Output should be short and concrete.

## 2. Define input/output

Define:

- Inputs: API args, hardware events, CLI command, protocol frame, timer event, ISR event, config.
- Outputs: return value, state change, log, response frame, hardware action.
- Error path: invalid args, timeout, busy, resource unavailable, CRC fail, hardware fault.
- Side effects: memory write, flash erase, peripheral state, task notification, queue/event.
- Ownership: who owns buffers, callbacks, handles, locks.

## 3. Write test cases first

Test level is chosen based on feature risk.

| Test level | Purpose | Environment | Typical tools |
|---|---|---|---|
| Unit test | Validate one API/module in isolation | Host or target | Unity for C, GoogleTest for C++ |
| Function test | Validate application feature on dev platform | Linux/Windows/simulator | CLI/log/test runner |
| System test | Validate real board behavior | MCU hardware | build/flash/log/CLI/debugger |

## 4. Implement

Rules:

- Keep changes surgical.
- Do not rewrite architecture unless requested.
- Add comments only where they explain contract, non-obvious behavior, limitation, timing, or safety.
- Keep public API stable unless the task requires API change.
- Prefer interface injection over compile-time branching.
- Keep macros minimal and centralized.

## 5. Verify

Minimum acceptable verification:

- Build target touched by change.
- Run related unit tests if possible.
- If no unit test exists, add one or document why not.
- For platform code, run build-only or system test plan.
- For embedded-only code without hardware access, provide exact manual test steps.

## 6. Update knowledge

Update notes when new information is discovered:

- Build command changed.
- Platform quirk found.
- Test harness improved.
- Driver limitation found.
- Coding convention clarified.
- Debug workflow added.

## Flexible testing rule

Không cần máy móc chạy đủ unit/function/system test cho mọi task. Tuy nhiên, sau khi implement luôn phải có ít nhất một hình thức kiểm tra phù hợp:

- Unit test.
- Build check.
- Static analysis.
- Manual review checklist.
- System test steps.
- Hardware log evidence.
