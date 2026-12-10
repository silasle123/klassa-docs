---
title: "Tổ chức kỳ thi theo lịch và hiệu chỉnh điểm IRT"
description: "Quản trị tạo kỳ thi thử HSA, TSA theo giờ chung, theo dõi người đăng ký, công bố điểm và bảng xếp hạng, hiệu chỉnh điểm IRT cho đề TSA."
roles: [Quản trị viên, Quản lý chi nhánh]
plugin: "Học online"
order: 45
---

# Tổ chức kỳ thi theo lịch và hiệu chỉnh điểm IRT

Kỳ thi theo lịch biến một đề HSA hoặc TSA trong kho đề thành một buổi thi thử chung: học viên đăng ký trước, vào thi trong cùng khung giờ, mỗi người một lượt, điểm và bảng xếp hạng công bố sau giờ thi. Trang này hướng dẫn phần việc của trung tâm. Học viên thấy gì thì xem [Kỳ thi theo lịch](ky-thi-theo-lich.md).

Chỉ **Quản trị viên** và **Quản lý chi nhánh** tạo và quản lý được kỳ thi. Giáo viên, Trợ giảng mở đề HSA, TSA trong kho đề chỉ thấy dòng "Kỳ thi theo lịch và hiệu chỉnh IRT chỉ dành cho quản trị và quản lý chi nhánh."

## Trước khi tạo kỳ thi

- [ ] Đề là đề **HSA** hoặc **TSA** trong [Kho đề thi thử](kho-de-thi-thu.md), đã đủ câu hỏi. Đề tự do không tạo kỳ thi được.
- [ ] Đề đã bật **Công khai trong phòng thi thử**. Đề đang ẩn thì học viên không đăng ký và không vào thi được.
- [ ] Nên dùng một đề **mới, chưa ai làm**. Nếu đề đã có người làm trong lúc **Cho xem lại đáp án sau khi nộp** đang bật, những người đó đã biết đáp án. Không có cách nào lấy lại điều này, nên hoặc dùng đề mới, hoặc ít nhất tắt **Cho xem lại đáp án sau khi nộp** của đề.
- [ ] Nếu muốn đề kín hoàn toàn cả trước lúc mở đăng ký, đặt **Mở đề từ** của đề bằng hoặc sau giờ công bố điểm. Người đã đăng ký vẫn vào thi được trong khung giờ của kỳ, vì kỳ thi không xét giờ mở đề.

Mục **Kỳ thi theo lịch** của mỗi đề luôn có một dòng cảnh báo màu cam nhắc lại các điều trên, kèm số lượt thi thực chiến đề đó đã có.

## Tạo kỳ thi

::: steps
1. Vào **Học online → Thi thử**, bấm tên đề HSA hoặc TSA ở cột bên trái.
2. Kéo xuống dưới biểu mẫu đề, tới mục **Kỳ thi theo lịch**. Bấm **Tạo kỳ thi**.
3. Nhập **Tên kỳ thi** (tối đa 120 ký tự), ví dụ "TSA đợt 1, thi thử chung". **Mô tả (không bắt buộc)** hiện trên thẻ kỳ thi của học viên.
4. Chọn ngày và giờ cho bốn mốc: **Mở đăng ký**, **Đóng đăng ký**, **Bắt đầu thi**, **Đóng cửa vào thi**. Giờ theo múi giờ Việt Nam, chọn kiểu 24 giờ (14:30 là 2 rưỡi chiều).
5. Giờ công bố điểm: để mặc định, hoặc tích **Tự đặt giờ công bố** rồi chọn **Giờ công bố điểm** (xem dưới).
6. Nếu muốn giới hạn số người, nhập **Số chỗ tối đa (để trống = không giới hạn)**.
7. Bấm **Thêm kỳ thi**. Hệ thống báo "Đã tạo kỳ thi".
:::

Luật của bốn mốc giờ:

- **Đóng đăng ký** phải sau **Mở đăng ký**, và phải trước hoặc đúng giờ **Bắt đầu thi**.
- **Đóng cửa vào thi** phải sau **Bắt đầu thi**. Đây là hạn chót để bấm vào thi, không phải giờ nộp bài. Người vào sát giờ đóng cửa vẫn được làm đủ thời gian của đề.
- Giờ công bố mặc định là sau giờ đóng cửa vào thi một khoảng bằng thời gian làm bài cộng 15 phút. Hộp tạo kỳ thi ghi sẵn giờ cụ thể. Giờ tự đặt phải đủ muộn để người vào sát giờ làm xong cả đề, hộp ghi rõ phải sau giờ đóng cửa ít nhất bao nhiêu phút.

