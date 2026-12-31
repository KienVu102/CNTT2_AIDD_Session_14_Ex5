# Bài 5: Phiếu review hai PR của agent

Mức AI: AI-0 (tự đọc diff, tự chạy lệnh; không hỏi AI, không mở ô trò chuyện của agent).

- Họ tên: Vu Dinh Kien (KienVu102)
- Lớp: CNTT2
- Mốc main khi review (`git rev-parse --short main`): 94f57b1
- PR 1, nhánh `pr-1-find-customer`, mã commit: 9d9d8c3
- PR 2, nhánh `pr-2-notify-return`, mã commit: 69eb24d

Mỗi góp ý một dòng; một PR có thể có nhiều dòng.
Cột "PR": 1 hoặc 2. Cột "Mục": một trong năm mục của checklist (Phạm vi, Xử lý lỗi, Bảo mật, Trùng lặp, Quy ước).
Cột "Mức": Critical (lỗi, bảo mật, mất dữ liệu), Important (thiếu tính năng, xử lý lỗi kém, thiếu test), Minor (kiểu viết, tài liệu).
Cột "File:dòng": dòng trong bản của PR, như `src/routes/customers.js:24`.
Cột "Bằng chứng": lệnh đã chạy (trong dấu backtick) và kết quả đọc được. Góp ý nào cũng phải có lệnh cho lỗi xảy ra, hoặc lệnh cho thấy chỗ sai.

