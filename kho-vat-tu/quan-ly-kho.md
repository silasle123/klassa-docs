---
title: "Quản lý kho: thêm, sửa, xoá mặt hàng"
description: "Theo dõi sách, thiết bị, vật tư của trung tâm: thêm mặt hàng, sửa thông tin, xem món nào sắp hết và xoá mặt hàng."
roles: [Quản trị viên, Quản lý chi nhánh, Quản lý]
order: 10
---

# Quản lý kho: thêm, sửa, xoá mặt hàng

Trang **Quản lý kho** cho bạn biết trung tâm đang có bao nhiêu sách, thiết bị, vật tư, để ở đâu và món nào sắp hết. Việc nhập hàng, xuất hàng nằm ở bài [Nhập kho, xuất kho và báo cáo](nhap-xuat.md).

Ai làm được gì:

- **Quản trị viên** và **Quản lý chi nhánh**: xem, thêm, sửa, nhập xuất và xoá.
- **Quản lý**: xem, thêm, sửa, nhập xuất, nhưng không xoá được.
- Các vai khác không thấy mục này trong menu.

## Đọc nhanh tình hình kho

::: steps
1. Vào **Cấu hình hệ thống → Quản lý Kho**. Trang **Quản lý kho** mở ra, có ba tab **Tổng quan**, **Quản lý kho** và **Báo cáo**.
2. Xem bốn ô số ở đầu trang: **Mặt hàng** (số mặt hàng và số danh mục), **Cần bổ sung** (số món sắp hết, kèm số món đã hết hẳn), **Giá trị kho** (ghi đủ tới từng đồng), **Vị trí lưu trữ** (số nơi để hàng bạn đã ghi).
3. Ở tab **Tổng quan**, xem bốn khung: **Cần bổ sung** (món còn ít nhất xếp trước), **Nhập xuất gần đây** (10 lần mới nhất của cả kho, ghi rõ ai làm và lý do), **Tồn theo danh mục** và **Tổng tồn 6 tháng**.
:::

![Trang Quản lý kho với bốn ô số và ba tab](../assets/screenshots/quan-ly-kho-tong-quan.webp)

Một món được tính là cần bổ sung khi số tồn nhỏ hơn hoặc bằng mức **Tối thiểu** bạn đặt cho món đó. Con số cạnh tên tab **Quản lý kho** cũng là số món cần bổ sung.

## Thêm một mặt hàng mới

::: steps
1. Bấm **Thêm mặt hàng** ở đầu trang. Hộp **Thêm mặt hàng** hiện ra.
2. Điền thông tin:
   - **Tên mặt hàng** (bắt buộc).
   - **Mã (SKU)**: để trống thì hệ thống tự đặt mã.
   - **Đơn giá (đồng)**: giá một đơn vị. Để 0 thì bảng ghi "Chưa nhập giá" và món này không cộng vào giá trị kho.
   - **Danh mục**: chọn một danh mục đã có trong danh sách gợi ý hoặc gõ tên mới, ví dụ "Sách giáo khoa".
   - **Vị trí**: nơi để hàng, ví dụ "Tủ G1". Ô này cũng gợi ý các vị trí đã ghi.
   - **Số lượng đang có**: số tồn lúc tạo.
   - **Tối thiểu** và **Tối đa**: mức báo cần bổ sung và mức coi là thừa.
3. Bấm **Thêm mặt hàng**. Thông báo "Đã thêm mặt hàng" hiện ra.
:::

![Hộp Thêm mặt hàng](../assets/screenshots/kho-them-vat-pham.webp)

::: warning Lưu ý
Số lượng và đơn giá không được âm, và **Tối thiểu** không được lớn hơn **Tối đa**. Mã đã dùng cho món khác sẽ bị từ chối với thông báo "SKU đã tồn tại".
:::

## Tìm và lọc mặt hàng

Vào tab **Quản lý kho**. Bảng liệt kê từng món với cột **Mặt hàng**, **Danh mục · vị trí**, **Tồn**, **Đơn giá · thành tiền**, **Tình trạng** và **Thao tác**.

- Gõ tên hoặc mã vào ô **Tên hoặc mã mặt hàng**.
- Chọn ở hai ô lọc **Danh mục** và **Vị trí**. Hai ô này hiện khi kho đã có danh mục, vị trí.
- Bấm **Cần bổ sung** để chỉ xem các món sắp hết.
- Cột **Tình trạng** ghi **Hết hàng** (tồn bằng 0), **Cần bổ sung** (bằng hoặc dưới mức tối thiểu), **Thừa kho** (vượt mức tối đa) hoặc **Ổn định**.

Bảng hiện tối đa 200 mặt hàng. Kho nhiều hơn thì dùng ô tìm hoặc ô lọc để thu hẹp.

## Sửa thông tin mặt hàng

::: steps
1. Ở dòng của món cần sửa, bấm nút ba chấm ở cuối dòng rồi chọn **Sửa mặt hàng**. Hộp **Sửa mặt hàng** hiện ra.
2. Đổi tên, mã, đơn giá, danh mục, vị trí, mức tối thiểu hoặc tối đa.
3. Bấm **Lưu**.
:::

Ô **Đang tồn** bị khoá khi sửa. Muốn đổi số lượng, dùng nút **Nhập** hoặc **Xuất** ở danh sách để hệ thống ghi lại lịch sử, xem [Nhập kho, xuất kho và báo cáo](nhap-xuat.md).

## Xoá mặt hàng

::: steps
1. Ở dòng của món cần xoá, bấm nút ba chấm rồi chọn **Xoá mặt hàng**.
2. Hộp **Xoá mặt hàng?** hỏi lại. Bấm **Xoá mặt hàng** để xác nhận.
:::

::: danger Không thể hoàn tác
Xoá mặt hàng cũng xoá toàn bộ lịch sử nhập, xuất của món đó. Món nhập nhầm tên thì nên sửa thay vì xoá. Chỉ Quản trị viên và Quản lý chi nhánh có mục xoá.
:::

## Câu hỏi thường gặp

::: details Tôi không thấy mục Quản lý Kho trong menu?
Mục này chỉ hiện cho Quản trị viên, Quản lý chi nhánh và Quản lý. Xem [Vai trò người dùng](../tai-khoan/vai-tro-nguoi-dung.md).
:::

::: details Giá trị kho được tính thế nào?
Mỗi món lấy số tồn nhân với đơn giá, rồi cộng tất cả lại. Món chưa nhập đơn giá không được tính.
:::

::: details Kho có tách theo từng cơ sở không?
Không. Mặt hàng chỉ có thêm ô **Vị trí** do bạn tự gõ, ví dụ "Tủ G1". Bạn có thể dùng tên cơ sở làm vị trí nếu muốn phân biệt.
:::

::: details Trước đây có tab Phân bổ TN và Chuỗi cung ứng, giờ đâu rồi?
Hai tab đó chỉ hiện số liệu minh hoạ, không lấy từ kho của bạn, nên đã được bỏ. Số liệu thật nằm ở ba tab còn lại.
:::
