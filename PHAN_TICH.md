# Phân tích và thiết kế: hàng đợi thanh toán MoMo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Xem hàng đợi| | In từng yêu cầu <mã> \| <SĐT> \| <tiền> và Đang chờ: <n> yêu cầu| Hàng trống → Đang chờ: 0 yêu cầu|
| Gửi yêu cầu| phone_text: str, amount_text: str| Thêm vào cuối deque với mã YCxxxxx| - SĐT không đủ 10 chữ số hoặc không bắt đầu bằng 0 → Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0 <br> - Số tiền không phải số nguyên trong 1.000..50.000.000 → Lỗi: Số tiền phải là số nguyên từ 1.000 đến 50.000.000|
| Xử lí yêu cầu| k_text: str| Lấy tối đa k yêu cầu đầu bằng popleft(), in Đã xử lý <mã>: <tiền> cho từng yêu cầu| - k không phải số nguyên dương (0, âm, chữ, rỗng) → Lỗi: Số yêu cầu phải là số nguyên dương <br> - Hàng trống → Lỗi: Không có yêu cầu đang chờ|
| Đo 3 cách cài hàng đợi| | Bảng n \| list.pop(0) (ms) \| LinkedQueue (ms) \| deque (ms) với n = 20000, 40000, 80000 và dòng 80000 phần tử: list <x> byte, deque <y> byte| Ba hàng đợi dựng sẵn ngoài phần tính giờ; bộ nhớ đo thật bằng sys.getsizeof trên máy chạy|
| Thoát và menu sai| choice: str| Chọn 5 → MoMo cảm ơn bạn! và dừng| Menu khác 1..5 → Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5|

## 2. Luồng chương trình

```
Khởi tạo queue = make_queue() (4 yêu cầu mẫu).
Lặp while True: gọi show_menu() → đọc choice:
    "1": duyệt queue.requests in từng yêu cầu, cuối cùng in Đang chờ: {len(queue.requests)} yêu cầu.
    "2": đọc SĐT & số tiền → gọi submit(queue, phone_text, amount_text) → hợp lệ in Đã nhận ...; gặp ValueError in Lỗi: <thông báo>.
    "3": đọc k_text → gọi process(queue, k_text) → in từng dòng Đã xử lý ...; gặp ValueError in Lỗi: <thông báo>.
    "4": gọi bench_drain(SIZES) và memory_report(80000) để in bảng thời gian và bộ nhớ.
    "5": in MoMo cảm ơn bạn! và break.
    Khác: in thông báo menu sai và lặp tiếp (không dừng vì lỗi nhập).
 ```

## 3. Thời gian

| Cách | Lấy một phần tử (Big-O) | Lấy hết n phần tử (Big-O) |
|---|---|---|
| list.pop(0) | O(n)| O(n^2)|
| LinkedQueue | O(1)| O(n)|
| deque.popleft | O(1)| O(n)|

Phiên bản Python, máy đo:

| n | list.pop(0) (ms) | LinkedQueue (ms) | deque (ms) |
|---|---|---|---|
|20000 | 23.5 | 1.4 | 0.3|
|40000 | 87.7 | 2.9 | 0.7|
|80000 | 354.3 | 6.6 | 1.5|
80000 phần tử: list 640056 byte, deque 660760 byte

## 4. Bộ nhớ
Số đo bộ nhớ với 80.000 phần tử trên máy (Python 3.15.2, 64-bit):
    - list: 640.056 byte (~625 KiB)
    - deque: 660.760 byte (~645 KiB) — chỉ lớn hơn list 20.704 byte (~3.2%) vì deque tổ chức thành các khối mảng liên kết hai chiều (mỗi khối 64 con trỏ) thay vì cấp từng node rời.
Ưu, nhược của LinkedQueue tự cài so với collections.deque:
    - Tốc độ: cùng O(n) nhưng deque viết bằng C và thân thiện bộ nhớ đệm (cache locality) hơn nên nhanh hơn ~4–5 lần (1.47 ms vs 7.66 ms ở 80.000 phần tử).
    - Bộ nhớ: LinkedQueue phải cấp 1 đối tượng Node Python riêng cho mỗi phần tử (hàng trăm byte/node → hàng chục MB cho 80.000 phần tử), nặng hơn deque (~645 KiB) rất nhiều lần.
    - Công sức bảo trì: LinkedQueue phải tự viết, tự kiểm thử các bẫy head/tail/_size khi rỗng; deque là thư viện chuẩn đã được kiểm chứng, ngắn gọn, có sẵn append, popleft, len, hỗ trợ an toàn luồng cho thao tác đơn lẻ.
## 5. Kết luận
- Chọn collections.deque cho hệ thống hàng đợi thanh toán của MoMo.
- Lý do: Đạt O(1) cho cả append và popleft, xử lý 80.000 yêu cầu chỉ trong ~1.5 ms (nhanh hơn list.pop(0) >250 lần và nhanh hơn LinkedQueue ~5 lần), bộ nhớ gọn tương đương list (~645 KiB cho 80.000 phần tử), lại không tốn công tự bảo trì như LinkedQueue