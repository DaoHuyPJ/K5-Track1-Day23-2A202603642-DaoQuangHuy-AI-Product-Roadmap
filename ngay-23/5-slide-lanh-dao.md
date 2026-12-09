# 5 · Slide lộ trình cho lãnh đạo (ở nhà)

> Điền theo [Nhiệm vụ 5](../docs/08-nhiem-vu-5-va-nop-bai.md). Năm ô theo đúng thứ tự, **mỗi ô tối đa 60 chữ**. Ý trên cùng là tóm tắt của các ý bên dưới: người nghe chỉ kịp nghe câu đầu vẫn biết phải quyết định gì.

## A · Năm ô của slide

| Ô | Nội dung |
|---|---|
| 1. Kết luận | Đề nghị duyệt thử trợ lý AI soạn phiếu đặt vé xe khách cho 3 nhà xe trong 90 ngày, lỗ tối đa khoảng 16,5 triệu đ; ngày 75 (27/02/2027) quyết định cho AI tự hỏi lại khách nếu đạt ≥ 85% ca đúng và 0 lỗi nghiêm trọng trên 500 ca. |
| 2. Ba việc chính | Bây giờ: AI soạn phiếu, nhân viên duyệt 100%, bộ đề 500 ca, prompt v3. · Tiếp theo: AI tự hỏi lại trường thiếu, hướng tới Mức 2 biên 65%, quyết định ngày 150. · Sau này: thử giữ chỗ tự động khi có nhà xe mở phần mềm bán vé. |
| 3. Cần gì | 2 nhân viên trực mỗi ca và 1 kỹ sư AI; khoảng 16,5 triệu đ biến phí cho 90 ngày; 3 nhà xe đồng ý cho dùng tin nhắn đã ẩn danh; 4 giờ mỗi tuần của quản lý phòng vé để duyệt cổng; người phụ trách tuân thủ ký phân loại rủi ro. |
| 4. Rủi ro lớn nhất | AI đoán sai ngày, giờ làm khách lỡ chuyến: bản Day 21 còn 4 lỗi nghiêm trọng trên 24 ca. Kiểm chứng sớm: nhân viên duyệt 100% phiếu, cài ca sai để đo người duyệt, chỉ cho AI tự gửi khi 0 lỗi trên 500 ca. |
| 5. Khi nào xem lại | Ngày 30 (13/01): tỷ lệ phiếu không phải sửa. Ngày 60 (12/02): đã qua cổng chưa, chưa qua thì báo ngay. Ngày 90 (14/03): đi tiếp, sửa hay dừng. Có mô hình mới hoặc giá mô hình đổi: chạy lại bộ đề, tính lại biên trong 1 tuần. |

## B · Slide

- Link hoặc file slide: [Slide](slide-lanh-dao.pdf)

File nguồn của slide: [`slide-lanh-dao.html`](slide-lanh-dao.html) (trang 1: năm ô; trang 2: bảng lộ trình). PDF xuất từ file HTML bằng trình duyệt.

## C · Tập trả lời hai câu hỏi của lãnh đạo

| Câu hỏi | Câu trả lời của tôi |
|---|---|
| Bao giờ xong? | Tầng Bây giờ em cam kết ngày giao: ngày 21 (04/01/2027) bật bản AI soạn phiếu cho 3 nhà xe, ngày 60 (12/02/2027) có prompt v3, ngày 75 (27/02/2027) cho AI tự hỏi lại khách nếu qua cổng ≥ 85% ca đạt và 0 lỗi nghiêm trọng trên 500 ca. Tầng Tiếp theo em chưa hứa ngày giao: ngày 150 (13/05/2027) có quyết định lên Mức 2 hay không, nếu field accuracy ≥ 97% trên 1.000 ca và khiếu nại < 1%. Giữ chỗ tự động chỉ làm khi đã ở Mức 2 ổn và có nhà xe mở phần mềm bán vé; chưa có ngày. |
| Nếu sai thì sao? | Ngày 75 mà bộ đề còn dưới 80% ca đạt, còn lỗi nghiêm trọng, hoặc nhân viên phải sửa quá 30% phiếu, em dừng việc cho AI tự gửi, giữ nhân viên duyệt 100% và thu hẹp còn 4 trường bắt buộc. Ngày 60 chưa qua cổng thì em báo anh chị ngay hôm đó, không đợi ngày 75. Dưới 3 trong 10 nhà xe chịu trả ≥ 1.000 đ mỗi yêu cầu thì dừng mở rộng và làm lại gói giá. Mức lỗ biến phí tối đa của 90 ngày thử khoảng 16,5 triệu đ (ước lượng). |
