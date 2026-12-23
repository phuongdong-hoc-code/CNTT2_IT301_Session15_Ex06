# Phân tích lỗi: dải Giá tốt

## 1. Chạy tay k = 3

Với `prices = [259, 99, 149, 389, 129, 99, 459, 75, 199]` và `k = 3`:

| Lượt (i) | min_index | List sau lượt |
|---|---|---|
| 0 | 7 (giá trị 75) | [75, 99, 149, 389, 129, 99, 459, 259, 199] |
| 1 | 1 (giá trị 99) | [75, 99, 149, 389, 129, 99, 459, 259, 199] |
| 2 | 5 (giá trị 99) | [75, 99, 99, 389, 129, 149, 459, 259, 199] |

**Vì sao kết quả `[75, 99, 99]` đúng mà trang shop vẫn bị lỗi?**
Hàm trả về `prices[:3]` đúng là 3 giá thấp nhất `[75, 99, 99]`. Tuy nhiên, thuật toán đã hoán đổi trực tiếp trên chính list `prices` được truyền vào, làm thứ tự các món còn lại trên trang shop bị xáo trộn từ `[259, 99, 149, 389, 129, 99, 459, 75, 199]` thành `[75, 99, 99, 389, 129, 149, 459, 259, 199]`[cite: 1, 3].

## 2. Lỗi đổi list gốc

- **Dòng gây lỗi:** Dòng hoán đổi trực tiếp trên list gốc:
  `prices[i], prices[min_index] = prices[min_index], prices[i]`[cite: 1]
- **Cách sửa:** Tạo một bản sao trước khi sắp xếp (`data = prices.copy()`) và thực hiện Selection sort trên `data`, sau đó trả về `data[:limit]`.

## 3. Lỗi với k âm

- Với `k = -2`: `range(-2)` là rỗng nên vòng lặp `for` chạy **0 lượt**[cite: 1].
- Sau đó hàm trả về `prices[:-2]`. Trong Python, chỉ số cắt âm `-2` nghĩa là lấy từ đầu đến trước 2 phần tử cuối cùng (bỏ 2 phần tử cuối), nên hàm trả về `[75, 99, 99, 389, 129, 149, 459]` (7 phần tử) thay vì `[]`.
- **Vì sao `k = 0` tình cờ đúng?** Vì `range(0)` chạy 0 lượt và lát cắt `prices[:0]` trong Python tình cờ trả về list rỗng `[]`.

## 4. Lỗi khi k lớn hơn số món

Với list 4 món `[120, 80, 95, 60]` (các chỉ số hợp lệ là `0, 1, 2, 3`) và `k = 10`[cite: 1]:
- Lỗi xảy ra ở lượt **`i = 4`** (lượt thứ 5), tại dòng:
  `prices[i], prices[min_index] = prices[min_index], prices[i]`[cite: 1, 3]
- **Vì sao:** Ở lượt `i = 4`, chỉ số `4` đã vượt quá độ dài của list (`len(prices) == 4`), vòng lặp `for j in range(5, 4)` không chạy nên `min_index` vẫn là `4`. Khi truy cập `prices[4]`, Python báo `IndexError: list index out of range`[cite: 1, 3].

## 5. Số phép so sánh của k lượt

Công thức tổng số phép so sánh khi chạy $k$ lượt Selection sort trên $n$ phần tử (với $k \le n$):
$$(n - 1) + (n - 2) + \dots + (n - k) = k \cdot n - \frac{k(k + 1)}{2}$$

Tính cho **$n = 2.000, k = 5$**:
- **Chạy 5 lượt:** $5 \times 2000 - \frac{5 \times 6}{2} = 10000 - 15 = 9.985$ phép so sánh.
- **Xếp cả list (Selection sort đầy đủ, $n - 1 = 1999$ lượt):** $\frac{n(n - 1)}{2} = \frac{2000 \times 1999}{2} = 1.999.000$ phép so sánh.
- **So sánh:** Chạy 5 lượt chỉ tốn khoảng **0,5%** số phép so sánh so với xếp cả list (nhanh hơn gần **200 lần**).

## 6. Khi nào chạy k lượt

- **Nên chạy k lượt** khi $k$ rất nhỏ so với $n$ ($k \ll n$), ví dụ chỉ lấy vài món tiêu biểu (top 3–6) từ danh sách hàng nghìn sản phẩm.
- **Hai cách tốn như nhau** khi $k = n$ hoặc $k = n - 1$ (hoặc $k > n$, vì sau khi chặn `limit = min(k, n)` thì đều phải duyệt gần hết/hết toàn bộ mảng, độ phức tạp đều là $O(n^2)$).

## 7. Bộ nhớ phụ

- **Bộ nhớ phụ sau khi sửa:** $O(n)$ do phải tạo bản sao `data = prices.copy()` chứa toàn bộ $n$ phần tử.
- **Cách giữ list gốc mà không chép cả list (ý tưởng):**
  Có thể chỉ tạo một mảng phụ kích thước $k$ (hoặc dùng cấu trúc Min-Heap / Max-Heap kích thước $k$ chỉ chứa $k$ giá nhỏ nhất tìm được trong 1 lần duyệt mảng gốc). Cách này chỉ tốn $O(k)$ bộ nhớ phụ và hoàn toàn không chỉnh sửa `prices`. Hoặc lưu lại các chỉ số (index) của $k$ phần tử nhỏ nhất đã chọn vào một `set` kích thước $k$ và duyệt tìm phần tử nhỏ nhất bỏ qua các index đã chọn ($O(k)$ bộ nhớ phụ).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| List rỗng: `cheapest_k([], 3)` | `[]` | `[]` |
| `k = 0`: `cheapest_k([3, 1, 2], 0)` | `[]` | `[]` |
| `k` âm: `cheapest_k([3, 1, 2], -2)` | `[]` | `[]` |
| `k` lớn hơn số món: `cheapest_k([120, 80, 95, 60], 10)` | `[60, 80, 95, 120]` | `[60, 80, 95, 120]` |
| Giá trùng nhau: `cheapest_k([259, 99, 149, 99, 75, 99], 3)` | `[75, 99, 99]` | `[75, 99, 99]` |