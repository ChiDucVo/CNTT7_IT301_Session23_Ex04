# Phân tích lỗi: công cụ đọc tỉ lệ khi n gấp đôi

## 1. Tính tay ratios của bảng quét tuần tự

Với bảng `scan = [(1000, 0.020), (2000, 0.041), (4000, 0.080), (8000, 0.163)]`:

| Dòng | Mã hiện tại (phép chia, kết quả) | Theo đặc tả (phép chia, kết quả) |
|---|---|---|
| `2.000` | `0.041 / 0.020 = 2.05` (`2.0`) | `0.041 / 0.020 = 2.05` (`2.0`) |
| `4.000` | `0.080 / 0.020 = 4.0` (**chia sai**) | `0.080 / 0.041 ≈ 1.951` (`2.0`) |
| `8.000` | `0.163 / 0.020 = 8.15` (`8.2`, **chia sai**) | `0.163 / 0.080 = 2.0375` (`2.0`) |

- **Các dòng chia sai:** Dòng `4.000` (`k = 2`) và dòng `8.000` (`k = 3`), vì mẫu số dùng `rows[0][1]` thay vì `rows[k - 1][1]`.

## 2. Vì sao tỉ lệ tăng dần 2, 4, 8

- Với hàm $O(n)$, mỗi khi $n$ tăng gấp đôi thì thời gian chạy tăng gấp đôi ($T(2n) \approx 2 T(n)$).
- Khi mã hiện tại luôn chia cho dòng đầu tiên `rows[0][1]` ($T(1000)$), phép tính ở các dòng tiếp theo thực chất là:
  - Dòng `2.000`: so sánh $T(2000)$ với $T(1000)$ ($2\times$).
  - Dòng `4.000`: so sánh $T(4000)$ với **$T(1000)$** ($4\times$) thay vì $T(2000)$.
  - Dòng `8.000`: so sánh $T(8000)$ với **$T(1000)$** ($8\times$) thay vì $T(4000)$.
- Do $n$ tăng $2, 4, 8$ lần so với mốc đầu `1.000`, hàm $O(n)$ bị ra chuỗi tỉ lệ `2, 4, 8` và bị kết luận nhầm là $O(n^2)$.

## 3. Lỗi thứ tự hai ngưỡng trong guess

Chạy tay `guess(1.0)` trên mã hiện tại:
- Câu lệnh `if` được xét đầu tiên là **`if ratio < 3:`**. Vì `1.0 < 3` là **`True`**, hàm trả về ngay **`"O(n) hoặc O(n log n)"`**.
- **Vì sao nhánh `ratio < 1.5` không bao giờ chạy tới:** Mọi số thực nhỏ hơn `1.5` đều đương nhiên nhỏ hơn `3`, nên luôn bị bắt ở nhánh `if ratio < 3:` ở phía trên trước khi xuống tới `if ratio < 1.5:`. Phải kiểm tra ngưỡng nhỏ hơn (`ratio < 1.5`) trước rồi mới kiểm tra `ratio < 3`.

## 4. Bảng một dòng

- **Vì sao gây `IndexError`:** Khi `rows = [(1000, 0.5)]` (chỉ có 1 dòng), `ratios(rows)` trả về list rỗng `[]`. Trong `verdict`, biểu thức **`values[-1]`** ở dòng `return f"tỉ lệ {shown} → {guess(values[-1])}"` cố lấy phần tử cuối của list rỗng nên phát sinh **`IndexError: list index out of range`**.
- **Sau khi sửa:** Kiểm tra `if not values:` (bảng có ít hơn 2 dòng), `verdict` trả về chuỗi **`"chưa đủ số đo (cần ít nhất 2 kích thước)"`**.

## 5. Bảng so từng cặp

- **Sau khi sửa `ratios`, kết luận của bảng `pairs` KHÔNG đổi:** vẫn là **`O(n²)`** (nhưng dãy tỉ lệ sửa từ `[4.0, 16.4, 66.1]` thành `[4.0, 4.1, 4.0]`).
- **Vì sao lỗi của `ratios` không lộ ra ở dòng kết luận trên mã hiện tại:** Đối với hàm $O(n^2)$, dòng cuối chia cho dòng đầu cho tỉ lệ $66.1$ cũng $\ge 3$, mà chia đúng cho dòng ngay trước cho tỉ lệ $4.0$ cũng $\ge 3$, nên cả hai đều rơi vào nhánh trả về `"O(n²)"`.

## 6. Vì sao nhận định theo tỉ lệ cuối

- Ở kích thước dữ liệu nhỏ (`n = 1.000` hay `2.000`), thời gian chạy thực tế rất nhỏ (vài micro/mili giây) nên dễ bị nhiễu bởi chi phí khởi tạo, hệ điều hành hoặc bộ nhớ đệm; tại kích thước lớn nhất (tỉ lệ cuối), số hạng bậc cao chiếm ưu thế nên tỉ lệ phản ánh đúng bản chất tăng trưởng của thuật toán nhất.
- **Ví dụ bảng số đo có tỉ lệ đầu và tỉ lệ cuối cho hai kết luận khác nhau:**
  `rows = [(1, 1.0), (2, 4.4), (4, 8.6)]`
  - Tỉ lệ đầu: `4.4 / 1.0 = 4.4` $\rightarrow$ `O(n²)`.
  - Tỉ lệ cuối: `8.6 / 4.4 ≈ 1.95` $\rightarrow$ `O(n) hoặc O(n log n)`.

## 7. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Bảng rỗng: `verdict([])` | `"chưa đủ số đo (cần ít nhất 2 kích thước)"` | `"chưa đủ số đo (cần ít nhất 2 kích thước)"` |
| Bảng một dòng: `verdict([(1000, 0.5)])` | `"chưa đủ số đo (cần ít nhất 2 kích thước)"` | `"chưa đủ số đo (cần ít nhất 2 kích thước)"` |
| Tỉ lệ đúng bằng `1.5`: `guess(1.5)` | `"O(n) hoặc O(n log n)"` | `"O(n) hoặc O(n log n)"` |
| Tỉ lệ đúng bằng `3.0`: `guess(3.0)` | `"O(n²)"` | `"O(n²)"` |
| Tỉ lệ nhỏ hơn `1`: `guess(0.7)` | `"O(1) hoặc O(log n)"` | `"O(1) hoặc O(log n)"` |
