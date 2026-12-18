# Phân tích lỗi: dải Giá tốt

## 1. Chạy tay k = 3

List ban đầu: `[259, 99, 149, 389, 129, 99, 459, 75, 199]`

| Lượt | min_index | List sau lượt |
|---|---|---|
| 0 | 7 (giá 75) | [75, 99, 149, 389, 129, 99, 459, 259, 199] |
| 1 | 1 (giá 99; vị trí 5 cũng là 99 nhưng `<` chặt nên không thay) | [75, 99, 149, 389, 129, 99, 459, 259, 199] |
| 2 | 5 (giá 99) | [75, 99, 99, 389, 129, 149, 459, 259, 199] |

`prices[:3]` = `[75, 99, 99]` nên kết quả trả về đúng. Nhưng thuật toán xếp **tại chỗ** trên chính `prices`
của trang shop, nên sau khi gọi, trang shop nhận list đã bị xáo trộn
`[75, 99, 99, 389, 129, 149, 459, 259, 199]` thay vì thứ tự đăng bán. Giá trị trả về đúng
không nói gì về tác dụng phụ lên đối số.

## 2. Lỗi đổi list gốc

Dòng `prices[i], prices[min_index] = prices[min_index], prices[i]` hoán đổi phần tử trong list được truyền vào.
Cách sửa: chép list trước (`items = prices[:]`) rồi chạy Selection sort trên bản chép, giữ nguyên giải thuật
(vẫn đúng k lượt), `prices` không bị đụng tới.

## 3. Lỗi với k âm

- `range(-2)` rỗng nên vòng for chạy **0 lượt**, list không được sắp xếp.
- `prices[:-2]` bỏ hai phần tử cuối, nên trả về 7 trong 9 phần tử (gần hết list, chưa sắp xếp), không phải `[]`.
- k = 0 đúng chỉ do tình cờ: `prices[:0]` là `[]`. Với k âm, lát cắt đếm từ cuối nên không rỗng.
- Sửa: `if k <= 0: return []` ngay đầu hàm.

## 4. Lỗi khi k lớn hơn số món

List 4 món, k = 10: các lượt i = 0..3 chạy bình thường. Ở **lượt i = 4**,
`min_index = 4`, vòng trong `range(5, 4)` rỗng, rồi dòng
`prices[i], prices[min_index] = prices[min_index], prices[i]` truy cập `prices[4]`, nhưng list chỉ có chỉ số 0..3
nên báo `IndexError: list index out of range`. Sửa: `k = min(k, len(items))`.

## 5. Số phép so sánh của k lượt

Lượt i so sánh `n - 1 - i` lần, nên k lượt tốn
(n − 1) + (n − 2) + … + (n − k) = k·n − k(k+1)/2.

Với n = 2.000, k = 5: 1999 + 1998 + 1997 + 1996 + 1995 = **9.985** phép so sánh.
Xếp cả list: n(n − 1)/2 = **1.999.000** phép so sánh, gấp khoảng 200 lần.
Độ phức tạp thời gian: O(k·n) so với O(n²).

## 6. Khi nào chạy k lượt

Chạy k lượt có lợi khi k nhỏ hơn nhiều so với n (như 3 đến 6 món trong shop hàng nghìn món). Nó chỉ cần k·n phép so sánh
thay vì n²/2. Hai cách tốn như nhau khi k ≥ n − 1: lượt thứ n − 1 chạy hết
và lượt cuối không còn gì để so sánh, nên k lượt chính là xếp cả list (đều n(n − 1)/2 phép so sánh).
Khi k gần n, xếp cả list rồi cắt cũng không thiệt hơn.
(Selection sort không có điều kiện dừng sớm, nên với k = n − 1 hay k = n đều tốn n(n − 1)/2.)

## 7. Bộ nhớ phụ

Sau khi sửa, bộ nhớ phụ là **O(n)**: một bản chép của list (cộng O(k) cho list kết quả, k ≤ n). Muốn giữ list gốc
mà không chép cả list: chọn ra k giá nhỏ nhất bằng một mảng phụ chỉ k phần tử (mỗi lượt quét list gốc để tìm
giá nhỏ nhất lớn hơn các giá đã chọn, có xử lý giá trùng bằng cách đếm số lần hoặc ghi lại chỉ số đã dùng), hoặc dùng heap kích thước k.
Bộ nhớ phụ khi đó là O(k), đổi lại phải quét lại list gốc k lần.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `[]`, k = 3 (list rỗng) | `[]` | `[]` |
| `[5, 3, 8]`, k = 0 | `[]` | `[]` |
| `[5, 3, 8]`, k = -4 (k âm) | `[]` | `[]` |
| `[40, 10, 30]`, k = 7 (k lớn hơn số món) | `[10, 30, 40]` | `[10, 30, 40]` |
| `[50, 20, 50, 20, 35]`, k = 3 (giá trùng) | `[20, 20, 35]` | `[20, 20, 35]` |

Chạy `python gia_tot.py` in đúng kết quả mục 1 của đề, và `pytest -q` báo `5 passed`.
