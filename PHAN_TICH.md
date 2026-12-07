# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh sách đơn | Không cần nhập thêm | Từng dòng `<i>. <mã> \| <trạng thái> \| <tiền>`, cuối cùng `Tổng: <n> đơn` | Danh sách rỗng: `Chưa có đơn nào.` |
| 2. Nhận đơn | Mã đơn (`str`, dạng `PC` + 4 chữ số), số tiền (`str` -> `int > 0`) | `Đã nhận đơn <MÃ>: <tiền>.` | Mã sai dạng: `Lỗi: Mã đơn phải có dạng PC và 4 chữ số`; Tiền không nguyên dương (`0`, âm, chữ): `Lỗi: Số tiền phải là số nguyên dương` |
| 3. Hủy đơn | Mã đơn (`str`, không phân biệt hoa/thường) | `Đã hủy <k> đơn.` (chuyển mọi đơn `"MOI"` trùng mã sang `"HUY"`) | Không có đơn `"MOI"` mang mã đó (hoặc đã `"HUY"`): `Lỗi: Không có đơn <MÃ> đang chờ` |
| 4. Dọn danh sách (menu phụ) | `1`: bỏ đơn hủy; `2`: gộp trùng liền nhau; `3`: đảo thứ tự | `1`: `Đã bỏ <k> đơn hủy. Còn <n> đơn.`; `2`: `Đã gộp <k> đơn trùng. Còn <n> đơn.`; `3`: `Đã đảo thứ tự danh sách.` | Danh sách rỗng/1 đơn: không lỗi (`0` đơn bỏ/gộp, đảo giữ nguyên); Menu phụ sai: `Lựa chọn không hợp lệ.` |
| 5. Thoát / Menu chính | Lựa chọn `"1"`–`"5"` (`str`) | Chọn `"5"`: `Đã chốt danh sách đơn. Tạm biệt!` và thoát | Chọn sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo danh sách `orders = make_orders()` (9 đơn mẫu).
2. Lặp vô hạn (`while True`):
   - Gọi `show_menu()` và đọc `choice = input("Chọn chức năng (1-5): ").strip()`.
   - Nếu `choice == "1"`: gọi `show_orders(orders)`.
   - Nếu `choice == "2"`: nhập mã đơn và số tiền; gọi `add_order(orders, code, amount_text)` trong `try ... except ValueError` để in kết quả hoặc `Lỗi: {error}`.
   - Nếu `choice == "3"`: nhập mã đơn; gọi `cancel_order(orders, code)` trong `try ... except ValueError` để chuyển toàn bộ đơn `"MOI"` cùng mã sang `"HUY"` hoặc báo `Lỗi: {error}`.
   - Nếu `choice == "4"`: gọi `clean_menu(orders)` để thực hiện một trong ba thao tác tại chỗ (`drop_cancelled`, `merge_duplicates`, `reverse_in_place`).
   - Nếu `choice == "5"`: in `Đã chốt danh sách đơn. Tạm biệt!` và `break`.
   - Ngược lại: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Chạy tay compact

Danh sách ban đầu (9 đơn):
`[PC1001(MOI), PC1002(HUY), PC1003(MOI), PC1003(MOI), PC1004(HUY), PC1005(MOI), PC1005(MOI), PC1005(MOI), PC1006(MOI)]`

*(Ký hiệu chỉ ghi 4 số cuối của mã, ví dụ `01` = `PC1001`; khi `read == write` không cần hoán đổi nên số lần gán tăng `0`, khi hoán đổi `orders[write], orders[read] = orders[read], orders[write]` tăng `2`.)*

| Chỉ số đọc | Chỉ số ghi | Danh sách mã sau bước | Số lần gán |
|---|---|---|---|
| 0 (`01` MOI) | 0 -> 1 | `[01, 02, 03, 03, 04, 05, 05, 05, 06]` | 0 |
| 1 (`02` HUY) | 1 | `[01, 02, 03, 03, 04, 05, 05, 05, 06]` | 0 |
| 2 (`03` MOI) | 1 -> 2 | `[01, 03, 02, 03, 04, 05, 05, 05, 06]` | 2 |
| 3 (`03` MOI) | 2 -> 3 | `[01, 03, 03, 02, 04, 05, 05, 05, 06]` | 2 |
| 4 (`04` HUY) | 3 | `[01, 03, 03, 02, 04, 05, 05, 05, 06]` | 0 |
| 5 (`05` MOI) | 3 -> 4 | `[01, 03, 03, 05, 04, 02, 05, 05, 06]` | 2 |
| 6 (`05` MOI) | 4 -> 5 | `[01, 03, 03, 05, 05, 02, 04, 05, 06]` | 2 |
| 7 (`05` MOI) | 5 -> 6 | `[01, 03, 03, 05, 05, 05, 04, 02, 06]` | 2 |
| 8 (`06` MOI) | 6 -> 7 | `[01, 03, 03, 05, 05, 05, 06, 02, 04]` | 2 |

Kết thúc: giữ lại **7** đơn `"MOI"` ở đầu (`PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006`), 2 đơn `"HUY"` (`PC1004, PC1002`) nằm ở cuối, tổng cộng **12** lần gán.

## 4. remove trong vòng lặp và dồn tại chỗ

| Cách | Số phần tử bị dịch | Big-O |
|---|---|---|
| remove trong vòng lặp | Mỗi lần xóa 1 đơn ở đầu/giữa phải dịch toàn bộ phần tử phía sau sang trái 1 ô; với $k$ đơn hủy trên $n$ đơn có thể dịch tới cỡ $O(n^2)$ lượt | $O(n^2)$ |
| Dồn tại chỗ | Mỗi đơn `"MOI"` chỉ được gán/hoán đổi tối đa 1 lần trong 1 lượt duyệt (tối đa $2n$ phép gán) | $O(n)$ |

**Vì sao `del orders[k:]` ở cuối chỉ chạy một lần là chấp nhận được?**
- Sau khi `compact` dồn toàn bộ $k$ đơn `"MOI"` lên đầu, toàn bộ đơn `"HUY"` đều nằm liên tiếp ở phần đuôi `orders[k:]`.
- Lệnh `del orders[k:]` chỉ cắt bỏ phần đuôi ở cuối mảng một lần duy nhất (không có phần tử nào phía sau cần dịch chuyển lên), chi phí tối đa $O(n - k) \le O(n)$, nên toàn bộ hàm `drop_cancelled` vẫn giữ nguyên độ phức tạp $O(n)$ và xử lý 200.000 đơn trong tích tắc.
