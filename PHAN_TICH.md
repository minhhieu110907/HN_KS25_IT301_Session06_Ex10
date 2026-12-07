# Phân tích và thiết kế: hàng chờ đơn ở bếp trung tâm

## 1. Input / Output

| Thao tác | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `KitchenQueue(capacity)` | `capacity` (`int > 0`). | Khởi tạo hàng chờ rỗng với vùng `_data` cố định `capacity` ô `None`. | `capacity <= 0`, số thực hoặc chuỗi (`0`, `-3`, `2.5`, `"3"`): ném `ValueError("Sức chứa phải là số nguyên dương")`. |
| `enqueue(code)` | `code` (mã đơn, thường là `str` hoặc `int`). | Thêm `code` vào cuối hàng và trả về `True`. | Hàng đã đầy (`_size == _capacity`): không ghi đè, giữ nguyên hàng và trả về `False` (bẫy 1, bẫy 3). |
| `dequeue()` | Không có. | Lấy và trả về mã đơn đầu hàng, xóa tham chiếu ô cũ thành `None`. | Hàng rỗng (`_size == 0`): trả về `None` (bẫy 1). Sau khi lấy hết đơn, toàn bộ `_data` là `None` (bẫy 4). |
| `peek()`, `size()`, `is_full()`, `to_list()` | Không có. | `peek()`: mã đơn đầu (không xóa); `size()`: số đơn (`int`); `is_full()`: `bool`; `to_list()`: list đơn từ đầu tới cuối. | Hàng rỗng: `peek()` trả `None`, `size()` trả `0`, `is_full()` trả `False`, `to_list()` trả `[]`. Khi quay vòng: `to_list()` vẫn giữ đúng thứ tự cũ trước mới sau (bẫy 2). |

## 2. Thông tin cần lưu thêm; vùng lưu trữ qua từng bước của bẫy 2

Để không phải dồn phần tử khi lấy đơn đầu, ta dùng **hàng chờ vòng (Circular Queue)** trên mảng cố định `_data` kích thước `_capacity`, lưu thêm 2 chỉ số/biến nguyên:
- `_front`: chỉ số ô chứa đơn đứng đầu hàng (ban đầu `0`).
- `_size`: số đơn hiện có trong hàng (ban đầu `0`), từ đó suy ra ngay ô trống tiếp theo để ghi đơn mới mà không cần con trỏ `rear` riêng.

Minh họa vùng lưu trữ 3 ô (`_capacity = 3`) qua từng bước của **bẫy 2**:

| Bước | `_data` | Đầu hàng (`_front`) | Số đơn (`_size`) |
|---|---|---|---|
| Khởi tạo `KitchenQueue(3)` | `[None, None, None]` | `0` | `0` |
| `enqueue("A")`, `enqueue("B")`, `enqueue("C")` | `["A", "B", "C"]` | `0` | `3` |
| `dequeue()` $\rightarrow$ `"A"` | `[None, "B", "C"]` | `1` | `2` |
| `dequeue()` $\rightarrow$ `"B"` | `[None, None, "C"]` | `2` | `1` |
| `enqueue("D")` (ghi vào `(2 + 1) % 3 = 0`) | `["D", None, "C"]` | `2` | `2` |
| `enqueue("E")` (ghi vào `(2 + 2) % 3 = 1`) | `["D", "E", "C"]` | `2` | `3` |
| `to_list()` duyệt `i = 0..2` | Thứ tự đọc: ô `2` (`"C"`), `0` (`"D"`), `1` (`"E"`) | `2` | `3` |

## 3. Công thức ô ghi và ô đầu hàng

