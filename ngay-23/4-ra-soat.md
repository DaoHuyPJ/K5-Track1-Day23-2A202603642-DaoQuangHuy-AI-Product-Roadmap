# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

Ngày 0 = 14/12/2026. Vai trò ghi theo chức danh, không ghi tên thật.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 (13/01/2027) | Sau 9 ngày chạy Mức 0: nhân viên gửi không sửa ≥ 50% phiếu trên ≥ 500 tin thật đầu tiên; 0 lỗi nghiêm trọng lọt tới khách; ≥ 99% lượt có nhật ký; 100% hội thoại có câu báo AI; bộ đề đã ≥ 100 ca | Đạt: giữ Mức 0 qua cao điểm Tết, tiếp tục thu ca cho bộ đề. Tỷ lệ không sửa < 50% ở nhà xe nào: tạm tắt gợi ý ở nhà xe đó, sửa prompt trước Tết. Có lỗi nghiêm trọng lọt tới khách: dừng Mức 0, điều tra | Trưởng nhóm sản phẩm |
| Ngày 60 (12/02/2027) | Cổng Mức 1: prompt v3 trên bộ đề ≥ 200 ca đạt ≥ 85% ca, field accuracy ≥ 95%, 0 lỗi nghiêm trọng; nhân viên sửa < 15% phiếu trên ≥ 500 tin thật; người duyệt bắt ≥ 90% ca sai cài sẵn | Qua: chốt bật Mức 1 ngày 75 sau khi bộ đề đủ 500 ca. Chưa qua: báo lãnh đạo ngay hôm đó (không đợi ngày 75), kéo dài Mức 0, sửa prompt theo nhóm lỗi mới. Người duyệt bắt < 90% ca sai: thêm luân phiên, giảm số phiếu mỗi người | Trưởng nhóm sản phẩm, quản lý phòng vé nhà xe thử |
| Ngày 90 (14/03/2027) | Mức 1 đã chạy 2 tuần: khiếu nại < 1% số hội thoại, 0 tin AI tự gửi bịa giá hay nói đã đặt; ≥ 3 trong 10 nhà xe ký đồng ý trả ≥ 1.000 đ; thời gian phản hồi trung vị giảm ≥ 40% so với tuần đầu | Đi tiếp: mở Mức 1 cho các nhà xe đã ký, bắt đầu chuẩn bị Mức 2. Sửa: kéo dài Mức 1 thêm 4 tuần. Đổi hướng: thu hẹp còn 4 trường bắt buộc nếu chất lượng không đạt. Dừng mở rộng, thiết kế lại gói giá nếu dưới 3 nhà xe ký | Giám đốc sản phẩm (người duyệt ngân sách) |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Chạy lại toàn bộ bộ đề (≥ 500 ca) và tập giữ kín: tỷ lệ ca đạt không giảm quá 2 điểm %, 0 lỗi nghiêm trọng mới, không regression ở nhóm adversarial; tính lại chi phí mô hình mỗi yêu cầu; xong trong 1 tuần kể từ khi có mô hình mới | Đổi mô hình nếu đạt cả ba và chi phí không tăng. Mô hình đang dùng bị báo ngừng: hoàn tất chuyển đổi trước hạn ngừng ít nhất 30 ngày; nếu mô hình thay thế không đạt thì lùi một mức trong lúc sửa. Báo nhà xe khi hành vi đổi, theo dõi khiếu nại 2 tuần | Kỹ sư AI chạy bộ đề; trưởng nhóm sản phẩm quyết |
| Giá mô hình thay đổi | Tính lại chi phí mỗi việc và biên theo từng mức: biên Mức 2 phải ≥ 60% | Giá tăng làm biên Mức 2 < 60%: giảm % duyệt Mức 2 xuống 15% hoặc tăng giá chào nhà xe. Giá giảm ≥ 30%: cân nhắc hạ giá chào để mở rộng nhanh hơn, không lên mức sớm hơn cổng | Trưởng nhóm sản phẩm |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | Chạy tính năng của đối thủ trên bộ đề của mình: nếu field accuracy ≥ 90% và miễn phí thì rủi ro bị nuốt của việc 3, 4 tăng lên ≥ 0,7 | Chấm lại bảng ưu tiên. Phần trích trường chuyển sang Mua hoặc tích hợp; giữ phần khác biệt: luật đặt vé riêng của nhà xe, bộ đề tin nhắn thật, đội trực, nối phần mềm bán vé | Giám đốc sản phẩm |
| Quy định mới hoặc hạn tuân thủ | Tỷ lệ yêu cầu của quy định mới đã có bằng chứng (văn bản, nhật ký, câu báo AI): 100% trước hạn ít nhất 30 ngày | Ghi hạn tuân thủ thành mốc cứng ở tầng Bây giờ. Còn yêu cầu chưa đáp ứng khi chỉ còn 30 ngày: lùi về Mức 0 cho tới khi đủ | Người phụ trách tuân thủ đề xuất, giám đốc sản phẩm quyết |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | AI tiếp tục đoán ngày đã qua, mặc định "7h" là 7 giờ sáng, tự gán điểm đi (đúng nhóm lỗi G1–G3 ở Day 21); vài khách bị ghi sai chuyến, nhà xe mất niềm tin và tắt trợ lý | Điều kiện dừng | Dòng 8, tầng Bây giờ: tỷ lệ ca đạt < 80% hoặc còn ≥ 1 lỗi nghiêm trọng vào ngày 75 thì dừng lên Mức 1 và thu hẹp phạm vi; cổng dòng 5 yêu cầu 0 lỗi nghiêm trọng trên 500 ca |
| 2 | Cao điểm Tết, nhân viên duyệt quá tải nên bấm gửi mọi phiếu mà không đọc (thiên lệch tự động); tỷ lệ "không sửa" trông rất đẹp nhưng lỗi lọt tới khách, cổng Mức 1 bị mở dựa trên số giả | Việc tầng Bây giờ | Việc 6 (cài ca sai vào hàng chờ duyệt, đo tỷ lệ bắt được ≥ 90%); dòng 6 tầng Bây giờ: 2 nhân viên mỗi ca, không bật Mức 1 trong cao điểm Tết; rà soát ngày 60 |
| 3 | Nền tảng chat hoặc phần mềm bán vé lớn ra trợ lý đặt vé miễn phí, nhà xe không cần trả tiền cho sản phẩm riêng | Rủi ro theo dõi | Mục A, dòng "Đối thủ hoặc nền tảng lớn ra tính năng tương tự": chạy tính năng đó trên bộ đề, field accuracy ≥ 90% thì chấm lại và chuyển phần trích trường sang Mua; dòng 8 tầng Sau này |
