---
title: "Nhập kho, xuất kho và báo cáo"
description: "Ghi lại mỗi lần nhập hàng, xuất hàng cho mặt hàng trong kho, xem lịch sử từng món và tải báo cáo tồn kho dạng CSV."
roles: [Quản trị viên, Quản lý chi nhánh, Quản lý]
order: 20
---

# Nhập kho, xuất kho và báo cáo

Mỗi khi nhận hàng mới hoặc đưa đồ cho lớp, bạn ghi lại để số tồn luôn đúng và có lịch sử đối chiếu. Cách thêm mặt hàng nằm ở bài [Quản lý kho](quan-ly-kho.md).

## Nhập kho

::: steps
1. Vào **Cấu hình hệ thống → Quản lý Kho**, mở tab **Quản lý kho**.
2. Ở dòng của mặt hàng, bấm **Nhập**. Hộp **Nhập kho** hiện ra, ghi tên món và số đang tồn.
3. Nhập **Số lượng** (số nguyên lớn hơn 0). Dòng bên dưới cho biết số còn lại sau khi nhập.
4. Điền **Lý do** (ví dụ "Mua bổ sung") và **Ghi chú** nếu cần.
5. Bấm **Nhập kho**.
:::

## Xuất kho

::: steps
1. Ở dòng của mặt hàng, bấm **Xuất**. Nút này bị mờ khi tồn bằng 0.
2. Nhập **Số lượng** cần xuất.
3. Điền **Lý do** (ví dụ "Phát cho lớp 10A") và **Ghi chú** nếu cần.
4. Bấm **Xuất kho**.
:::

::: warning Lưu ý
Không xuất được nhiều hơn số đang có. Khi gõ quá số tồn, hộp báo "Chỉ còn ..., không đủ để xuất." và nút **Xuất kho** bị mờ. Nhập nhầm số thì nhập hoặc xuất bù một lần nữa, lịch sử vẫn giữ cả hai lần.
:::

## Xem lịch sử nhập xuất

- **Của một mặt hàng**: ở dòng của món đó, bấm nút ba chấm rồi chọn **Lịch sử nhập xuất**. Hộp liệt kê 50 lần gần nhất. Mỗi lần ghi loại (**Nhập ban đầu**, **Nhập kho**, **Xuất kho**, **Điều chỉnh**), số lượng, số còn lại sau lần đó, người làm, lý do và ghi chú.
- **Của cả kho**: mở tab **Tổng quan**, khung **Nhập xuất gần đây** liệt kê 10 lần mới nhất.
- **Đầy đủ**: tải tệp **Lịch sử xuất nhập kho** ở phần dưới.

## Xem biểu đồ và tải báo cáo

::: steps
1. Mở tab **Báo cáo**.
2. Xem ba khung: **Giá trị tồn 6 tháng** (giá trị kho cuối mỗi tháng, tính theo đơn giá hiện tại), **Nhập và xuất từng tháng** và **Nhóm theo giá trị**.
3. Ở khung **Tải tệp**, bấm **Tải CSV** cạnh tệp cần lấy. Tệp mở được bằng Excel hoặc Google Sheets.
:::

Khung **Nhóm theo giá trị** xếp mặt hàng từ giá trị cao xuống thấp rồi chia ba nhóm: nhóm A chiếm 80% giá trị kho đầu tiên, nhóm B chiếm 15% tiếp theo, nhóm C là 5% còn lại. Nhóm A là nơi tiền nằm nhiều nhất, nên kiểm kê nhóm này kỹ hơn.

Ba tệp có thể tải:

| Tệp | Nội dung |
|---|---|
| **Danh sách tồn kho** | Mọi mặt hàng kèm số tồn, đơn giá, thành tiền, tình trạng |
| **Xếp hạng theo giá trị** | Mặt hàng xếp theo thành tiền và tỷ trọng trên tổng kho |
| **Lịch sử xuất nhập kho** | Mọi lần nhập, xuất, điều chỉnh, tối đa 5.000 lần gần nhất |

Mặt hàng chưa nhập đơn giá thì chưa tính được giá trị. Nhập đơn giá ở tab **Quản lý kho**, mục **Sửa mặt hàng**.

## Câu hỏi thường gặp

::: details Muốn sửa số tồn trực tiếp thì làm sao?
Hộp sửa mặt hàng khoá ô **Đang tồn**. Hãy nhập hoặc xuất phần chênh lệch và ghi **Lý do** (ví dụ "Kiểm kê"), để lịch sử cho thấy vì sao số đổi.
:::

::: details Mặt hàng nào hiện trong khung Cần bổ sung?
Những món có số tồn nhỏ hơn hoặc bằng mức **Tối thiểu**. Nếu để **Tối thiểu** bằng 0, món chỉ báo khi hết sạch.
:::
