# Phân tích và thiết kế: hàng chờ đơn ở bếp trung tâm

## 1. Input / Output

| Thao tác | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `KitchenQueue(capacity)` | capacity: số nguyên (int) | Khởi tạo đối tượng KitchenQueue rỗng với sức chứa capacity | Báo lỗi ValueError("Sức chứa phải là số nguyên dương") nếu capacity không phải int (như float, str, bool) hoặc <= 0 |
| `enqueue(code)` | code: mã đơn hàng (thường là str hoặc int, kiểu bất kỳ) | True (đơn được ghi vào cuối hàng chờ) | Bẫy 1 (Hàng đầy): Trả về False, giữ nguyên dữ liệu cũ. Bẫy 2 & 3: Ghi vòng ra đầu mảng _data và trả về True |
| `dequeue()` | Không có | Mã đơn (code) đứng đầu hàng và xóa đơn đó khỏi hàng | Bẫy 1 (Hàng rỗng): Trả về None. Bẫy 4: Gán ô vừa lấy thành None để không giữ tham chiếu thừa |
| `peek()`, `size()`, `is_full()`, `to_list()` | Không có | peek(): mã đơn đầu hàng (Any); size(): số đơn (int); is_full(): True/False (bool); to_list(): danh sách đơn từ đầu đến cuối (list) | Khi hàng rỗng: peek() trả None, size() trả 0, is_full() trả False, to_list() trả [] |

## 2. Thông tin cần lưu thêm; vùng lưu trữ qua từng bước của bẫy 2

Để biết đơn đầu hàng ở ô nào và đơn mới ghi vào đâu mà không phải dịch chuyển phần tử, lớp KitchenQueue lưu thêm 3 thuộc tính số nguyên:
- _capacity: lưu sức chứa tối đa của mảng cố định.
- _head: chỉ số (index) của phần tử đứng đầu hàng chờ trong _data (khởi tạo bằng 0).
- _size: số lượng đơn hiện đang nằm trong hàng chờ (khởi tạo bằng 0).

Mô phỏng vùng lưu trữ 3 ô (capacity = 3) qua từng bước của Bẫy 2:

| Bước | _data | Đầu hàng | Số đơn |
|---|---|---|---|
| Khởi tạo q = KitchenQueue(3) | [None, None, None] | 0 | 0 |
| Thêm 3 đơn "A", "B", "C" | ['A', 'B', 'C'] | 0 | 3 |
| Lấy 2 đơn (dequeue() 2 lần: ra 'A', 'B') | [None, None, 'C'] | 2 | 1 |
| Thêm đơn mới "D" (ghi vào (2 + 1) % 3 = 0) | ['D', None, 'C'] | 2 | 2 |
| Thêm đơn mới "E" (ghi vào (2 + 2) % 3 = 1) | ['D', 'E', 'C'] | 2 | 3 |

Lúc này to_list() duyệt từ _head = 2 lần lượt qua các chỉ số 2 -> 0 -> 1, cho ra đúng thứ tự ['C', 'D', 'E'].

## 3. Công thức ô ghi và ô đầu hàng

- Công thức tính ô ghi đơn mới (tail):
  tail = (_head + _size) % _capacity
- Công thức cập nhật ô đầu hàng (_head) sau khi lấy đơn (dequeue):
  _head = (_head + 1) % _capacity
- Cơ chế "quay về đầu vùng" khi chạm ô cuối:
  Phép chia lấy dư (% _capacity) ánh xạ mọi chỉ số vượt quá biên phải (_capacity - 1) quay vòng trở lại chỉ số 0. Ví dụ với _capacity = 3, khi _head = 2 và thực hiện dequeue(), ta có (2 + 1) % 3 = 0, con trỏ lập tức quay về đầu mảng. Tương tự khi tính tail = (2 + 1) % 3 = 0, đơn mới tận dụng ngay ô 0 đang trống ở đầu vùng lưu trữ.
