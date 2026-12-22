# Đề xuất và phân tích giải pháp: giá tham chiếu

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| kth_cheapest_v1 | prices (list[int]), k (int, 1 <= k <= len(prices)) | Giá thấp thứ k (int) | Giá trùng vẫn tính đủ từng món (Bẫy 1); không sửa prices (Bẫy 4) |
| kth_cheapest_v2 | prices (list[int]), k (int, 1 <= k <= len(prices)) | Giá thấp thứ k (int), khớp v1 trên mọi đầu vào | Giá trùng vẫn tính đủ từng món (Bẫy 1); không sửa prices (Bẫy 4) |
| reference_line | prices (list[int]), k (int) | "Giá thấp thứ <k>: <giá> nghìn" | prices rỗng: "Không có sản phẩm" (kiểm tra trước k); k < 1 hoặc k > len(prices): "k phải từ 1 đến <n>"; 5.000 món gọi 100 lần xong < 2s |

## 2. Giải pháp 1: ý tưởng, minh họa, giải thuật từng bước

- Ý tưởng: Tạo một bản sao của prices để không làm đổi dữ liệu gốc, sau đó dùng Insertion Sort sắp xếp tăng dần toàn bộ bản sao rồi lấy phần tử ở chỉ số k - 1.
- Minh họa với [259, 99, 149, 389, 129, 99, 459, 75, 199], k = 3: Sau khi chèn tuần tự từng phần tử, bản sao thành [75, 99, 99, 129, 149, 199, 259, 389, 459], phần tử thứ 3 (chỉ số 2) là 99.
- Giải thuật từng bước:
  - B1: Sao chép arr = list(prices).
  - B2: Lặp i từ 1 đến len(arr) - 1: lưu key = arr[i], dịch các phần tử đứng trước lớn hơn key sang phải 1 ô, đặt key vào vị trí trống.
  - B3: Trả về arr[k - 1].

## 3. Giải pháp 2: ý tưởng, minh họa, giải thuật từng bước

- Ý tưởng: Dùng Selection Sort từng phần trên bản sao arr = list(prices), chỉ chạy đúng k lượt thay vì sắp xếp hết mảng. Sau lượt thứ k, k phần tử nhỏ nhất đã nằm đúng ở arr[0 .. k-1], nên chỉ cần trả về arr[k - 1].
- Minh họa với [259, 99, 149, 389, 129, 99, 459, 75, 199], k = 3:
  - Lượt 1 đưa 75 về đầu; lượt 2 giữ 99; lượt 3 đưa 99 còn lại về vị trí chỉ số 2. Dừng ngay và lấy arr[2] = 99.
- Giải thuật từng bước:
  - B1: Sao chép arr = list(prices), đặt n = len(arr).
  - B2: Lặp i từ 0 đến k - 1:
    - Tìm min_idx là vị trí của phần tử nhỏ nhất trong đoạn arr[i .. n - 1].
    - Đổi chỗ arr[i] và arr[min_idx].
  - B3: Trả về arr[k - 1].

## 4. Số phép so sánh và số đo

- Công thức số phép so sánh (theo n và k):
  - Giải pháp 1 (Insertion Sort toàn bộ): tốt nhất $n - 1$, trung bình $\approx \frac{n(n - 1)}{4}$, xấu nhất $\frac{n(n - 1)}{2}$.
  - Giải pháp 2 (Selection Sort k lượt): luôn cố định $\sum_{i=0}^{k-1}(n - 1 - i) = k \cdot n - \frac{k(k + 1)}{2}$ (với k = 3 là 3n - 6).

- Kiểm chứng bằng biến đếm và đo timeit (k = 3, hạt giống cố định random.Random(15)):

| n | Giải pháp 1 (đếm) | Giải pháp 2 (đếm) | Giải pháp 1 (ms) | Giải pháp 2 (ms) |
|---|---|---|---|---|
| 1.000 | 257.274 | 2.994 | 28.15 | 0.23 |
| 2.000 | 1.015.346 | 5.994 | 112.62 | 0.33 |
| 4.000 | 4.052.561 | 11.994 | 510.87 | 0.63 |

Phiên bản Python, máy đo: Python 3.14.5

## 5. So sánh theo 5 tiêu chí

