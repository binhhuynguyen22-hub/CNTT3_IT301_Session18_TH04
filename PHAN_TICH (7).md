# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Input / Output

| Chức năng        | Dữ liệu nhập (kiểu)                    | Hợp lệ                                                    | Lỗi / bẫy                                                                                                           |
| ---------------- | -------------------------------------- | --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| 1. Xem bưu cục   | Không nhập                             | `<stt>. <tên>: <k> bưu phẩm`                              | —                                                                                                                   |
| 2. Nhận bưu phẩm | `office_text, code, time_text` (`str`) | `Đã nhận <MÃ> tại bưu cục <TÊN>`                          | Kiểm tra đúng thứ tự: số bưu cục → mã `VPxxxx` & trùng → giờ `06:00–21:00` → giờ không sớm hơn món cuối             |
| 3. Bảng kê chung | Không nhập                             | Danh sách đã trộn + `Tổng <n> bưu phẩm, <c> phép so sánh` | Rỗng → `[]`, `0` phép; 1 bưu cục → list mới; không sửa dữ liệu gốc; cùng giờ theo thứ tự bưu cục                    |
| 4. Khung giờ     | `start_text, end_text` (`str`)         | Các món có `start <= giờ <= end`                          | `start > end` → `Lỗi: Giờ bắt đầu không được muộn hơn giờ kết thúc`; rỗng → `Không có bưu phẩm trong khung giờ này` |
| 5. Thoát         | `choice` (`str`)                       | `Tạm biệt!`                                               | Ngoài `1-5` → `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`                                                 |

## 2. Luồng chương trình

1. Khởi tạo `offices = make_offices()`, lặp đọc `choice` (`1–5`).
2. `1`: in số bưu phẩm từng bưu cục.
3. `2`: nhập số bưu cục, mã, giờ → `add_parcel` (bắt `ValueError`).
4. `3`: `merge_all` → `show_rows` + in tổng số bưu phẩm và phép so sánh.
5. `4`: nhập giờ đầu, giờ cuối → `in_window` (bắt `ValueError`). `5`: thoát. Khác: báo nhập `1–5`.

## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay

- **Giải thuật `merge_all`:** B1: `merged = []`, `total = 0`. B2: duyệt từng bưu cục `(tên, parcels)`, gọi `merged, c = merge_two(merged, parcels)`, cộng `total += c`. B3: trả `(merged, total)`.

```mermaid
flowchart LR
    S(["Bắt đầu"]) --> I["merged=[], total=0"]
    I --> L{"Còn bưu cục?"}
    L -- "Có" --> M["merged, c = merge_two(merged, parcels); total += c"]
    M --> L
    L -- "Không" --> E(["Trả (merged, total)"])
```

- **Chạy tay trên `make_offices()`:**

| Sau bưu cục  | Kết quả (`merged`)                                                                 | Phép so sánh (tổng) |
| ------------ | ---------------------------------------------------------------------------------- | ------------------- |
| 1. Cầu Giấy  | `['VP1001', 'VP1004', 'VP1007']`                                                   | `+0 = 0`            |
| 2. Hà Đông   | `['VP1001', 'VP1002', 'VP1004', 'VP1005', 'VP1007']`                               | `+4 = 4`            |
| 3. Long Biên | `['VP1003', 'VP1001', 'VP1002', 'VP1004', 'VP1006', 'VP1005', 'VP1007', 'VP1008']` | `+7 = 11`           |

## 4. Quy định cùng giờ

Khi trộn `merge_two(merged, parcels)`, mọi bưu phẩm ở `merged` (`left`) đều thuộc các bưu cục đứng trước. Điều kiện `<=` luôn ưu tiên `left` khi bằng giờ nên bưu cục đứng trước luôn đi trước (ví dụ `VP1001` trước `VP1002` ở `07:10`, `VP1004` trước `VP1006` ở `08:40`).

## 5. Chi phí khi có k bưu cục

- Với `k` bưu cục, mỗi bưu cục `m` bưu phẩm, trộn lần lượt chép: `m + 2m + 3m + ... + km = k(k+1)m/2 ≈ k²·m/2` phần tử (tốn `O(k²·m)`).
- **Cách tốt hơn:** trộn theo **từng cặp chia đôi (cây trộn)** như Merge sort (hoặc dùng **min-heap** cỡ `k`), giảm chi phí xuống còn `O(k·m log k)`.
