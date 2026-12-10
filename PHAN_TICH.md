# Phân tích lỗi: ước lượng chi phí thao tác

## 1. Các tham chiếu phải dịch

| Thao tác     | Tham chiếu phải dịch | Số lượng | Mã hiện tại |
|--------------|----------------------|----------|-------------|
| pop(0)       | B, C, D, E, F        |    5     |      6      |
| pop(5)       | Không có             |    0     |      1      |
| insert(0, x) | A, B, C, D, E, F     |    6     |      5      |
| insert(6, x) | Không có             |    0     |      1      |

## 2. pop(-1)
- Cách mã hiện tại tính: Với `n = 6` và `i = -1`, điều kiện `-6 <= -1 < 6` thỏa mãn, nhưng mã **không chuẩn hóa chỉ số âm mà đem `i = -1` thay thẳng vào công thức sai `n - i`: `6 - (-1) = 7`. Do đó nó báo dịch `7` tham chiếu (nhiều hơn cả `pop(0)`).
- **Chỉ số cần quy đổi:** Chỉ số âm `i` (với `-n <= i < 0`) phải được đổi thành chỉ số dương tương ứng `i + n`. Với `i = -1` và `n = 6`, chỉ số tương ứng là `-1 + 6 = 5` (phần tử cuối cùng). Sau khi áp dụng công thức đúng `n - i - 1`: `6 - 5 - 1 = 0` tham chiếu phải dịch.

## 3. insert(99, x)
- Vì sao ra số âm: Với `n = 6` và `i = 99`, mã hiện tại có kẹp `if i > n: i = n` nên `i` trở thành `6`, nhưng sau đó lại áp công thức sai `n - i - 1`: `6 - 6 - 1 = -1`.
- Kẹp chỉ số rồi áp công thức đúng: Khi kẹp `i = 99` về `n = 6` và dùng công thức đúng `n - i`, kết quả là `6 - 6 = 0` tham chiếu phải dịch.

## 4. queue_cost: vì sao gấp đôi; công thức đóng
- Vì sao kết quả lớn gần gấp đôi: Mã hiện tại tính `k * shift_cost("pop", n, 0)` (với công thức `pop` sai là `n` thay vì `n - 1`), tức là giả định mọi lần `pop(0)` đều dịch `n` tham chiếu (hàng không bao giờ ngắn đi). Thực tế, sau mỗi lần lấy người ở đầu hàng, số phần tử còn lại giảm đi 1 nên số lần dịch giảm dần (`n - 1`, `n - 2`, ..., `n - k`). Trung bình mỗi lần chỉ dịch khoảng `n / 2` tham chiếu thay vì `n`, nên tổng ước lượng cũ bị phóng đại gần gấp đôi (với `n = k = 200.000`, mã cũ ra `40.000.000.000`, gấp đôi `19.999.900.000`).

- Công thức đóng khi `k = n`:
  sum_{t=0}^{n-1} (n - 1 - t) = (n - 1) + (n - 2) + \dots + 1 + 0 = frac{n(n - 1)}{2}

## 5. Hàng 200.000 người: pop(0) và đảo một lần rồi pop()
- Phục vụ bằng `pop(0)` liên tiếp:
  - Tổng số tham chiếu dịch: frac{200.000 \times 199.999}{2} = 19.999.900.000$ (approx 2 \times 10^{10} tham chiếu).
  - Độ phức tạp thời gian: mathcal{O}(n^2).
- Đảo hàng một lần rồi phục vụ bằng `pop()`:
  - Đảo list `n` phần tử một lần tốn khoảng $n$ thao tác hoán đổi/dịch chuyển (với n = 200.000, cỡ 10^5–2 \times 10^5 bước, không phải dịch phần tử phía sau khi `pop()` ở cuối).
  - Mỗi lần `pop()` ở cuối danh sách tốn `0` tham chiếu phải dịch (mathcal{O}(1) mỗi lần, tổng mathcal{O}(n) cho n lần `pop()`).
  - Tổng chi phí giảm từ hàng chục tỷ tham chiếu xuống còn hàng trăm nghìn bước — tiết kiệm gấp hàng trăm nghìn lần so với `pop(0)` liên tiếp.
  - Độ phức tạp thời gian: mathcal{O}(n).

## 6. Bộ dữ liệu thử

|                Dữ liệu               |          Kết quả mong đợi         |    Sau khi sửa   |
|----------------------------------------------|-----------------------------------|------------------|
| shift_cost("pop", 0, 0) (list rỗng)          | ValueError("chỉ số không hợp lệ") | Raise ValueError |
| shift_cost("pop", 6, -6) (chỉ số -n)         |                 5                 |         5        |
| shift_cost("insert", 6, -99) (chỉ số rất âm) |                 6                 |         6        |
| queue_cost(5, 9) (k > n)                     |    `10` (`4 + 3 + 2 + 1 + 0`)     |        10        |