- Mở rộng vùng nhớ khi đầy (như mảng động):
  Nếu sau này bếp được cấp thêm bộ nhớ (ví dụ nhân đôi sức chứa lên new_capacity = _capacity * 2), không thể sao chép nguyên xi mảng cũ sang mảng mới vì thứ tự logic đang bị ngắt quãng ở cuối mảng và vòng lên đầu mảng. Ta phải trải phẳng (linearize) dữ liệu sang mảng mới new_data bằng cách duyệt i từ 0 đến _size - 1:
  new_data[i] = _data[(_head + i) % _capacity]
  Sau khi chép xong, đặt lại _head = 0 và _capacity = new_capacity. Khi đó, đơn cũ nhất nằm đúng ở new_data[0] và các đơn sau nối tiếp liên tục.

## 4. So với list và pop(0)

- Với bản cũ (list và pop(0)): Khi hàng đang giữ đầy 50 đơn (hoặc 49 đơn sau khi lấy 1 đơn và thêm 1 đơn mới), mỗi lần gọi pop(0), Python phải dồn toàn bộ 49 phần tử phía sau dịch sang trái 1 vị trí. Với 200.000 lượt lấy đơn trong ngày, số lượt dịch chuyển tham chiếu lên tới khoảng:
  200.000 x 49 = 9.800.000 lượt dịch tham chiếu
  (Và nếu không giới hạn 50 chỗ mà dồn cả 200.000 đơn thì số lượt dịch lên tới (200.000 x 199.999) / 2 = 19.999.900.000 lượt).
- Với hàng đợi vòng (KitchenQueue): Số lượt dịch chuyển tham chiếu trong mảng là 0. Mỗi lần lấy hay thêm đơn chỉ cập nhật 1 ô duy nhất và cộng trừ số nguyên trên _head, _size.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| q = KitchenQueue(2); q.enqueue("A"); q.enqueue("B"); q.enqueue("C"); q.dequeue(); q.dequeue(); q.dequeue() (Bẫy 1: đầy & rỗng) | enqueue("C") trả False; 2 lần dequeue đầu trả "A", "B"; lần 3 trả None | enqueue("C") -> False, dequeue() -> "A", "B", None (Khớp) |
| q = KitchenQueue(3); [q.enqueue(x) for x in ("A","B","C")]; q.dequeue(); q.dequeue(); q.enqueue("D"); q.enqueue("E"); q.to_list() (Bẫy 2: vòng quanh đầu vùng) | ['C', 'D', 'E'], q.is_full() == True | ['C', 'D', 'E'], is_full() == True (Khớp) |
| q = KitchenQueue(1); [(q.enqueue(i), q.enqueue(99), q.dequeue()) for i in range(3)] (Bẫy 3: hàng 1 chỗ xen kẽ) | [(True, False, 0), (True, False, 1), (True, False, 2)] | [(True, False, 0), (True, False, 1), (True, False, 2)] (Khớp) |
| q = KitchenQueue(3); q.enqueue("GF1"); q.enqueue("GF2"); q.dequeue(); q.dequeue(); q._data (Bẫy 4: không giữ tham chiếu thừa) | [None, None, None] | [None, None, None] (Khớp) |
| Chạy 200.000 lượt enqueue & dequeue trên KitchenQueue(50) (Bẫy 5: hiệu năng < 1s, không dùng pop/append...) | Hoàn thành dưới 1 giây (~0.05s), to_list() còn 40 đơn cuối từ GF199960 đến GF199999 | Hoàn thành ~0.06s, size() == 40, peek() == 'GF199960' (Khớp) |
| KitchenQueue(0), KitchenQueue(-5), KitchenQueue(2.5), KitchenQueue("3") (Kiểm tra đầu vào sai) | Đều ném ngoại lệ ValueError("Sức chứa phải là số nguyên dương") | Đều ném đúng ValueError("Sức chứa phải là số nguyên dương") (Khớp) |

## 6. Độ phức tạp

| Thao tác | Thời gian | Bộ nhớ phụ |
|---|---|---|
| enqueue(code) | O(1) | O(1) |
| dequeue() | O(1) | O(1) |
| peek() | O(1) | O(1) |
| size() | O(1) | O(1) |
| is_full() | O(1) | O(1) |
| to_list() | O(n) với n = _size <= capacity (tối đa O(capacity)) | O(n) (tối đa O(capacity) để tạo list kết quả trả về) |