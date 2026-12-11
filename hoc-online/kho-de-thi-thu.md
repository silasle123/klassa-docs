---
title: "Kho đề thi thử"
description: "Tạo nhóm đề, soạn đề thi thử công khai không cần mua khoá, gồm cả đề chuẩn HSA và TSA, video chữa, văn bản đọc hiểu và xem thử phòng thi."
roles: [Quản trị viên, Quản lý chi nhánh, Giáo viên, Trợ giảng]
plugin: "Học online"
order: 40
---

# Kho đề thi thử

Kho đề là nơi để mọi người thi thử mà không cần mua khoá. Đề nào đang công khai thì hiện ở phòng thi thử và khối Thi thử ngoài trang chủ. Đề nằm trong một khoá học là bài kiểm tra của khoá đó, không hiện ở kho này.

Kho đề là của chung: giáo viên nào cũng soạn được, không cần được gán khoá. Muốn một nhóm đề chỉ dành cho vài lớp, vài học sinh hay vài giáo viên thì dùng mục **Ai được vào**, xem [bên dưới](#ai-duoc-vao-nhom-de).

![Trang Thi thử với nút Thêm nhóm đề và Phòng thi thử](../assets/screenshots/hoc-online-kho-de-thi-thu.webp)

## Tạo nhóm đề

Đề được xếp trong nhóm, ví dụ theo khối lớp hoặc theo kỳ thi.

::: steps
1. Vào **Học online → Thi thử**.
2. Bấm **Thêm nhóm đề** (hoặc **Thêm nhóm đề đầu tiên** nếu kho còn trống).
3. Nhập **Tên nhóm**, bấm **Thêm nhóm**.
:::

Bấm biểu tượng bút cạnh tên nhóm để đổi tên, biểu tượng thùng rác để xoá. Nhóm còn đề bên trong thì chưa xoá được: xoá hết đề hoặc chuyển đề sang nhóm khác trước.

## Ai được vào nhóm đề {#ai-duoc-vao-nhom-de}

Mặc định mọi học viên và mọi giáo viên, trợ giảng đều vào được mọi nhóm đề. Ví dụ đề HSA, TSA chủ yếu dành cho lớp 12: bạn giới hạn nhóm đề đó để các khối khác không thấy.

Mỗi nhóm có hai nhãn tóm tắt ngay dưới tên nhóm, ví dụ "Tất cả học viên" và "GV/TG: tất cả". Nhóm đã giới hạn có nhãn nền cam, ví dụ "Khối 12 · 3 lớp · 5 học sinh". Chỉ **Quản trị viên** và **Quản lý chi nhánh** đổi được mục này.

::: steps
1. Vào **Học online → Thi thử**, ở nhóm cần chỉnh bấm **Ai được vào**.
2. Phần **Học sinh**: chọn **Tất cả** hoặc **Giới hạn**. Khi giới hạn, chọn một hay nhiều cách:
   - **Khối**: bấm số khối, ví dụ 12. Khối tính theo lớp học sinh đang học.
   - **Lớp**: tìm theo tên, mã lớp hoặc khối rồi tích lớp.
   - **Từng học sinh**: gõ tên, mã học sinh hoặc số điện thoại rồi bấm **Chọn**.
3. Phần **Nhân sự**: chọn **Tất cả GV/TG** hoặc **Chỉ người được chọn**, rồi tích từng giáo viên, trợ giảng. Quản trị viên và Quản lý chi nhánh luôn vào được.
4. Bấm **Lưu**.
:::

Học sinh được vào khi khớp bất kỳ điều nào: thuộc khối đã chọn, học lớp đã chọn, hoặc được chọn tên. Giới hạn mà chưa chọn ai thì hộp hiện dòng cam "Chưa chọn ai", nghĩa là không học viên nào vào được nhóm đó.

Khi một nhóm đã giới hạn:

- Đề của nhóm không hiện ở trang thi thử công khai và khối Thi thử ngoài trang chủ với khách và học viên ngoài danh sách. Học viên trong danh sách đăng nhập là thấy.
- Kỳ thi theo lịch của nhóm chỉ người trong danh sách đăng ký và vào thi được. Người đã đăng ký từ trước nhưng nay ngoài danh sách sẽ không vào thi được.
- Học viên đã làm đề trước khi nhóm bị giới hạn vẫn xem lại được bài cũ, nhưng không mở được lượt mới.
- Giáo viên, trợ giảng không có tên thì không thấy nhóm đó ở trang Thi thử, không soạn và không xem được bài làm của đề trong nhóm.

## Thêm đề

::: steps
1. Ở nhóm cần thêm, bấm **Thêm đề vào nhóm này**. Hộp **Thêm đề thi thử** hiện ra.
2. Chọn **Định dạng đề** (xem bảng dưới).
3. Nhập **Tên đề**.
4. Với đề tự do, nhập **Thời gian làm bài (phút)** từ 5 đến 600. Đề HSA, TSA không có ô này, giờ làm bài lấy theo chuẩn của từng phần.
5. Bấm **Tạo đề**. Đề tạo xong ở trạng thái đang soạn.
:::

| Định dạng | Mô tả |
| --- | --- |
| Đề tự do | Một đồng hồ, bạn tự đặt số câu. |
| HSA | Đánh giá năng lực ĐHQGHN: 150 câu, 195 phút, 150 điểm. |
| TSA | Đánh giá tư duy Bách khoa Hà Nội: 100 câu, 150 phút, 100 điểm. |

Đã có sẵn đề ở mục Đề kiểm tra thì không cần soạn lại: mở đề đó, bấm **Đưa vào phòng thi**, xem [Đề kiểm tra](../hoc-tap/bai-danh-gia.md#dua-vao-phong-thi).

Đề HSA và TSA có 3 phần đúng chuẩn kỳ thi, mỗi phần một đồng hồ riêng, làm xong phần nào khoá phần đó. Khi soạn câu, bạn chọn câu thuộc phần nào (và chủ đề, với phần Khoa học của HSA). Phòng thi vẫn mở được khi số câu chưa đủ chuẩn, thẻ đề sẽ ghi "rút gọn".

Đề HSA, TSA để **Số lượt làm bài** là không giới hạn thì học viên chọn được hai chế độ: **Thực chiến** (làm cả đề) hoặc **Luyện tập** (làm riêng một phần, không lên bảng xếp hạng). Đề giới hạn lượt chỉ thi thực chiến, phù hợp khi bạn dùng đề để thi thật. Xem phía học viên ở [Phòng thi thử và thi HSA, TSA](phong-thi.md).

## Soạn câu hỏi cho đề

Bấm vào tên đề ở cột bên trái để mở biểu mẫu **Thông tin đề thi thử**. Bạn điền **Tên đề**, **Ảnh bìa đề** (dán đường dẫn ảnh tỉ lệ 16:9, bỏ trống sẽ dùng ô màu mặc định), **Nhóm đề**, giới thiệu đề, thời gian, số lượt làm bài, giờ mở và đóng đề, rồi bấm **Lưu đề**.

Cách thêm câu hỏi giống bài trong khoá, gồm soạn tay, Excel, ngân hàng câu hỏi hoặc AI đọc Word, PDF, ảnh. Xem chi tiết ở [Bài học, video và bài tập](bai-hoc-va-bai-tap.md).

Trong hộp soạn câu có hai ô dành riêng cho việc chữa bài và chấm điểm:

- **Video chữa (link YouTube)**: dán link video thầy cô chữa câu này. Để video ở chế độ Không công khai trên YouTube. Học viên chỉ thấy nút **Video chữa** sau khi nộp bài, và chỉ khi đề cho xem đáp án. Trong danh sách câu, câu có video ghi thêm "▶ video chữa".
- **Mức độ**: 1 Nhận biết, 2 Thông hiểu, 3 Vận dụng, 4 Vận dụng cao. Với đề TSA, mức độ là độ khó tạm để tính điểm IRT khi đề chưa đủ người thi, xem [Tổ chức kỳ thi theo lịch và hiệu chỉnh điểm IRT](quan-ly-ky-thi.md).

### Gắn văn bản đọc hiểu cho nhiều câu

Phần đọc hiểu thường có một văn bản dùng chung cho nhiều câu. Thay vì dán lại vào từng câu, bạn dán một lần rồi chọn các câu dùng chung.

::: steps
1. Mở đề, ở danh sách câu hỏi bấm **Gắn văn bản đọc hiểu**.
2. Dán cả văn bản vào ô **Văn bản đọc hiểu**. Đánh số [1], [2]… ở đầu mỗi đoạn để câu hỏi kiểu "Theo đoạn [2]" tìm đúng đoạn.
3. Ở ô **Phần của đề**, chọn phần chứa các câu, rồi tích các câu dùng văn bản này. Có thể bấm **Chọn tất cả trong phần** hoặc chọn theo khoảng **Từ câu** … **đến câu**.
4. Bấm **Gắn cho … câu**.
:::

Phòng thi hiện văn bản bên trái, câu hỏi bên phải. Muốn bỏ văn bản khỏi các câu đã gắn thì mở lại hộp và bấm **Gỡ văn bản**.

Ở cột danh sách đề, đề nào có câu hỏi nhắc tới đoạn văn ("đoạn [2]", "bài đọc"…) mà chưa có văn bản thì hiện nhãn cam "… câu đọc hiểu chưa có văn bản". Nhãn này để nhắc bạn gắn văn bản trước khi công khai đề.

Phần cài đặt riêng của đề thi thử:

- **Công khai trong phòng thi thử**: bật thì ai cũng thấy và vào thi được (cần tài khoản để lưu điểm). Tắt là đang soạn, chỉ mình thấy.
- **Điểm đạt (%)**: để trống là chỉ báo điểm, không báo Đạt hay Chưa đạt.
- **Cho xem lại đáp án sau khi nộp**: tắt khi đề còn dùng cho đợt thi sau. Tắt thì học viên không xem được lời giải, video chữa, và câu sai của đề cũng không vào sổ câu sai của học viên.

## Công khai hoặc ẩn đề

Cạnh mỗi đề ở danh sách có nút bấm nhanh để công khai hoặc ẩn đề. Đề chưa có câu hỏi thì chưa công khai được. Bấm **Xem trang đề** trong biểu mẫu để xem đúng trang người lạ nhìn thấy, hoặc bấm **Phòng thi thử** ở đầu trang để mở phòng thi.

Phía trên danh sách có số đề, số đề công khai và số lượt thi đã nộp. Số lượt và bảng xếp hạng của đề chỉ tính lượt thi thực chiến, không tính lượt luyện tập từng phần.

## Xem thử phòng thi như học viên

Quản trị viên, Quản lý chi nhánh, Giáo viên và Trợ giảng vào được phòng thi HSA, TSA ở chế độ xem thử. Mở trang đề (bấm **Xem trang đề**), bấm **Bắt đầu thi**, rồi ở trang bài bấm **Vào phòng thi xem thử**. Màn xác nhận ghi rõ "Bạn là nhân sự đang xem thử phòng thi". Giao diện và đồng hồ giống hệt học viên, nhưng lượt xem thử không lưu điểm và không lên bảng xếp hạng. Chữ in mờ trên màn hình ghi "XEM THỬ" kèm tên của bạn.

## Kỳ thi theo lịch và điểm IRT

Đề HSA, TSA có thể dùng cho một kỳ thi chung theo giờ: học viên đăng ký trước, vào thi cùng khung giờ, mỗi người một lượt. Đề TSA còn có điểm IRT ước tính và nút hiệu chỉnh. Hai việc này chỉ Quản trị viên và Quản lý chi nhánh làm được, xem [Tổ chức kỳ thi theo lịch và hiệu chỉnh điểm IRT](quan-ly-ky-thi.md).

::: danger Không thể hoàn tác
Bấm **Xoá đề** sẽ mất luôn câu hỏi, mọi lượt thi, bảng xếp hạng và các kỳ thi theo lịch của đề. Muốn tạm giấu thì chỉ cần tắt **Công khai trong phòng thi thử**.
:::

## Câu hỏi thường gặp

::: details Tôi bật công khai nhưng đề không hiện ở phòng thi thử?
Đề chưa có câu hỏi thì chưa hiện ở phòng thi thử dù đã bật công khai. Thêm câu hỏi trước.
:::

::: details Có bắt buộc đăng nhập mới thi thử được không?
Ai cũng thấy đề công khai và vào thi được, nhưng cần tài khoản để lưu điểm. Riêng nhóm đề đã giới hạn ở mục **Ai được vào** thì phải đăng nhập bằng tài khoản học viên trong danh sách mới thấy.
:::

::: details Học sinh lớp 12 nói không thấy đề HSA?
Mở **Ai được vào** của nhóm đề. Nếu nhóm giới hạn theo khối thì khối tính theo lớp em đang học (ghi danh đang học). Em chưa được xếp lớp nào thì chọn tên em ở mục **Từng học sinh**.
:::