| Tiêu chí | Giải pháp 1 (Insertion Sort toàn bộ) | Giải pháp 2 (Selection Sort k lượt) |
|---|---|---|
| Thời gian (Big-O) | $O(n^2)$ | $O(k \cdot n)$ (khi k nhỏ là $O(n)$) |
| Bộ nhớ phụ (Big-O) | $O(n)$ (do tạo bản sao list(prices)) | $O(n)$ (do tạo bản sao list(prices)) |
| Kết quả đo (n = 4.000, k = 3) | 510.87 ms | 0.63 ms (nhanh hơn ~810 lần) |
| Dễ đọc, dễ bảo trì | Ngắn gọn, quen thuộc | Ngắn gọn, dễ hiểu, dễ kiểm soát số lượt k |
| Phù hợp bối cảnh (k nhỏ, gọi nhiều lần) | Không đạt: với 5.000 món gọi 100 lần sẽ mất hàng chục giây (> 2s) | Rất phù hợp: chỉ duyệt 3 lượt, 5.000 món gọi 100 lần xong rất nhanh (< 2s) |

## 6. Lựa chọn và lý do

- Lựa chọn cho reference_line: Chọn Giải pháp 2 (kth_cheapest_v2) vì trong bài toán định giá Lazada, k thường rất nhỏ (k = 3), danh mục lại có hàng nghìn món và trang đăng bán được mở liên tục. Thời gian $O(k \cdot n)$ giúp phản hồi gần như tức thì (0.63 ms với 4.000 món so với 510.87 ms của giải pháp 1).
- Khi nào lựa chọn này không còn tốt?
  1. Khi k gần bằng n (ví dụ k = n/2 hoặc k = n): $O(k \cdot n)$ trở thành $O(n^2)$, không còn lợi thế so với sắp xếp toàn bộ (thậm chí chậm hơn Insertion Sort nếu mảng gần như đã xếp sẵn).
  2. Khi cần hỏi nhiều giá trị k khác nhau cho cùng một danh mục (ví dụ lấy cùng lúc giá thấp thứ 3, thứ 5, trung vị, thứ 90): gọi kth_cheapest_v2 nhiều lần sẽ lặp lại việc quét mảng, khi đó sắp xếp 1 lần (bằng thuật toán $O(n \log n)$) rồi tra arr[k - 1] trong $O(1)$ sẽ tốt hơn.

## 7. Chạy tay (k = 3)

Ví dụ gốc: [259, 99, 149, 389, 129, 99, 459, 75, 199] (n = 9, k = 3).

### Giải pháp 1 (Insertion Sort toàn bộ bản sao)
- Lượt i = 1 (key = 99, 1 phép so sánh): [99, 259, 149, 389, 129, 99, 459, 75, 199]
- Lượt i = 2 (key = 149, 2 phép so sánh): [99, 149, 259, 389, 129, 99, 459, 75, 199]
- Lượt i = 3 (key = 389, 1 phép so sánh): [99, 149, 259, 389, 129, 99, 459, 75, 199]
- Lượt i = 4 (key = 129, 4 phép so sánh): [99, 129, 149, 259, 389, 99, 459, 75, 199]
- Lượt i = 5 (key = 99, 5 phép so sánh): [99, 99, 129, 149, 259, 389, 459, 75, 199]
- Lượt i = 6 (key = 459, 1 phép so sánh): [99, 99, 129, 149, 259, 389, 459, 75, 199]
- Lượt i = 7 (key = 75, 7 phép so sánh): [75, 99, 99, 129, 149, 259, 389, 459, 199]
- Lượt i = 8 (key = 199, 4 phép so sánh): [75, 99, 99, 129, 149, 199, 259, 389, 459]
- Tổng số phép so sánh: 1 + 2 + 1 + 4 + 5 + 1 + 7 + 4 = 25 phép. Kết quả arr[2] = 99.

### Giải pháp 2 (Selection Sort 3 lượt)
- Lượt i = 0 (tìm min trên arr[0..8], 8 phép so sánh, đổi 259 với 75): [75, 99, 149, 389, 129, 99, 459, 259, 199]
- Lượt i = 1 (tìm min trên arr[1..8], 7 phép so sánh, 99 đã nhỏ nhất): [75, 99, 149, 389, 129, 99, 459, 259, 199]
- Lượt i = 2 (tìm min trên arr[2..8], 6 phép so sánh, đổi 149 với 99 ở vị trí 5): [75, 99, 99, 389, 129, 149, 459, 259, 199]
- Tổng số phép so sánh: 8 + 7 + 6 = 21 phép. Dừng và trả về arr[2] = 99.
