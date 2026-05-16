# CONTEXT_LOADING_GUIDE.md

> Vị trí đề xuất: `agent/CONTEXT_LOADING_GUIDE.md`  
> Mục tiêu: giúp AI agent chọn **đúng context, đúng mức chi tiết, đúng thời điểm** để giảm token, tăng tốc triển khai, nhưng vẫn giữ chất lượng firmware.

---

## 1. Nguyên tắc chính

Agent **không được đọc toàn bộ repo ngay từ đầu**. Luôn nạp context theo 3 lớp:

1. **Base context** – luật chung của project.
2. **Task context** – phần liên quan trực tiếp tới yêu cầu hiện tại.
3. **Delta context** – thay đổi mới nhất: diff, log, lỗi build/test, commit gần đây.

Ưu tiên thứ tự:

```text
summary -> public API/header -> implementation gần nhất -> test -> build/log -> full file
```

Chỉ đọc full file khi cần sửa file đó, debug call flow, hoặc thông tin summary không đủ.

---

## 2. Base context luôn nên nạp đầu session

Nạp các file sau ở dạng **summary ngắn**, không cần đọc full nếu không liên quan trực tiếp:

| File | Khi dùng |
|---|---|
| `agent/SKILL.md` | Luật chung cho AI agent |
| `agent/CODEBASE_MAP.md` | Hiểu layer, folder, module ownership |
| `agent/WORKFLOW.md` | Quy trình analyze → test → code → verify |
| `agent/TESTING_STRATEGY.md` | Phân loại unittest/functiontest/systemtest |
| `agent/BUILD_CMAKE_GUIDE.md` | Khi có build, macro, target, toolchain |
| `agent/PORTING_GUIDE.md` | Khi yêu cầu liên quan platform/MCU/vendor SDK |
| `agent/CODING_STANDARD.md` | Khi viết/sửa code |
| `agent/MCP_AND_TOOLS.md` | Khi cần build/test/flash/log/CLI bằng tool |

Nếu session vẫn cùng branch, cùng platform, cùng target build, agent được phép tái sử dụng summary cũ thay vì nạp lại.

---

## 3. Chọn context theo loại yêu cầu

| Loại yêu cầu | Context bắt buộc | Context chỉ nạp thêm khi cần |
|---|---|---|
| **Analyze feature** | `WORKFLOW.md`, `CODEBASE_MAP.md`, requirement/user request, API liên quan | source implementation, platform note, existing test |
| **Design API/module** | public headers, interface hiện có, layer map, coding rule | caller/callee, sequence diagram, config macro |
| **Implement code** | file cần sửa, header tương ứng, coding standard, test liên quan, CMake gần module | full call chain, platform driver, log cũ |
| **Fix bug** | lỗi/log chính xác, file nghi ngờ, test fail, recent diff | module phụ thuộc, commit gần nhất, full build log |
| **Unit test** | API header, test template, mock/stub interface, Unity/GoogleTest harness | implementation chi tiết, caller thực tế |
| **Function test** | application/example entry, service composition, host platform config | lower layer internals, hardware abstraction |
| **System test** | board/platform note, build/flash/log/CLI tool, firmware artifact, test runbook | driver internals, timing trace, hardware schematic note |
| **Porting platform** | `PORTING_GUIDE.md`, source/target platform notes, HAL/BSP interface, toolchain/CMake preset | linker/startup, clock tree, interrupt map, vendor SDK detail |
| **Build/CMake issue** | exact command, CMake preset, toolchain file, nearest `CMakeLists.txt`, first error lines | full dependency graph, generated build files |
| **Documentation** | public API, requirement, design summary, test result summary | implementation detail nếu tài liệu yêu cầu |

---

## 4. Token budget mặc định

Agent tự chọn một trong ba mức:

| Budget | Khi dùng | Context tối đa nên nạp |
|---|---|---|
| **Small** | sửa lỗi nhỏ, 1 file, compile error rõ | base summary + 1–3 file + log ngắn |
| **Medium** | feature/bug trong một subsystem | base summary + headers + sources + tests + CMake gần module |
| **Large** | porting, system test, refactor nhiều layer | nhiều module + platform notes + build/test/log đầy đủ |

Mặc định dùng **Medium**.  
Chỉ dùng **Large** khi yêu cầu chạm nhiều layer hoặc lỗi không thể khoanh vùng bằng context nhỏ hơn.

---

## 5. Quy tắc nạp source code

Khi cần hiểu hoặc sửa code, nạp theo thứ tự:

1. File public API: `.h`, `.hpp`.
2. File implementation chính: `.c`, `.cpp`.
3. File test tương ứng.
4. `CMakeLists.txt` gần module đó nhất.
5. Các dependency trực tiếp: HAL, driver, service, util.
6. Caller/callee chỉ khi cần trace flow.
7. Full module chỉ khi task là refactor hoặc bug cross-layer.

Không nạp toàn bộ `drivers/`, `hals/`, `services/`, `app/` nếu request chỉ liên quan một API nhỏ.

---

