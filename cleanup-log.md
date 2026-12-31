# Bài 6: Nhật ký giao agent dọn src/pricing.js từng bước

- Họ tên: le trung dong
- Lớp: CNTT3
- Mô hình agent hiển thị trong ô trò chuyện của Antigravity (ghi "không thấy" nếu không có, ghi "tự dọn tay" nếu hết lượt): Gemini Helium (High)
- Mô hình quyền đang chọn (Request Review, Auto hay Turbo): Request Review (cần đối chiếu lại trong Settings > General > Global Permissions)

Mức AI: AI-2 (agent viết mã dọn; em đọc diff, chạy điểm dừng, tự commit).

Mỗi lần giao một bước là một dòng, kể cả bước đỏ phải `git restore`. Cột "Điểm dừng" ghi lệnh em tự chạy (trong dấu backtick) và điều thấy. Cột "Quyết định" ghi Commit hoặc Restore.

| Bước | Việc giao agent | `npm test` sau bước (tests, pass, fail) | Điểm dừng | Quyết định | Mã commit hoặc lệnh restore |
|---|---|---|---|---|---|
| 1 | Đặt tên rõ nghĩa cho biến `k`, `t`, `m`, `s` (`kg`, `total`, `itemCount`, `line`), đổi `var` thành `let` và `==` thành `===`, giữ nguyên hành vi và `test/pricing-characterization.test.js`. | `tests 15, pass 15, fail 0` | `git status --short` chỉ hiện `M src/pricing.js`; `git diff --stat -- test/` rỗng (không đổi `test/`); `npm test` qua 15/15. | Commit | `38630ca` |
| 2 | Gom ba khối tính tiền theo kg (`wash_dry`, `wash_iron`, `iron`) của `calculatePrice` vào bảng giá `KG_PRICE_TABLE`, giữ nguyên `> 5` và trả `-1` cho dịch vụ lạ. | `tests 15, pass 15, fail 0` | `git status --short` chỉ hiện `M src/pricing.js`; `git diff --stat -- test/` rỗng (không đổi `test/`); `npm test` qua 15/15. | Commit | `cd6ce12` |
| 3 | Thêm `label` vào `KG_PRICE_TABLE` và cho `invoiceLine` dùng chung bảng giá cho ba dịch vụ theo kg, giữ nguyên chuỗi hóa đơn và `test/`. | `tests 15, pass 15, fail 0` | `git status --short` chỉ hiện `M src/pricing.js`; `git diff --stat -- test/` rỗng (không đổi `test/`); `npm test` qua 15/15. | Commit | `e75e065` |

- Hộp hỏi xin quyền nào đã hiện ra, em chọn gì: Trong phiên này agent thực thi trong quyền công cụ hiện có của cuộc hội thoại (không có hộp thoại chặn lại riêng từng lệnh); bạn kiểm tra lại preset Request Review trong Settings nếu nộp chụp màn hình.
- Agent có sửa `test/`, sửa tệp khác, hay tự commit không? Em kiểm bằng lệnh nào: Không sửa `test/` và không sửa tệp nào ngoài `src/pricing.js`; kiểm bằng `git diff --stat -- test/` (trống), `git status --short` (chỉ có `src/pricing.js` ở mỗi bước), và `git log --oneline -4` (chỉ có 3 commit dọn `38630ca`, `cd6ce12`, `e75e065` sau commit `cd58303`).
