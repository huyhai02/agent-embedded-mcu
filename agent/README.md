# Agent Guide for Embedded MCU Codebase

Mục tiêu của thư mục `agent/` là giúp AI agent hiểu nhanh codebase, workflow phát triển firmware, cách build/test/porting, và cách cập nhật tri thức dự án mà không làm nhiễu source code chính.

## Cách sử dụng nhanh

1. Đọc `SKILL.md`, `CONTEXT_LOADING_GUIDE.md` trước.
2. Đọc `CODEBASE_MAP.md` để hiểu layer và ownership.
3. Khi làm feature mới, dùng `WORKFLOW.md` và `templates/FEATURE_ANALYSIS_TEMPLATE.md`.
4. Khi viết test, dùng `TESTING_STRATEGY.md` và `templates/TEST_CASE_TEMPLATE.md`.
5. Khi chạm platform/build, đọc `PORTING_GUIDE.md` và `BUILD_CMAKE_GUIDE.md`.
6. Sau khi debug xong, cập nhật `PROJECT_NOTES.md` hoặc `PLATFORM_NOTES.md` nếu phát hiện rule/quirk mới.

## Nguyên tắc tối cao

- Không đoán kiến trúc nếu chưa đọc code và build files liên quan.
- Không thêm macro/platform branch nếu có thể giải quyết bằng interface hoặc CMake target abstraction.
- Không implement code trước khi hiểu input/output, error path, test path.
- Mọi thay đổi phải có bước kiểm tra: unit test, function test, system test, build-only, static check, hoặc review compile path.
- Ưu tiên code portable, testable, ít phụ thuộc platform.