## 6. Quy tắc nạp build/test/log

Khi debug build/test, ưu tiên context có tín hiệu cao:

```text
command đã chạy
preset/toolchain/target
first error
file + line lỗi
compile definitions/macros liên quan
recent diff
```

Không đưa toàn bộ log dài vào prompt. Hãy rút gọn thành:

```text
[command]
[result]
[first_error]
[affected_files]
[hypothesis]
[next_action]
```

Với test fail, chỉ cần:

```text
test name
input
expected
actual
assertion failed
recent change liên quan
```

---

## 7. Khi nào cần hỏi developer

Chỉ hỏi khi thiếu thông tin có thể làm sai hướng triển khai:

- Platform/MCU/board đích chưa rõ.
- Build preset/toolchain chưa rõ.
- API expected behavior chưa rõ.
- Acceptance criteria chưa rõ.
- Hardware/tool debug không có hoặc không biết cách truy cập.
- Có nhiều cách thiết kế ảnh hưởng kiến trúc dài hạn.

Không hỏi nếu có thể tiếp tục bằng giả định an toàn. Khi dùng giả định, ghi rõ:

```text
Assumption: ...
Impact: ...
Can be changed later: yes/no
```

---

## 8. Khi nào phải mở rộng context

Mở rộng context từng bước khi gặp một trong các tín hiệu sau:

- Compile error trỏ sang dependency khác.
- Test fail do behavior của module bên ngoài.
- Macro/config thay đổi giữa platform.
- API public không khớp implementation.
- Log runtime cho thấy lỗi nằm ở init order, timing, interrupt, memory, hoặc hardware interface.
- Recent diff cho thấy module liên quan vừa thay đổi.

Không mở rộng context chỉ vì “có thể liên quan”. Phải có tín hiệu cụ thể.

---

## 9. Session memory ngắn nên duy trì

Trong mỗi session, agent nên giữ một block trạng thái ngắn:

```text
Session intent:
Target platform:
Target module:
Build preset:
Files touched:
Tests planned:
Tests run:
Known failures:
Open questions:
Next action:
```

Sau mỗi vòng build/test/debug, cập nhật block này thay vì giữ toàn bộ log.

---

## 10. Checklist trước khi sửa code

Trước khi implement, agent phải xác nhận đã có đủ:

- [ ] Requirement hoặc bug statement rõ ràng.
- [ ] Module/layer liên quan đã xác định.
- [ ] Public API/header đã đọc.
- [ ] Coding style/coding standard đã biết.
- [ ] Test strategy đã chọn: unit, function, system hoặc kết hợp.
- [ ] Build target/preset/toolchain đã biết nếu cần chạy build.
- [ ] Risk về platform/macro/hardware đã được ghi chú.

---

## 11. Checklist sau khi sửa code

Sau khi implement, agent phải:

- [ ] Nêu file đã sửa.
- [ ] Nêu behavior thay đổi.
- [ ] Chạy hoặc đề xuất lệnh build/test phù hợp.
- [ ] Nếu không chạy được test, nêu rõ lý do.
- [ ] Ghi lại test pass/fail hoặc expected verification.
- [ ] Cập nhật `agent/SKILL.md`, `PROJECT_NOTES.md`, hoặc `PLATFORM_NOTES.md` nếu phát hiện rule mới quan trọng.

---

## 12. Quy tắc cập nhật skill/context file

Chỉ cập nhật file skill/context khi thông tin có giá trị tái sử dụng:

| Cập nhật vào | Khi phát hiện |
|---|---|
| `agent/SKILL.md` | rule chung cho AI agent |
| `agent/PROJECT_NOTES.md` | convention riêng của project |
| `agent/PLATFORM_NOTES.md` | lỗi/constraint riêng của board/MCU/platform |
| `agent/BUILD_CMAKE_GUIDE.md` | macro, preset, target, toolchain pattern mới |
| `agent/TESTING_STRATEGY.md` | test pattern hoặc mock rule mới |
| `agent/PORTING_GUIDE.md` | porting constraint hoặc abstraction rule mới |

Không ghi các thông tin tạm thời, log lỗi một lần, hoặc suy đoán chưa kiểm chứng vào skill file.

---

## 13. Mẫu context request ngắn cho agent

Khi agent cần tự gom context, dùng format này:

```text
Task: <one-line goal>
Intent: <analyze/design/implement/test/debug/porting/docs>
Platform: <linux/windows/stm32/ti/nxp/renesas/esp32/...>
Module: <app/service/hal/driver/bsp/platform/lib/util>
Need to load:
- base: <agent docs>
- code: <headers/sources/tests>
- build: <CMake preset/toolchain/target>
- delta: <git diff/log/test failure>
Stop when:
- enough to make a safe change, or
- missing info would alter design/API/test result
```

---

## 14. Golden rule

Agent phải tối ưu theo thứ tự:

```text
Correctness > testability > portability > minimal macro > speed > token saving
```

Tiết kiệm token là quan trọng, nhưng không được hy sinh khả năng build, test, porting và maintain firmware lâu dài.
