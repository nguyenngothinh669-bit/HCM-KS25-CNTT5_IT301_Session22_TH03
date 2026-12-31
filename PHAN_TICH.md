# Phân tích và thiết kế: khung giờ đông chuyến của Be

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem từng giờ | Không có | `<giờ>h: <số> chuyến` + `Có <n> giờ` | Không sửa list gốc |
| 2. Khung đông nhất | `k_text: str` (`1..n`) | `Đông nhất: <s>h-<s+k-1>h, <tổng> chuyến` | Bằng nhau chọn khung sớm nhất; `k` sai: `Lỗi: Số giờ phải là số nguyên từ 1 đến <n>` |
| 3. Khung vắng nhất | `k_text: str` (`1..n`) | `Vắng nhất: <s>h-<s+k-1>h, <tổng> chuyến` | Bằng nhau chọn khung sớm nhất; `k` sai báo lỗi như trên |
| 4. Trung bình trượt | `k_text: str` (`1..n`) | `Trung bình trượt <k> giờ (<m> khung): <v1> <v2> ...` (1 chữ số thập phân) | `k = 1` có `n` khung; `k = n` có 1 khung; `k` sai báo lỗi như trên |
| 5. Thoát | Không có | `Tạm biệt!` | Thoát vòng lặp menu bình thường |

## 2. Luồng chương trình

1. Khởi tạo `trips = make_trips()`, `hours = len(trips)`.
2. Lặp menu 1–5 trong `try ... except ValueError`:
   - `1`: in từng giờ `0h..23h` và `Có <hours> giờ`.
   - `2`: kiểm tra `k = check_window(..., hours)`, gọi `busiest(trips, k)` và in bằng `span(start, k)`.
   - `3`: kiểm tra `k = check_window(..., hours)`, gọi `quietest(trips, k)` và in bằng `span(start, k)`.
   - `4`: kiểm tra `k = check_window(..., hours)`, gọi `moving_average(trips, k)` và in danh sách làm tròn 1 chữ số thập phân.
   - `5`: in `Tạm biệt!` và `return`.
   - Mọi `ValueError` được bắt và in `Lỗi: <thông báo>`.

## 3. Các bước, lưu đồ của window_sums; chạy tay k = 3

- **Các bước `window_sums(trips, k)`**:
  - **B1**: Nếu `k <= 0` hoặc `k > len(trips)` → trả `[]`.
  - **B2**: Tính tổng khung đầu tiên `curr = sum(trips[:k])`, khởi tạo `sums = [curr]`.
  - **B3**: Với `i` từ `k` đến `len(trips) - 1`: cập nhật `curr += trips[i] - trips[i - k]`, thêm `curr` vào `sums`.
  - **B4**: Trả `sums`.

```mermaid
flowchart TD
    S(["Bắt đầu window_sums(trips, k)"]) --> C{"k <= 0 hoặc k > len(trips)?"}
    C -- Đúng --> EMP(["Trả []"])
    C -- Sai --> INIT["curr = sum(trips[:k]); sums = [curr]"]
    INIT --> LOOP{"i từ k đến n - 1?"}
    LOOP -- Hết --> RET(["Trả sums"])
    LOOP -- Còn --> SLIDE["curr += trips[i] - trips[i - k]; sums.append(curr)"] --> LOOP
```

- **Chạy tay với `k = 3` cho 5 khung đầu** (`trips[:7] = [40, 25, 15, 10, 20, 60, 180]`):

| Khung | Giờ thêm vào | Giờ bỏ ra | Tổng |
|---|---|---|---:|
| `0h-2h` | Khung đầu: `40 + 25 + 15` | — | `80` |
| `1h-3h` | `10` (giờ 3) | `40` (giờ 0) | `50` |
| `2h-4h` | `20` (giờ 4) | `25` (giờ 1) | `45` |
| `3h-5h` | `60` (giờ 5) | `15` (giờ 2) | `90` |
| `4h-6h` | `180` (giờ 6) | `10` (giờ 3) | `260` |

## 4. Số khung; dấu so sánh trong busiest

- **Số khung khi có `n` giờ và khung `k` giờ** (`1 <= k <= n`): có đúng `n - k + 1` khung (bắt đầu từ `0` đến `n - k`). Nếu `k > n`, không có đoạn liên tiếp nào đủ `k` giờ nên trả `[]` (0 khung).
- **Dấu so sánh trong `busiest`**: dùng **`>` ngặt** (`if sums[i] > best_val:`). Khi bằng nhau, điều kiện `>` trả `False` nên giữ nguyên khung đầu tiên đạt giá trị lớn nhất. Ví dụ với `k = 1`, giờ 8 có `510` (`best_idx = 8, best_val = 510`); đến giờ 18 cũng có `510`, `510 > 510` là `False` nên giữ `8h-8h` (nếu dùng `>=` sẽ bị ghi đè thành `18h-18h`).

## 5. Số phép cộng và Big-O

Với `n = 300.000`, `k = 100.000` (có `200.001` khung):
- **Bản cũ** (cộng lại từng khung): $200.001 \times 99.999 \approx \mathbf{2 \times 10^{10}}$ phép cộng → $O((n - k + 1) \cdot k)$.
- **Bản mới** (cửa sổ trượt): khung đầu `99.999` phép cộng + `200.000` bước trượt (mỗi bước 1 cộng, 1 trừ) → $\approx \mathbf{500.000}$ phép tính → Thời gian $O(n)$, bộ nhớ phụ $O(n - k + 1)$ (chạy thực tế dưới 2 giây).
