---
title: "Danh sách giáo viên"
description: "Xem ai đang dạy lớp nào, tìm giáo viên và trợ giảng, đi nhanh tới lịch dạy."
roles: [Quản trị viên, Quản lý chi nhánh, Quản lý]
order: 80
---

# Danh sách giáo viên

Trang này trả lời một câu hỏi: ai đang dạy lớp nào. Ở đây bạn chỉ xem. Thêm người mới, sửa hồ sơ, lương, hợp đồng đều làm ở [Danh sách nhân viên](../nhan-su/danh-sach-nhan-vien.md), để mỗi người chỉ có một bộ hồ sơ.

## Xem và tìm giáo viên

::: steps
1. Vào **Giáo viên** ở menu bên trái.
2. Hai số ở đầu trang: **Đang làm** (số người còn làm việc) và **Lớp đang chạy** (số lớp đang hoạt động mà những người này đang dạy).
3. Chọn vai muốn xem: **Giáo viên** (mặc định), **Trợ giảng** hoặc **Tất cả**.
4. Ở ô **Trạng thái** chọn **Đang làm** (mặc định), **Đã nghỉ** hoặc **Tất cả**.
5. Trung tâm có nhiều cơ sở thì có thêm ô **Cơ sở**.
6. Gõ vào ô tìm để tìm theo tên, email, số điện thoại, mã nhân viên hoặc tên lớp.
:::

![Trang Giáo viên với bảng người dạy và các lớp đang dạy](../assets/screenshots/giao-vien-danh-sach.webp)

Bảng có các cột:

- **Họ tên**, kèm số điện thoại và email.
- **Vai · mã NV**: vai (**Giáo viên** hoặc **Trợ giảng**), mã nhân viên và chức vụ lấy từ hồ sơ nhân sự.
- **Cơ sở**: chỉ hiện khi trung tâm có nhiều cơ sở.
- **Lớp đang dạy**: số lớp và tên từng lớp.
- **Trạng thái**: **Đang làm** hoặc **Đã nghỉ**.

Cột **Lớp đang dạy** chỉ đếm lớp đang hoạt động (kể cả lớp đã đầy) mà người đó còn được phân công. Lớp đã kết thúc và lớp người đó đã thôi dạy không tính.

Hai nút ở cuối mỗi dòng:

- **Lịch dạy**: mở [thời khóa biểu](../lop-hoc/lich-day.md) đã lọc sẵn theo người đó.
- **Chi tiết**: mở [trang chi tiết](chi-tiet.md) với các lớp và lịch tuần.

Nút **Quản lý ở Nhân sự** ở đầu trang mở thẳng [Danh sách nhân viên](../nhan-su/danh-sach-nhan-vien.md). Nút này chỉ hiện với Quản trị viên và Quản lý chi nhánh.

## Ai xem được gì

Quản trị viên, Quản lý chi nhánh và Quản lý mở được trang này (mục **Giáo viên** trong menu). Lễ tân, Kế toán, Giáo viên và Trợ giảng không mở được. Trang không hiện lương, số tài khoản, mã số thuế hay giấy tờ cá nhân. Các mục đó nằm ở hồ sơ nhân sự, chỉ Quản trị viên và Quản lý chi nhánh xem được.

Nếu cột **Vai · mã NV** ghi "Chưa có hồ sơ nhân viên", tài khoản đó chưa có hồ sơ ở khu Nhân sự nên chưa được tính lương. Hãy tạo hồ sơ cho người đó ở [Danh sách nhân viên](../nhan-su/danh-sach-nhan-vien.md) bằng đúng email của tài khoản.

## Câu hỏi thường gặp

::: details Nút Thêm giáo viên mới đâu rồi?
Trang này không còn nút thêm và sửa. Bạn thêm giáo viên ở khu Nhân sự, xem [Thêm giáo viên mới](them-moi.md). Người vừa thêm sẽ tự hiện ở đây.
:::

::: details Sao tôi không thấy trợ giảng?
Trang mặc định chỉ hiện vai **Giáo viên**. Chọn **Trợ giảng** hoặc **Tất cả** ở ô chọn vai.
:::

::: details Giáo viên đã nghỉ có còn hiện không?
Trang mặc định chỉ hiện người **Đang làm**. Chọn **Đã nghỉ** hoặc **Tất cả** ở ô **Trạng thái** để xem cả người đã nghỉ. Các ô chọn giáo viên ở những trang khác chỉ liệt kê người còn làm việc.
:::

::: details Giáo viên nghỉ việc rồi, lớp của họ có tự chuyển người khác không?
Không tự chuyển người khác. Khi hồ sơ chuyển sang **Đã nghỉ việc**, hệ thống chỉ gỡ giáo viên khỏi các lớp đang dạy, lớp sẽ chưa có giáo viên chính cho đến khi bạn chọn người mới. Hãy vào [chi tiết giáo viên](chi-tiet.md), mở từng lớp và chọn giáo viên mới, để phụ huynh thấy đúng người dạy.
:::
