Phân tích và thiết kế: bảng doanh số TGDĐ

1. Input và Output của từng chức năng
Chức năng 1: Xem bảng doanh số
Đầu vào là lựa chọn cách xem: 1 theo thứ tự bảng, 2 xếp hạng giảm dần.
Hợp lệ: in từng nhân viên theo số thứ tự; khi xếp hạng doanh số bằng nhau thì giữ thứ tự bảng gốc và bảng gốc không đổi.
Bẫy khi bảng rỗng: in "Chưa có nhân viên nào.". Menu phụ sai in "Lựa chọn không hợp lệ.".

Chức năng 2: Cập nhật nhân viên
Đầu vào là lựa chọn thao tác: 1 cộng doanh số, 2 xóa nhân viên; mã nhân viên và doanh số cộng thêm nếu chọn 1.
Hợp lệ: chọn 1 cộng doanh số và in thông tin nhân viên sau cập nhật; chọn 2 xóa nhân viên và in số nhân viên còn lại.
Bẫy khi mã không tồn tại hoặc doanh số không phải số nguyên dương như 0, số âm, số thực, chữ: hàm báo ValueError, chương trình in "Lỗi: ..." và bảng giữ nguyên. Menu phụ sai in "Lựa chọn không hợp lệ.".

Chức năng 3: Cao nhất và thấp nhất
Đầu vào là danh sách nhân viên.
Hợp lệ: in hai dòng "Cao nhất: ..." và "Thấp nhất: ..."; bằng nhau lấy người đứng trước.
Bẫy khi bảng rỗng: in "Chưa có nhân viên nào.".

Chức năng 4: Thống kê
Đầu vào là lựa chọn thống kê: 1 đếm đạt KPI, 2 doanh số trung bình; ngưỡng KPI nếu chọn 1.
Hợp lệ: chọn 1 in "Đạt KPI ... triệu: k/n nhân viên."; chọn 2 in trung bình một chữ số thập phân dùng dấu phẩy, ví dụ 104,0 triệu.
Bẫy khi bảng rỗng: in "Chưa có nhân viên nào." và không chia cho 0; ngưỡng KPI sai báo ValueError và in "Lỗi: Ngưỡng KPI phải là số nguyên dương". Menu phụ sai in "Lựa chọn không hợp lệ.".

Menu chính: Chọn chức năng từ 1 đến 5
Hợp lệ: từ 1 đến 4 chạy chức năng tương ứng, 5 in "Đã chốt bảng doanh số. Tạm biệt!" rồi thoát.
Bẫy khi chọn ngoài 1 đến 5 hoặc chữ: in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5." và hỏi lại.

2. Luồng chương trình
Bước 1: Khởi tạo bảng mẫu bằng make_staff.
Bước 2: Lặp vô hạn, gọi show_menu và đọc lựa chọn của người dùng.
Bước 3: Rẽ nhánh theo lựa chọn 1, 2, 3, 4 hoặc thoát ở 5; lựa chọn sai thì báo lỗi và lặp lại.

3. Xếp hạng: dùng sort hay sorted
Phương thức sort sắp xếp trực tiếp trên bảng staff nên làm hỏng thứ tự chấm công ban đầu; hàm sorted tạo ra một list mới và giữ nguyên bảng gốc, tốn O n bộ nhớ phụ.
Ta chọn sorted vì đề yêu cầu giữ nguyên thứ tự gốc dùng để chấm công và sorted vẫn giữ thứ tự ban đầu khi doanh số bằng nhau.

4. Cao nhất và thấp nhất trong một lượt
Cách một lượt duyệt: Big-O thời gian là O n, bộ nhớ phụ là O 1 vì chỉ dùng 2 biến best và worst.
So với cách sắp xếp rồi lấy đầu, cuối: cách sắp xếp tốn O n log n thời gian và O n bộ nhớ phụ nếu tạo bản sao để không đổi bảng gốc, chậm hơn nhiều khi dữ liệu lên hàng trăm nghìn nhân viên.
