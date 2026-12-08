# Phân tích và thiết kế: quầy thu ngân Co.opmart

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem hai quầy | Không nhập | Chuỗi node Quầy 1 và Quầy 2 | Quầy rỗng in None |
| 2. Khách vào quầy | Số quầy 1 hoặc 2 (str) | Khách số <k> vào quầy <q>. | Quầy sai: Lỗi: Quầy phải là 1 hoặc 2 |
| 3. Đóng quầy 2 | Chọn giải pháp 1 hoặc 2 (str) | Đã chuyển <k> khách sang quầy 1. | Menu phụ sai: Lựa chọn không hợp lệ.; quầy rỗng vẫn đúng, giữ nguyên node |
| 4. Phục vụ khách | Số quầy 1 hoặc 2 (str) | Quầy <q> phục vụ khách số <k>. | Quầy sai: Lỗi: Quầy phải là 1 hoặc 2; quầy trống: Lỗi: Quầy <q> không có khách |
| 5. Đo so sánh | Không nhập | Bảng thời gian (ms) với n = 500, 1000, 2000 | Không có |
| 6. Thoát | Không nhập | Co.opmart cảm ơn quý khách! | Menu chính sai: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6. |

## 2. Luồng chương trình

1. Khởi tạo dữ liệu mẫu store = make_store().
2. Lặp vô hạn: in menu chính, đọc lựa chọn 1-6 bằng match case.
3. Gọi chức năng tương ứng: xem hai quầy, nhận khách, gộp quầy 2 sang quầy 1, phục vụ khách, đo hiệu năng hoặc thoát.
4. Nếu nhập sai quầy, quầy trống hay sai menu thì báo lỗi và quay lại hỏi tiếp.

## 3. Hai giải pháp

### Giải pháp 1

Ý tưởng: Tách từng node ở đầu quầy 2 (b) rồi duyệt từ đầu quầy 1 (a) để chèn đúng vị trí tăng dần. Số node đi qua trong trường hợp xấu nhất (mọi khách quầy 2 lớn hơn quầy 1) là m * (n + (m - 1) / 2), tức O(m * (n + m)).

Sơ đồ con trỏ trên dữ liệu mẫu (Quầy 1: 101 -> 104 -> 105 -> 109, Quầy 2: 103 -> 106 -> 107 -> 108 -> 110):
- Tách 103, duyệt từ 101 -> chèn sau 101: 101 -> 103 -> 104 -> 105 -> 109.
- Lần lượt tách 106, 107, 108, 110 và chèn sau 105, rồi nối 110 vào cuối (cập nhật tail).

Mã giả:

    HÀM merge_v1(a, b):
        TRONG KHI b.head khác None:
            tách node đầu b.head ra khỏi b
            tìm vị trí tăng dần trong a (ở đầu, giữa hoặc cuối) rồi nối node vào
            cập nhật a.head, a.tail nếu cần
        b.tail = None
        TRẢ VỀ số node đã chuyển

### Giải pháp 2

Ý tưởng: Dùng hai con trỏ pa (trên quầy 1) và pb (trên quầy 2) duyệt song song một lượt. Ở mỗi bước chọn node có số nhỏ hơn để nối vào danh sách kết quả mới (không tạo node mới), rồi nối phần còn dư; số node đi qua là đúng n + m.

Sơ đồ con trỏ trên dữ liệu mẫu:
- pa=101, pb=103: chọn 101; pa=104, pb=103: chọn 103 -> 101 -> 103.
- pa=104, pb=106: chọn 104, rồi 105; pa=109, pb=106: chọn 106, 107, 108; tiếp tục chọn 109, cuối cùng 110 làm tail.

Mã giả:

    HÀM merge_v2(a, b):
        pa = a.head, pb = b.head
        TRONG KHI pa khác None VÀ pb khác None:
            chọn node nhỏ hơn giữa pa và pb, nối vào đuôi kết quả
        nối phần còn dư của pa hoặc pb vào đuôi kết quả
        gán lại a.head, a.tail; đặt b.head = None, b.tail = None
        TRẢ VỀ số node đã chuyển từ b

## 4. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Tốc độ (Big-O, số đo) | O(m * (n + m)), 214.62 ms ở n = 2.000 | O(n + m), 0.36 ms ở n = 2.000 |
| Bộ nhớ phụ | O(1) | O(1) |
| Độ dễ đọc | Dễ hiểu, giống chèn vào danh sách | Rõ ràng theo kiểu trộn 2 danh sách |
| Dễ bảo trì | Dễ sửa | Cần chú ý cập nhật head và tail ở biên |
| Phù hợp ngày đông khách | Quá chậm với 100.000 khách mỗi quầy | Gộp 200.000 khách dưới 1 giây |

Phiên bản Python, máy đo: Python 3.15.2, MSI GF65

| n | Giải pháp 1 (ms) | Giải pháp 2 (ms) |
|---|---|---|
| 500 | 11.35 | 0.08 |
| 1.000 | 48.66 | 0.27 |
| 2.000 | 214.62 | 0.36 |

Lựa chọn và lý do: Chọn giải pháp 2 vì có tốc độ O(n + m) chỉ mất 0.36 ms ở n = 2.000 và đáp ứng tốt mức 100.000 khách mỗi quầy dưới 1 giây, trong khi vẫn dùng O(1) bộ nhớ và giữ nguyên node cũ.