::: warning Đề bị khoá trong thời gian kỳ thi
Từ lúc **mở đăng ký** tới khi kỳ thi công bố kết quả, đề này khoá với mọi học viên ở phòng thi thử: không làm bài thường, không luyện từng phần, đáp án của mọi lượt cũ và các câu của đề trong sổ câu sai đều tạm ẩn. Đề mở lại bình thường sau khi kỳ thi công bố (hoặc bị huỷ). Vì vậy đừng đặt giờ mở đăng ký quá sớm nếu đề đang được học viên dùng để luyện.
:::

## Theo dõi kỳ thi

Mỗi kỳ thi là một thẻ trong mục **Kỳ thi theo lịch** của đề, có nhãn trạng thái tính theo giờ hiện tại:

| Nhãn | Nghĩa là |
|---|---|
| **Sắp mở đăng ký** | Chưa tới giờ mở đăng ký. |
| **Đang mở đăng ký** | Học viên đang đăng ký được. |
| **Chờ giờ thi** | Đã đóng đăng ký, chưa tới giờ bắt đầu thi. |
| **Đang thi** | Trong khung giờ vào thi. |
| **Chờ công bố** | Đã đóng cửa vào thi, chưa công bố điểm. |
| **Đang chấm** | Hệ thống đang chấm và xếp hạng. |
| **Đã công bố** | Học viên đã xem được điểm và bảng xếp hạng. |
| **Đã huỷ** | Kỳ thi đã bị huỷ. |

Thẻ ghi các mốc đăng ký, vào thi, giờ công bố điểm (kèm "đặt tay" hoặc "mặc định") và dòng số người đã đăng ký, số người đã nộp.

Bấm **Đăng ký & kết quả** để mở hộp chi tiết:

- **Người đăng ký**: họ tên, số điện thoại, giờ đăng ký và tình trạng **Chưa thi**, **Đang làm** hoặc **Đã nộp**.
- **Kết quả**: hạng, họ tên, điểm, số câu đúng, thời gian làm. Trước khi công bố, bảng có dòng "Chưa công bố — điểm còn tạm".

## Sửa hoặc huỷ kỳ thi

Bấm **Sửa** để đổi thông tin kỳ thi. Kỳ đã có người đăng ký thì hộp sửa nhắc đổi giờ sẽ ảnh hưởng tới họ. Khi đã tới giờ bắt đầu thi, bạn không đổi được giờ đăng ký và giờ bắt đầu nữa, chỉ kéo dài được giờ đóng cửa vào thi.

Bấm **Huỷ kỳ thi** rồi **Xác nhận huỷ kỳ** để huỷ. Người đã đăng ký thấy thẻ "Kỳ thi đã huỷ". Lượt đã làm trở thành lượt thi thường và xem được đáp án nếu đề cho xem.

Mọi người đã đăng ký kỳ đó, kể cả người chưa vào thi, nhận thông báo "Kỳ thi đã bị huỷ" trên web và app. Tin này đi theo công tắc **Kỳ thi theo lịch bị huỷ** trong [Cài đặt học online](cai-dat.md), mặc định đang bật. Nếu bạn tắt công tắc đó hoặc tắt công tắc tổng của khu học online thì không ai nhận tin.

::: danger Không thể hoàn tác
Huỷ rồi thì không khôi phục được kỳ thi. Nếu chỉ cần dời giờ và kỳ chưa tới giờ thi, hãy bấm **Sửa** thay vì huỷ.
:::

Nút **Sửa** và **Huỷ kỳ thi** chỉ còn khi kỳ chưa chấm và chưa công bố.

## Công bố điểm

Đến giờ công bố, hệ thống tự chấm và công bố, không cần ai mở trang. Việc này thường xong trong vài phút sau giờ công bố. Lượt nào học viên bỏ dở giữa chừng được chấm theo phần bài đã lưu và vẫn vào bảng xếp hạng. Sau khi công bố:

- Học viên xem điểm, hạng của mình và bảng xếp hạng top 10 (họ tên đầy đủ).
- Đáp án và lời giải của đề mở lại, nếu đề cho xem đáp án.
- Người đã nộp bài nhận thông báo "Đã có điểm kỳ thi", nếu công tắc **Kỳ thi theo lịch công bố điểm** trong [Cài đặt học online](cai-dat.md) đang bật.

