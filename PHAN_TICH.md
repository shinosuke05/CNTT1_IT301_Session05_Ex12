# Phân tích và thiết kế: dọn danh sách đơn tại chỗ

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| remove_cancelled | orders: list các tuple (mã, trạng thái) (str, str) | int: số đơn đã hủy bị xóa tại chỗ | Không có hủy / rỗng: 0, giữ [] ; Toàn bộ hủy: len(orders), thành [] ; Không tạo list mới (is giữ nguyên) |
| keep_last | orders: list ; k: int | int: số đơn cũ bị bỏ tại chỗ | k >= len(orders): 0, giữ nguyên ; k <= 0: len(orders), thành [] ; Không tạo list mới (is giữ nguyên) |
| cleanup_message | orders: list các tuple (mã, trạng thái) ; k: int | str: "Đã xóa <x> đơn hủy, bỏ <y> đơn cũ, còn <z> đơn." | Đúng theo x từ remove_cancelled, y từ keep_last, z = len(orders) |

## 2. Bản cũ: vì sao bỏ sót, số tham chiếu phải dịch
Khi duyệt tiến bằng for (hoặc chỉ số tăng dần) và gọi orders.remove(item) ngay khi gặp phần tử hủy:
1. Sau khi xóa phần tử tại vị trí i, mọi phần tử từ i + 1 trở đi dồn sang trái 1 ô; ở bước lặp kế tiếp chỉ số nhảy tới i + 1 nên phần tử từng đứng ở i + 1 bị bước qua. Với ví dụ có GF2 rồi GF3 đứng liền nhau: khi xóa GF2, GF3 lùi về đúng vị trí của GF2, vòng lặp tiến sang ô kế tiếp nên GF3 bị bỏ sót.
2. Mỗi lần remove phải quét tìm phần tử từ đầu rồi dịch m phần tử phía sau sang trái (m tham chiếu). Trên n đơn có c đơn hủy (mỗi lần dịch trung bình ~n / 2 tham chiếu), tổng số tham chiếu phải dịch là khoảng c  (n / 2) (với 200.000 đơn có ~66.667 đơn hủy, số tham chiếu dịch lên tới hàng tỉ thao tác, vượt xa giới hạn 1 giây).

## 3. Cách dọn một lượt; chạy tay ví dụ

Dùng kỹ thuật hai con trỏ đọc/ghi (read, write) trên chính orders:
- write = 0 đánh dấu vị trí sẽ ghi đơn hợp lệ tiếp theo.
- read duyệt từ 0 đến len(orders) - 1: nếu not is_cancelled(orders[read][1]), gán orders[write] = orders[read] và tăng write += 1.
- Cuối vòng lặp, cắt bỏ phần đuôi thừa bằng del orders[write:] (hoặc orders[write:] = []), trả về len(orders_ban_dau) - write (hoặc biến đếm removed).

Chạy tay trên ví dụ 7 đơn: [GF1(DONE), GF2(CANCELLED), GF3(cancelled), GF4(DONE), GF5(PENDING), GF6(Cancelled), GF7(DONE)]:

| Bước | Chỉ số đọc | Chỉ số ghi | List |
|---|---|---|---|
| Khởi tạo | read = 0 | write = 0 | [GF1, GF2, GF3, GF4, GF5, GF6, GF7] |
| read = 0 (GF1 giữ) | 0 | 0 -> 1 | [GF1, GF2, GF3, GF4, GF5, GF6, GF7] |
| read = 1, 2 (GF2, GF3 hủy) | 1 -> 2 | 1 | [GF1, GF2, GF3, GF4, GF5, GF6, GF7] |
| read = 3 (GF4 giữ) | 3 | 1 -> 2 | [GF1, GF4, GF3, GF4, GF5, GF6, GF7] |
| read = 4 (GF5 giữ) | 4 | 2 -> 3 | [GF1, GF4, GF5, GF4, GF5, GF6, GF7] |
| read = 5 (GF6 hủy) | 5 | 3 | [GF1, GF4, GF5, GF4, GF5, GF6, GF7] |
| read = 6 (GF7 giữ) | 6 | 3 -> 4 | [GF1, GF4, GF5, GF7, GF5, GF6, GF7] |
| Cắt đuôi orders[4:] | Kết thúc | write = 4 | [GF1, GF4, GF5, GF7] (xóa 3 đơn) |