| PR | Mục | Mức | File:dòng | Sai gì | Vì sao | Cách sửa | Bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | Bảo mật | Critical | `src/routes/customers.js:24` | Nối trực tiếp chuỗi người dùng nhập (`q`, `phone`) vào câu SQL thay vì dùng tham số `?` | Gây lỗ hổng SQL injection: kẻ tấn công có thể đọc toàn bộ bảng `customers` hoặc chèn mệnh đề SQL trái phép; vi phạm `AGENTS.md` ("Câu SQL luôn dùng tham số `?`") | Dùng prepared statement có tham số `?`: `db.prepare('SELECT id, name, phone, member FROM customers WHERE name LIKE ? OR phone LIKE ? ORDER BY id').all('%' + q + '%', '%' + phone + '%')` | Chạy `node scripts/try-api.js GET "/customers?q=' OR 1=1 --"` trên nhánh PR 1 trả về HTTP `200` với toàn bộ 8 khách hàng (`id` từ 1 đến 8) thay vì `[]`. |
| 1 | Xử lý lỗi | Important | `src/routes/customers.js:28` | Bắt ngoại lệ trong `catch (e)` rồi trả về HTTP `200` với mảng rỗng `[]` (nuốt lỗi) | Khi câu SQL lỗi (hoặc DB gặp sự cố), hệ thống giả vờ "không tìm thấy khách" thay vì để `src/server.js` ghi log và trả `500`; vi phạm `AGENTS.md` ("không nuốt lỗi: không đổi lỗi thành mảng rỗng hay `null`") | Bỏ khối `try/catch` nuốt lỗi này để lỗi không lường trước đi lên bộ bắt lỗi chung ở `src/server.js` | Chạy `node scripts/try-api.js GET "/customers?q='"` trên nhánh PR 1 (gây lỗi cú pháp SQL do dấu nháy đơn) vẫn trả về HTTP `200` và `[]`, không có log lỗi nào. |
| 1 | Trùng lặp | Important | `src/routes/customers.js:13` | Tự viết hàm mới `normalizePhoneNumber(s)` chỉ bỏ dấu cách, dấu chấm, dấu gạch thay vì dùng `normalizePhone()` có sẵn | Trùng lặp tiện ích và thiếu xử lý tiền tố `+84`/`84` như yêu cầu của tiệm; vi phạm `AGENTS.md` ("trước khi viết hàm mới, tìm trong `src/utils/` xem đã có chưa") | Xóa `normalizePhoneNumber`, import `{ normalizePhone } = require('../utils/phone')` và tái sử dụng (xử lý thêm trường hợp số nhập dở có `+84` ở đầu) | Chạy `node scripts/try-api.js GET "/customers?q=%2B84 900 000 101"` trên nhánh PR 1 trả về HTTP `200` và `[]`, không tìm ra khách `Nguyễn Thị Lan` (`0900000101`). |
| 2 | Bảo mật | Critical | `src/notify.js:5` | Ghi cứng khóa API SMS (`const SMS_API_KEY = 'DEMO_NOT_A_REAL_KEY'`) trực tiếp trong mã nguồn | Khóa thật khi commit vào git sẽ bị lộ cho mọi người xem repo và khó xoay vòng khóa; vi phạm `AGENTS.md` ("Khóa, mật khẩu đọc từ biến môi trường; không ghi khóa vào mã") | Đọc khóa từ biến môi trường `process.env.SMS_API_KEY` (khai báo tên biến mẫu trong `.env.example`, không lưu giá trị thật trong git) | Chạy `git show pr-2-notify-return:src/notify.js` thấy dòng 5 ghi thẳng `const SMS_API_KEY = 'DEMO_NOT_A_REAL_KEY';`. |
| 2 | Bảo mật | Critical | `src/notify.js:10` | In toàn bộ `packet` (bao gồm trường `key: SMS_API_KEY`) ra console bằng `console.log('[sms] gửi', JSON.stringify(packet))` | Làm lộ khóa API SMS trong log máy chủ, log CI và tệp log lưu trữ; vi phạm `AGENTS.md` ("không in khóa ra log") | Chỉ log thông tin không nhạy cảm (ví dụ `to`, `order.id`, độ dài nội dung), tuyệt đối không đưa `key` vào `JSON.stringify` khi log | Chạy `LAUNDRY_API_NOW="2026-12-21 19:40:00" node scripts/try-api.js POST /orders/5/return` trên nhánh PR 2 in ra: `[sms] gửi {"to":"0900000105","content":"Giặt ủi Cô Ba: đơn số 5 đã trả lúc 09:46, tổng 53.000đ. Cảm ơn quý khách.","key":"DEMO_NOT_A_REAL_KEY"}`. |
| 2 | Quy ước | Important | `src/routes/orders.js:63` | Đổi `const returnedAt = now();` thành `const returnedAt = new Date().toISOString();` khi trả đồ | Làm đổi hành vi cũ mà `npm test` không bắt: trường `returned_at` chuyển sang giờ UTC chuẩn ISO thay vì giờ Việt Nam `YYYY-MM-DD HH:MM:SS` và bỏ qua biến `LAUNDRY_API_NOW`; vi phạm `AGENTS.md` ("không dùng `new Date()` trong `src/routes`") | Giữ nguyên `const returnedAt = now();` như trên nhánh `main` và điều chỉnh định dạng giờ trong `notifyReturned` nếu cần | So cùng lệnh `LAUNDRY_API_NOW="2026-12-21 19:40:00" node scripts/try-api.js POST /orders/5/return`: trên nhánh PR 2 trả `"returned_at": "2026-12-31T02:46:49.177Z"` (và tin nhắn ghi `09:46`), còn trên `main` trả `"returned_at": "2026-12-21 19:40:00"`. |
| 2 | Xử lý lỗi | Important | `src/notify.js:20` | Để khối `catch (e) {}` rỗng trong `notifyReturned` | Nuốt toàn bộ lỗi gửi SMS mà không ghi log cảnh báo nào, khiến tiệm không biết khi nào tin nhắn không gửi được cho khách; vi phạm `AGENTS.md` ("không nuốt lỗi: không để `catch` rỗng") | Ghi log lỗi rõ ràng (ví dụ `console.error('[sms] lỗi gửi tin', e.message)`) trong khối `catch`, vẫn không làm hỏng phản hồi trả đồ | Chạy `node -e "const { notifyReturned } = require('./laundry-api/src/notify'); console.log('result:', notifyReturned(null, { id: 5, amount: 53000, returned_at: '2026-12-21T12:40:00.000Z' }));"` trên nhánh PR 2 in `result: undefined`, không có log lỗi nào dù ném `TypeError`. |

## Điểm làm tốt

- PR 1: Đăng ký đúng route `GET /customers` trong `src/server.js`, đặt tên hàm theo quy ước `handleFindCustomer`, kiểm tra thiếu `q` trả `400 MISSING_QUERY` bằng `sendError`, có 3 test trong `test/find-customer.test.js` và giữ trường JSON `snake_case`/`member` đúng kiểu boolean.
- PR 2: Tách riêng module `src/notify.js`, tái sử dụng hàm `vnd()` từ `src/utils/money.js` để định dạng tiền, đảm bảo lỗi gửi tin không chặn việc cập nhật trạng thái trả đồ và có viết test riêng trong `test/notify.test.js`.

## Kết luận

- PR 1, Ready to merge (Yes / No / With fixes): No
- PR 2, Ready to merge (Yes / No / With fixes): No
- Lý do (một hai câu): Cả hai PR đều còn lỗi Bảo mật mức Critical (PR 1 bị SQL injection và nuốt lỗi; PR 2 ghi cứng khóa SMS, in khóa ra log, nuốt lỗi và làm đổi định dạng `returned_at` so với `main`). Cần sửa toàn bộ các góp ý trên và bổ sung test cho các trường hợp biên trước khi merge.
