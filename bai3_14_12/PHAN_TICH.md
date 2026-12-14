# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
| --- | --- | --- | --- |
| Menu chính | Lựa chọn `1`-`5` (`str`) | Thực thi chức năng tương ứng | Nhập sai menu (`x`, `0`, rỗng): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |
| 1. Xem danh sách đơn | Không nhập gì | In từng dòng `<i>. <mã> \| <trạng thái> \| <tiền>` và dòng cuối `Tổng: <n> đơn` | Danh sách rỗng: `Chưa có đơn nào.` |
| 2. Nhận đơn | Mã đơn (`str`), số tiền (`str` -> `int`) | `Đã nhận đơn <MÃ>.` | Sai mã (`PC12`, rỗng): `Lỗi: Mã đơn phải có dạng PC và 4 chữ số`; tiền `<= 0` hoặc không phải số nguyên: `Lỗi: Số tiền phải là số nguyên dương` |
| 3. Hủy đơn | Mã đơn (`str`, chữ thường được) | `Đã hủy <k> đơn.` (chuyển mọi đơn cùng mã đang `MOI` sang `HUY`) | Mã không tồn tại hoặc đã `HUY` hết (vd `PC1002`): `Lỗi: Không có đơn <MÃ> đang chờ` |
| 4. Dọn danh sách (menu phụ) | Thao tác `1`-`3` (`str`) | `1`: `Đã bỏ <k> đơn hủy. Còn <n> đơn.`; `2`: `Đã gộp <k> đơn trùng. Còn <n> đơn.`; `3`: `Đã đảo thứ tự danh sách.` | Nhập ngoài `1`-`3` (vd `9`): `Lựa chọn không hợp lệ.`; danh sách rỗng hoặc 1 đơn không báo lỗi; `A, B, A` không gộp |
| 5. Thoát | `5` (`str`) | `Đã chốt danh sách đơn. Tạm biệt!` rồi dừng chương trình | Không có |

## 2. Luồng chương trình

1. Khởi tạo danh sách mẫu `orders = make_orders()` (9 đơn, gồm 2 đơn `HUY` là `PC1002`, `PC1004` và các đơn trùng liền nhau `PC1003`, `PC1005`).
2. Lặp `while True`:
   - In menu chính (`show_menu()`).
   - Đọc `choice = input("Chọn chức năng (1-5): ").strip()`.
   - Nếu `choice == "1"`: gọi `show_orders(orders)` in danh sách hoặc `Chưa có đơn nào.`.
   - Nếu `choice == "2"`: đọc mã đơn và số tiền; gọi `add_order(orders, code, amount_text)` trong `try/except ValueError`; đúng in `Đã nhận đơn <MÃ>.`, lỗi in `Lỗi: <thông báo>`.
   - Nếu `choice == "3"`: đọc mã đơn; gọi `cancel_order(orders, code)` trong `try/except ValueError`; đúng in `Đã hủy <k> đơn.`, lỗi in `Lỗi: <thông báo>`.
   - Nếu `choice == "4"`: gọi `clean_menu(orders)` in menu phụ `1/2/3`, đọc lựa chọn và thực thi `drop_cancelled`, `merge_duplicates`, hoặc `reverse_in_place` tại chỗ; chọn sai in `Lựa chọn không hợp lệ.`.
   - Nếu `choice == "5"`: in `Đã chốt danh sách đơn. Tạm biệt!` và `break`.
   - Ngược lại: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Chạy tay compact

Danh sách ban đầu (9 đơn):
`[PC1001(MOI), PC1002(HUY), PC1003(MOI), PC1003(MOI), PC1004(HUY), PC1005(MOI), PC1005(MOI), PC1005(MOI), PC1006(MOI)]`

Quy tắc: duyệt `read_index` từ `0` đến `8`; gặp đơn `MOI` thì nếu `read_index != write_index` hoán đổi `orders[write_index]` và `orders[read_index]` (+2 lần gán), sau đó tăng `write_index` lên 1.

| Chỉ số đọc | Chỉ số ghi | Danh sách mã sau bước | Số lần gán |
| --- | --- | --- | --- |
| 0 (`PC1001`, MOI) | 0 -> 1 | `[PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006]` | 0 |
| 1 (`PC1002`, HUY) | 1 | `[PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006]` | 0 |
| 2 (`PC1003`, MOI) | 1 -> 2 | `[PC1001, PC1003, PC1002, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006]` | 2 |
| 3 (`PC1003`, MOI) | 2 -> 3 | `[PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006]` | 4 |
| 4 (`PC1004`, HUY) | 3 | `[PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006]` | 4 |
| 5 (`PC1005`, MOI) | 3 -> 4 | `[PC1001, PC1003, PC1003, PC1005, PC1004, PC1002, PC1005, PC1005, PC1006]` | 6 |
| 6 (`PC1005`, MOI) | 4 -> 5 | `[PC1001, PC1003, PC1003, PC1005, PC1005, PC1002, PC1004, PC1005, PC1006]` | 8 |
| 7 (`PC1005`, MOI) | 5 -> 6 | `[PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1004, PC1002, PC1006]` | 10 |
| 8 (`PC1006`, MOI) | 6 -> 7 | `[PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006, PC1002, PC1004]` | 12 |

Kết quả cuối: `compact(orders)` trả về `(7, 12)` — 7 đơn `MOI` giữ nguyên thứ tự ở đầu, 2 đơn `HUY` (`PC1002`, `PC1004`) ở cuối, tổng cộng 12 lần gán.

## 4. remove trong vòng lặp và dồn tại chỗ

| Cách | Số phần tử bị dịch | Big-O |
| --- | --- | --- |
| remove trong vòng lặp | Mỗi lần xóa 1 đơn ở đầu/giữa phải dịch toàn bộ phần sau sang trái; với n đơn và n/2 đơn hủy phải dịch khoảng `n^2 / 4` lượt (với 200.000 đơn khoảng 10 tỷ lượt dịch). | O(n^2) |
| Dồn tại chỗ | Mỗi phần tử chỉ đọc đúng 1 lần và hoán đổi tối đa 1 lần; tổng số lượt gán tối đa `2n` (với 200.000 đơn tối đa 400.000 lượt). | O(n) |

**Vì sao `del orders[k:]` ở cuối chỉ chạy một lần là chấp nhận được?**

- Vì phần bị cắt `orders[k:]` nằm ở **cuối danh sách**, Python chỉ cần giảm kích thước list và giải phóng các phần tử từ vị trí `k` đến cuối mà **không phải dịch chuyển bất kỳ phần tử nào phía sau** (vì không có phần tử nào sau nó).
- Chi phí giải phóng `n - k` phần tử ở cuối chỉ là `O(n - k) <= O(n)` và chỉ chạy **duy nhất 1 lần** sau vòng lặp, nên tổng độ phức tạp của `drop_cancelled` vẫn giữ nguyên là `O(n)`.
