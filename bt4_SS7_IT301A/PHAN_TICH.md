# Phân tích và thiết kế: lộ trình Ahamove

## 1. Input / Output
| Chức năng | Input                                 | Kết quả khi hợp lệ                        | Trường hợp lỗi |
|---        |---                                    |---                                        |---|
| 1         | Không cần nhập                        | Hiển thị danh sách điểm dừng theo thứ tự  | Lộ trình trống |
| 2         | Vị trí, tên điểm dừng                 | Chèn điểm mới và thông báo số điểm đã dịch| Vị trí sai: Vị trí phải từ 1 đến n. Tên sai: Tên điểm dừng phải có từ 1 đến 40 ký tự |
| 3         | Vị trí cần xóa                        | Xóa điểm và thông báo số điểm đã dịch     | Vị trí sai: Vị trí phải từ 1 đến n |
| 4         | Chọn đảo ngược hoặc xoay tại vị trí k | Hiển thị lộ trình mới và số lần đổi chỗ   | Vị trí sai hoặc không phải số nguyên |
| 5         | Chọn 5                                | Chúc tài xế giao hàng thuận lợi!          | Lựa chọn không hợp lệ |

## 2. Luồng chương trình
Hiển thị menu và nhận lựa chọn
    Chọn 1:
        Hiển thị các điểm dừng
    Chọn 2:
        Nhập vị trí và tên, kiểm tra rồi chèn điểm dừng
    Chọn 3:
        Nhập vị trí và xóa điểm dừng
    Chọn 4:
        Hiển thị menu phụ để đảo ngược hoặc xoay lộ trình
    Chọn 5:
        Thông báo và kết thúc chương trình
Nếu dữ liệu sai thì thông báo lỗi và quay lại menu

## 3. Số điểm phải dịch
Với lộ trình có n điểm:
| Thao tác  | Vị trí 1  | Giữa          | Cuối   | Big-O|
|---        |---:       |---:           |---:    |---   |
| Chèn      | n điểm    | n - i + 1 điểm| 0 điểm | O(n) |
| Xóa       | n - 1 điểm| n - i điểm    | 0 điểm | O(n) |

Trong đó i là vị trí cần chèn hoặc xóa

Chèn phải dịch các điểm từ cuối về vị trí cần chèn để tránh ghi đè dữ liệu. Xóa phải dịch các điểm phía sau sang trái để lấp chỗ trống

## 4. Xoay bằng ba lần đảo
Lộ trình ban đầu:
[Kho Quận 1, Chợ Bến Thành, Nhà thờ Đức Bà, Landmark 81, Thảo Điền]

Với k = 3:

| Bước                      | Lộ trình sau bước |
|---                        |---|
| Đảo đoạn đầu (2 điểm đầu) | [Chợ Bến Thành, Kho Quận 1, Nhà thờ Đức Bà, Landmark 81, Thảo Điền] |
| Đảo đoạn sau (3 điểm cuối)| [Chợ Bến Thành, Kho Quận 1, Thảo Điền, Landmark 81, Nhà thờ Đức Bà] |
| Đảo cả list               | [Nhà thờ Đức Bà, Landmark 81, Thảo Điền, Kho Quận 1, Chợ Bến Thành] |

Giải thích:
Ba lần đảo giúp đưa điểm thứ k lên đầu, đồng thời giữ nguyên thứ tự các điểm còn lại

Số lần đổi chỗ:
- Đảo đoạn đầu: floor(k/2) lần
- Đảo đoạn sau: floor((n-k+1)/2) lần
- Đảo toàn bộ: floor(n/2) lần

Tổng số lần đổi chỗ có độ phức tạp O(n)

Bộ nhớ phụ là O(1) vì chương trình đổi chỗ trực tiếp trên list, không tạo list mới. Cách cắt lát sẽ cần thêm O(n) bộ nhớ