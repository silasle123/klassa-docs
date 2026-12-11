---
title: "Chi tiết giáo viên"
description: "Xem một giáo viên hay trợ giảng đang dạy lớp nào, lịch dạy trong tuần và các lớp đã qua."
roles: [Quản trị viên, Quản lý chi nhánh, Quản lý]
order: 90
---

# Chi tiết giáo viên

Trang này tóm tắt một giáo viên hoặc trợ giảng: đang dạy lớp nào, mỗi tuần dạy vào lúc nào, trước đây đã dạy lớp nào. Trang chỉ để xem. Hồ sơ, lương và hợp đồng sửa ở [Danh sách nhân viên](../nhan-su/danh-sach-nhan-vien.md).

## Mở trang chi tiết

::: steps
1. Vào **Giáo viên**.
2. Bấm **Chi tiết** ở dòng của người cần xem.
:::

Đầu trang ghi họ tên, vai, cơ sở, mã nhân viên, nhãn **Đang làm** hoặc **Đã nghỉ**, và ba số: **Lớp đang dạy**, **Học sinh** (tổng học sinh của các lớp đang dạy) và **Buổi mỗi tuần**.

Khung thông tin bên dưới có **Số điện thoại**, **Email**, **Cơ sở**, **Mã nhân viên**, **Chức vụ**, **Loại hình** (Toàn thời gian, Bán thời gian hoặc Hợp đồng) và **Có tài khoản từ**. Hai dòng **Chuyên môn**, **Kinh nghiệm** chỉ hiện khi hồ sơ đã có sẵn thông tin này.

![Trang chi tiết giáo viên với ba số và các tab Lớp đang dạy, Lịch tuần](../assets/screenshots/giao-vien-chi-tiet.webp)

Hai nút ở đầu trang:

- **Lịch dạy**: mở [thời khóa biểu](../lop-hoc/lich-day.md) thật của tuần, đã lọc theo người này.
- **Hồ sơ nhân viên**: mở hồ sơ của người này ở khu Nhân sự để sửa thông tin, lương, hợp đồng. Nút chỉ hiện với Quản trị viên và Quản lý chi nhánh, và khi người này đã có hồ sơ nhân viên.

## Ba tab bên dưới

- **Lớp đang dạy**: mỗi lớp một thẻ, ghi tên lớp, môn, mã lớp, vai của người này trong lớp (**Giáo viên chính**, **Trợ giảng** hoặc **Dạy thay**), lịch từng buổi, số học sinh và ngày bắt đầu dạy. Bấm tên lớp để mở lớp đó.
- **Lịch tuần**: gom các buổi của mọi lớp đang dạy theo từng thứ, từ Thứ 2 đến Chủ nhật. Lịch lấy từ thời khoá biểu cố định của các lớp đang dạy.
- **Lớp đã qua**: các lớp đã kết thúc và các lớp người này đã thôi dạy, kèm ngày bắt đầu và ngày thôi. Tab này chỉ hiện khi có ít nhất một lớp như vậy.

Người chưa được phân lớp nào thì tab **Lớp đang dạy** ghi "Chưa có lớp đang dạy". Phân công lớp làm ở trang [Chỉnh sửa lớp học](../lop-hoc/chinh-sua.md).

## Sửa hồ sơ giáo viên

Trang này không còn nút **Chỉnh sửa**. Muốn đổi họ tên, số điện thoại, cơ sở, chức vụ, loại hình làm việc, lương hay hợp đồng, bấm **Hồ sơ nhân viên** ở đầu trang, hoặc vào **Quản lý HR → Nhân viên** và mở hồ sơ người đó. Xem [Danh sách nhân viên](../nhan-su/danh-sach-nhan-vien.md).

Chứng chỉ của giáo viên cũng ghi ở hồ sơ nhân sự: thẻ **Thưởng/CC**, mục **Chứng chỉ & Đào tạo**.

Vai **Quản lý** xem được trang này nhưng không vào được khu Nhân sự. Cần sửa hồ sơ thì nhờ Quản trị viên hoặc Quản lý chi nhánh.

## Khi giáo viên nghỉ việc

Việc cho nghỉ việc làm ở hồ sơ nhân sự, xem [Danh sách nhân viên](../nhan-su/danh-sach-nhan-vien.md). Khi chuyển hồ sơ sang **Đã nghỉ việc**, tài khoản bị khoá đăng nhập và hệ thống tự gỡ giáo viên khỏi các lớp đang dạy. Phân công được đóng lại chứ không xoá, nên các buổi đã dạy trước ngày nghỉ vẫn được tính lương như cũ, và các lớp đó chuyển sang tab **Lớp đã qua**. Giáo viên quay lại làm thì lớp cũ không tự gắn lại, bạn xếp lớp bằng tay.

::: tip Mẹo
Trước khi cho nghỉ việc, mở tab **Lớp đang dạy** và ghi lại các lớp của người đó. Sau đó mở từng lớp, chọn giáo viên mới ở trang [Chỉnh sửa lớp học](../lop-hoc/chinh-sua.md) để phụ huynh thấy đúng người dạy. Nhớ điền **Ngày nhận lớp** để lương hai giáo viên chia đúng ngày. Khi cho nghỉ việc, điền ngày làm việc cuối cùng thật vào ô **Ngày kết thúc** của hồ sơ nhân sự, trong cùng lần lưu với việc đổi trạng thái.
:::

## Câu hỏi thường gặp

::: details Lịch tuần ở đây khác gì nút Lịch dạy?
Tab **Lịch tuần** là lịch cố định theo thời khoá biểu của các lớp. Nút **Lịch dạy** mở [thời khóa biểu](../lop-hoc/lich-day.md) thật của tuần, gồm cả buổi dạy thay và buổi bù.
:::

::: details Sao tôi không thấy lương giáo viên?
Trang này không hiện lương. Lương và giấy tờ cá nhân nằm ở hồ sơ nhân sự, chỉ Quản trị viên và Quản lý chi nhánh xem được.
:::

::: details Mở chi tiết báo không tìm thấy giáo viên?
Người đó thuộc cơ sở khác với cơ sở bạn quản lý, hoặc tài khoản không mang vai Giáo viên hay Trợ giảng.
:::