## 4. keep_last có ghi đè không
- keep_last dời k đơn cuối lên đầu có bị ghi đè đơn chưa kịp dời không? Với 0 < k < len(orders), ta đặt start = len(orders) - k và duyệt i từ 0 đến k - 1, gán orders[i] = orders[start + i]. Khi k <= len(orders) / 2 thì start >= k, vùng đích [0 .. k - 1] nằm hoàn toàn tách biệt bên trái vùng nguồn [start .. len - 1] nên không đè phần tử nguồn nào. Ngay cả khi k > len(orders) / 2 (vùng nguồn và đích có giao nhau), chiều gán từ trái sang phải (i = 0, 1, ..., k - 1) luôn đọc orders[start + i] trước khi ghi đè lên orders[i] (vì start + i > i), nên không bao giờ ghi đè lên phần tử chưa kịp đọc/dời. Cuối cùng cắt del orders[k:] và trả về start.
- Đề xuất orders = [o for o in orders if not is_cancelled(o[1])]: KHÔNG đáp ứng sửa tại chỗ. Việc gán orders = [...] chỉ đổi tham chiếu của biến cục bộ orders sang một list mới tạo, còn list gốc bên ngoài (mà màn hình, bộ đếm doanh thu hay biến same đang trỏ tới) không hề đổi; kiểm chứng thấy same is orders trả về False.
- Lệnh cắt đuôi (del orders[write:] hoặc orders[write:] = []): Tốn $O(n - \text{write})$ thao tác (tối đa $O(n)$ khi xóa toàn bộ hoặc bỏ nhiều phần tử ở keep_last). Không làm thay đổi Big-O của cả hàm vì bản thân vòng lặp duyệt/dịch đã tốn $O(n)$, nên $O(n) + O(n) = O(n)$.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| 7 đơn mẫu (GF1..GF7), remove_cancelled + keep_last(..., 3) | Xóa 3, còn [GF1, GF4, GF5, GF7]; bỏ 1, còn [GF4, GF5, GF7], same is orders là True | Khớp hoàn toàn (3, [GF1, GF4, GF5, GF7]; 1, [GF4, GF5, GF7]; True) |
| Không có đơn hủy [("A", "DONE")] | Trả 0, giữ [("A", "DONE")] | Khớp hoàn toàn (0, [("A", "DONE")]) |
| Toàn bộ đơn hủy hoặc list rỗng [] | Toàn hủy trả 2, thành []; [] trả 0, giữ [] | Khớp hoàn toàn |
| keep_last biên (k = 5, 3, 1, 0, -4) | k >= len trả 0, giữ nguyên; k = 1 bỏ 2; k <= 0 xóa hết, thành [] | Khớp hoàn toàn |
| 200.000 đơn (k = 1000), cleanup_message | "Đã xóa 66667 đơn hủy, bỏ 132333 đơn cũ, còn 1000 đơn.", đầu "GF198500", chạy < 1s | Khớp hoàn toàn, chạy nhanh < 1s |

## 6. Độ phức tạp

| Cách | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Bản cũ | $O(c \cdot n)$ (trung bình $O(c \cdot n / 2)$, xấu nhất $O(n^2)$ khi hủy nhiều) | $O(1)$ |
| remove_cancelled | $O(n)$ | $O(1)$ |
| keep_last | $O(n)$ (thực tế dịch/sao chép $\min(k, n - k)$ phần tử khi $k > 0$, hoặc $O(n)$ khi cắt đuôi) | $O(1)$ |