- **Ô ghi đơn mới (`enqueue`)**: `rear = (self._front + self._size) % self._capacity`
- **Ô đầu hàng mới sau khi lấy (`dequeue`)**: `self._front = (self._front + 1) % self._capacity`
- **Cơ chế quay về đầu vùng**: Phép chia lấy dư `% self._capacity` ánh xạ mọi chỉ số vượt quá `self._capacity - 1` quay vòng lại `0, 1, 2, ...`. Ví dụ với `_capacity = 3`, khi `_front = 2` và lấy 1 đơn, `(2 + 1) % 3 = 0`, tự động quay về ô đầu tiên của vùng nhớ mà không cần câu lệnh rẽ nhánh hay dịch mảng.
- **Nếu mở rộng vùng nhớ (như mảng động)**: Khi `_size == _capacity` và được cấp vùng mới `new_data` kích thước `new_capacity > _capacity`, ta **không** được chép nguyên xi `self._data` theo chỉ số `0.._capacity - 1` vì đơn đầu hàng đang nằm ở `_front` (có thể khác `0`). Ta phải chép tuần tự theo thứ tự logic của hàng:
  - Với `i` từ `0` đến `self._size - 1`: `new_data[i] = self._data[(self._front + i) % self._capacity]`
  - Sau khi chép xong, đặt lại `self._front = 0`, `self._data = new_data`, `self._capacity = new_capacity`.

## 4. So với list và `pop(0)`

- Với list Python thông thường dùng `pop(0)`, mỗi lần lấy đơn đầu hàng phải dịch toàn bộ các phần tử còn lại sang trái 1 ô.
- Trong kịch bản 200.000 đơn trên hàng 50 chỗ (khi hàng giữ tối đa 40–50 đơn trước khi lấy):
  - Nếu lấy 199.960 đơn lúc hàng có ~40 đơn: số tham chiếu phải dịch là $199.960 \times 40 \approx 7.998.400$ tham chiếu (nếu hàng đầy 50 chỗ thì $\approx 199.960 \times 49 \approx 9.798.040$ tham chiếu).
  - Với `KitchenQueue` (hàng chờ vòng): số tham chiếu phải dịch là **0** — mọi thao tác `enqueue`/`dequeue` đều tốn $O(1)$ bất kể `capacity` lớn đến đâu.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `KitchenQueue(0)`, `KitchenQueue(-3)`, `KitchenQueue(2.5)`, `KitchenQueue("3")` | Ném `ValueError("Sức chứa phải là số nguyên dương")` | Đạt (`test_suc_chua_sai`) |
| `q = KitchenQueue(2)`: `enqueue("A")`, `enqueue("B")`, `enqueue("C")` | `[True, True, False]`, `is_full() == True` | Đạt (`test_day_va_rong`) |
| `q = KitchenQueue(2)` rỗng: `dequeue()`, `peek()` | `None`, `None` | Đạt (`test_day_va_rong`) |
| Bẫy 2: `KitchenQueue(3)` đầy `A,B,C`, lấy 2, thêm `D,E`, gọi `to_list()` | `["C", "D", "E"]`, `is_full() == True` | Đạt (`test_vong_quanh`) |
| Bẫy 3: `KitchenQueue(1)` xen kẽ `enqueue(k)`, `enqueue(99)`, `dequeue()` 5 lần | `[True, False, k]` mỗi lượt | Đạt (`test_mot_cho`) |
| Bẫy 4: `KitchenQueue(3)` thêm `"A"` rồi `dequeue()` | Toàn bộ `q._data` đều là `None` | Đạt (`test_khong_giu_tham_chieu_thua`) |
| Bẫy 5: 200.000 lượt `enqueue`/`dequeue` trên `KitchenQueue(50)` | Hoàn thành < 1 giây, còn `199960..199999` | Đạt trong ~0.11s (`test_200000_thao_tac`) |

## 6. Độ phức tạp

| Thao tác | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `enqueue(code)` | $O(1)$ | $O(1)$ |
| `dequeue()` | $O(1)$ | $O(1)$ |
| `peek()` | $O(1)$ | $O(1)$ |
| `size()` | $O(1)$ | $O(1)$ |
| `is_full()` | $O(1)$ | $O(1)$ |
| `to_list()` | $O(\text{size}) \le O(\text{capacity})$ | $O(\text{size})$ cho list kết quả |
| Tổng bộ nhớ của `KitchenQueue(capacity)` | — | $O(\text{capacity})$ cho `_data` |