Muốn công bố sớm hơn giờ đã hẹn, bấm **Chấm & công bố ngay** rồi **Chấm và công bố**. Nút này chỉ hiện sau giờ đóng cửa vào thi, và hệ thống từ chối nếu vẫn còn thí sinh đang làm bài. Công bố sớm nghĩa là người đã nộp thấy đáp án ngay, nên chỉ dùng khi chắc mọi người đã làm xong.

Điểm và thứ hạng đã công bố được giữ nguyên, kể cả khi sau này bạn hiệu chỉnh điểm IRT của đề.

## Hiệu chỉnh điểm IRT (đề TSA)

Lượt thi thực chiến đề TSA có thêm **điểm IRT (ước tính)** bên cạnh điểm theo tỉ lệ câu đúng. Đây là điểm quy đổi từ các câu làm đúng. Khi đề còn ít người thi, hệ thống dùng độ khó tạm lấy từ ô **Mức độ** của từng câu, nên điểm còn là ước tính. Đề có càng nhiều lượt thi thực chiến thì hiệu chỉnh càng sát.

Đề HSA chấm theo số câu đúng nên không có phần này.

::: steps
1. Vào **Học online → Thi thử**, bấm tên đề TSA.
2. Dưới biểu mẫu đề, tìm thẻ **Hiệu chỉnh điểm IRT**. Thẻ ghi số câu, số câu có mức độ, số câu đã hiệu chỉnh, số lượt thực chiến và lần hiệu chỉnh gần nhất.
3. Bấm **Hiệu chỉnh IRT**, rồi **Hiệu chỉnh** ở hộp xác nhận.
4. Hệ thống báo số câu đã hiệu chỉnh và số lượt đã chấm lại.
:::

Hiệu chỉnh xong, điểm IRT của các lượt thực chiến của đề được chấm lại, trừ lượt của kỳ thi đã công bố. Chỉ câu đã có đủ nhiều lượt trả lời mới được hiệu chỉnh, câu còn lại vẫn dùng độ khó tạm, thẻ ghi rõ điều kiện này. Lượt luyện tập từng phần không được tính. Khi kỳ thi TSA công bố, hệ thống cũng tự hiệu chỉnh đề trước khi chấm điểm của kỳ.

::: tip Mẹo
Sau khi hiệu chỉnh, mức điểm trung bình phản ánh chính học viên của trung tâm đã thi đề này, không phải mặt bằng toàn quốc. Khi báo điểm cho phụ huynh, nên nói rõ đây là điểm ước tính để tham khảo.
:::

### Đặt mức độ cho câu hỏi

Ô **Mức độ** nằm trong hộp soạn câu, có 4 mức: 1 Nhận biết, 2 Thông hiểu, 3 Vận dụng, 4 Vận dụng cao. Với đề TSA, nên đặt mức độ cho mọi câu để điểm IRT ban đầu hợp lý hơn. Câu lấy từ ngân hàng câu hỏi (bằng **Lấy câu từ ngân hàng câu hỏi** hoặc **Sinh đề theo độ khó**) tự mang theo mức độ đã gắn trong ngân hàng.

## Câu hỏi thường gặp

::: details Một đề tạo được nhiều kỳ thi không?
Được. Mỗi kỳ là một thẻ riêng trong mục **Kỳ thi theo lịch** của đề. Lưu ý đề bị khoá từ lúc kỳ đầu tiên mở đăng ký tới khi mọi kỳ đang mở của đề đã công bố hoặc bị huỷ.
:::

::: details Học viên vào thi muộn có bị thiệt thời gian không?
Không. Chỉ cần vào trước giờ **Đóng cửa vào thi**, học viên vẫn có đủ thời gian làm bài của đề. Vì vậy giờ công bố luôn phải sau giờ đóng cửa một khoảng.
:::

::: details Vì sao đã qua giờ công bố mà thẻ vẫn ghi Chờ công bố?
Hệ thống kiểm tra vài phút một lần, nên kỳ thi thường được công bố trong vài phút sau giờ đã hẹn. Nếu bạn mở trang từ trước giờ công bố, hãy tải lại trang để thấy nhãn mới. Đợi lâu mà vẫn chưa công bố thì bấm **Chấm & công bố ngay**.
:::
