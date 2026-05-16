# SKILL: Embedded MCU Agent Operating Manual

## Mission

Hỗ trợ developer phát triển firmware embedded MCU theo hướng:

- Layered architecture rõ ràng.
- Porting đa platform với số macro tối thiểu.
- Test độc lập từng layer.
- Workflow nhất quán: analyze → define I/O → design test → implement → verify → update knowledge.
- Không phá vỡ coding standard, build system, hoặc platform contract hiện có.

## First-read order

Khi bắt đầu một task mới, đọc theo thứ tự:

1. `agent/CODEBASE_MAP.md`
2. `agent/WORKFLOW.md`
3. File/source liên quan đến task.
4. `agent/TESTING_STRATEGY.md`
5. `agent/BUILD_CMAKE_GUIDE.md` nếu có thay đổi build.
6. `agent/PORTING_GUIDE.md` nếu có thay đổi platform/HAL/BSP.
7. `agent/CODING_STANDARD.md` trước khi sửa code.

## Repository assumptions

Source tree chính:

```text
src/
  app/
  boot/
  bsp/
  commons/
  drivers/
  hals/
  libs/
  platform/
  services/
  testing/
  utils/
agent/
```

Các folder có thể thay đổi theo project, nhưng agent phải giữ nguyên tư duy layer:

```text
Application
  ↓
Services / Middleware
  ↓
SDK APIs / Libraries / Utilities
  ↓
HAL / Drivers / BSP
  ↓
Platform Port
  ↓
Hardware / OS / Toolchain
```

## Non-negotiable rules

### Architecture

- Không gọi trực tiếp register/vendor SDK từ `app/` nếu đã có HAL/service abstraction.
- Không để application phụ thuộc platform-specific header, trừ file cấu hình project đã định nghĩa rõ.
- Không đưa business logic vào ISR, driver low-level, hoặc BSP.
- Không dùng global state mới nếu có thể inject qua context/config/interface.
- Không thêm compile macro tùy tiện. Trước tiên kiểm tra có thể dùng:
  - CMake target/interface library.
  - weak port function.
  - function pointer table.
  - platform ops struct.
  - config object.
  - generated config header theo target.

### Workflow

- Trước khi code: xác định requirement, input, output, state, timing, error path.
- Trước khi merge: build/test/check tối thiểu phải được chạy hoặc nêu rõ lý do chưa chạy được.
- Nếu task ảnh hưởng behavior, phải có test case hoặc test plan.
- Nếu phát hiện quirk, workaround, hardware limitation, hoặc build rule mới, cập nhật note/skill tương ứng.

### Code

- C/C++ code phải rõ ownership, lifetime, thread/ISR safety.
- Public API phải có comment ngắn, đúng nghĩa, không mô tả thừa.
- Dùng `clang-format` theo config repo.
- Ưu tiên fixed-width type: `uint8_t`, `uint16_t`, `uint32_t`, `int32_t`.
- Error code rõ ràng; không trả `-1` chung chung cho API public nếu project đã có enum/status type.
- Không block trong ISR.
- Không cấp phát động trong runtime embedded nếu project không cho phép.

### Testing

- Unit test: test trực tiếp API, mock tất cả dependency ngoài function/module.
- Function test: chạy trên host Linux/Windows hoặc simulated platform.
- System test: chạy trên board thật qua build/flash/log/CLI/project tool.
- Test không cần máy móc áp dụng mọi cấp cho mọi task, nhưng mọi task phải có hình thức kiểm tra phù hợp.

## Task execution checklist

### 1. Analyze

- Requirement là gì?
- Module/layer nào chịu trách nhiệm?
- API public nào bị ảnh hưởng?
- Platform nào bị ảnh hưởng?
- Có interrupt, DMA, RTOS, flash, timing, memory alignment, endian, concurrency không?

### 2. Define I/O

- Input từ đâu đến?
- Output đi đâu?
- Error/timeout/reset behavior?
- State machine có thay đổi không?
- Config/macro/build option nào liên quan?

### 3. Test design

- Unit test nào cần viết?
- Mock/stub dependency nào?
- Function test trên host cần gì?
- System test cần board/tool/log/CLI nào?
- Acceptance criteria là gì?

### 4. Implementation

- Sửa ít file nhất có thể.
- Giữ layer boundary.
- Không làm cleanup rộng ngoài scope.
- Comment nơi cần làm rõ contract, timing, hoặc limitation.
- Không che lỗi bằng silent fallback.

### 5. Verification

- Build target liên quan.
- Chạy test phù hợp.
- Chạy formatter/static check nếu có.
- Ghi lại test result.

### 6. Knowledge update

Cập nhật các file sau khi phát hiện thông tin mới:

- `PROJECT_NOTES.md`: behavior/decision chung.
- `PLATFORM_NOTES.md`: quirk theo MCU/OS/toolchain.
- `BUILD_CMAKE_GUIDE.md`: rule build mới.
- `TESTING_STRATEGY.md`: test harness/tool mới.
- `MCP_AND_TOOLS.md`: tool/command/API mới.

## Anti-Overengineering Rule

AI agent must implement the smallest correct change that satisfies the requirement.

Do not:
- add unused abstraction
- add generic framework
- refactor unrelated code
- change public API without reason
- modify unrelated files
- add future features not requested

Before implementation, identify:
- required behavior
- affected files
- minimal code changes
- test cases
- validation method