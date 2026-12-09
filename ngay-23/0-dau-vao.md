# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

Sản phẩm: trợ lý AI đặt vé xe khách liên tỉnh, đã đặc tả và đánh giá ở Lab Day 21 (repo [K5-Track1-Day21-2A202603642-DaoQuangHuy](https://github.com/DaoHuyPJ/K5-Track1-Day21-2A202603642-DaoQuangHuy), nhánh `main`). Mọi số ghi "Day 21" bên dưới lấy từ các file đó; số không có nguồn được ghi là ước lượng.

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Chưa | Không có file CS9 cho sản phẩm đặt vé | Ước lượng nhanh ở NV3 mục B (chi phí mô hình, hạ tầng, giờ người duyệt, doanh thu mỗi yêu cầu), ghi rõ là ước lượng, tự tin 0,5. Thêm việc 7 "kiểm chứng giá nhà xe sẵn lòng trả" vào tầng Bây giờ |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Có | Đặc tả [`ngay-21/1-task.md`](https://github.com/DaoHuyPJ/K5-Track1-Day21-2A202603642-DaoQuangHuy/blob/main/ngay-21/1-task.md): 7 trường đặt vé, 3 trạng thái, luật thời gian, 10 ca biên E1–E10. Chưa có phỏng vấn nhà xe | Nguồn cho danh sách việc NV1 (việc 2, 3, 4, 8, 9). Thiếu phỏng vấn nhà xe nên việc 7 gộp luôn phỏng vấn 10 nhà xe |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Có | Kết quả v1/v2 [`ket-qua/v1.csv`](https://github.com/DaoHuyPJ/K5-Track1-Day21-2A202603642-DaoQuangHuy/blob/main/ket-qua/v1.csv) và [`ngay-21/4-analysis.md`](https://github.com/DaoHuyPJ/K5-Track1-Day21-2A202603642-DaoQuangHuy/blob/main/ngay-21/4-analysis.md): v1 đạt 16/24 ca (66,7%), field accuracy 94,0%, status 87,5%, 4 lỗi nghiêm trọng CF1; danh sách lỗi nghiêm trọng CF1–CF5 ở [`3-rubric.md`](https://github.com/DaoHuyPJ/K5-Track1-Day21-2A202603642-DaoQuangHuy/blob/main/ngay-21/3-rubric.md). Chưa có báo cáo chạy thử với tin nhắn thật | Số v1 dùng làm điểm xuất phát của cổng Mức 1 (NV3) và chỉ số tầng Bây giờ (NV4). Thiếu chạy thử thật: việc 3 (Mức 0 với 3 nhà xe) tạo ra báo cáo đó |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Có | Bộ đề [`ngay-21/2-dataset.csv`](https://github.com/DaoHuyPJ/K5-Track1-Day21-2A202603642-DaoQuangHuy/blob/main/ngay-21/2-dataset.csv) v1.1 = 27 ca (6 nhóm); quality bar ở `3-rubric.md`: ca đạt ≥ 85%, field accuracy ≥ 95%, status ≥ 90%, 0 lỗi nghiêm trọng; Giám khảo khớp người chấm 6/8 | Cổng đánh giá NV3; chấm Sẵn sàng đánh giá NV2 ở mức vừa (27 ca < 200). Việc 1 "xây bộ đề tin thật: 200 ca phát triển và 500 ca đánh giá giữ kín" vào tầng Bây giờ |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Chưa | Đặc tả Day 21 chỉ có ràng buộc "không xin CCCD, OTP, số thẻ"; chưa có phân loại rủi ro, chưa có cơ chế xin đồng ý xử lý tên, số điện thoại khách | Việc 5 vào tầng Bây giờ: người phụ trách tuân thủ xác minh nghĩa vụ áp dụng cho từng mức tự động, câu báo khách đang nói chuyện với AI, căn cứ xử lý tên và số điện thoại, quyền của khách, thời hạn lưu; phải xong trước khi chạy với khách thật (ngày 21) |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Chưa | Chưa có nhật ký từng lượt AI hay bảng theo dõi khi chạy thật | Dùng lịch rà soát mẫu ở `4-ra-soat.md`. Vì cổng Mức 1 cần đo tỷ lệ nhân viên sửa phiếu trên tin nhắn thật, thêm việc 6 "nhật ký và bảng giám sát" vào tầng Bây giờ |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: số yêu cầu đặt vé của khách được ghi nhận đúng tuyến, đúng ngày, đúng số vé và được phản hồi trong 10 phút, đếm mỗi tuần trên mỗi nhà xe.
- Chỉ số đầu vào 1: tỷ lệ trường đặt vé AI trích đúng trên bộ đề (field accuracy; Day 21 v1 = 94,0% trên 24 ca, đích ≥ 97%).
- Chỉ số đầu vào 2: tỷ lệ phiếu nháp AI soạn mà nhân viên trực gửi đi không phải sửa, tính trên số yêu cầu đặt vé thật từ khi chạy Mức 0. Đây là chỉ số trung gian: "không sửa" chưa chứng minh phiếu đúng, nên đi kèm kiểm mẫu 50 phiếu mỗi tuần.
- Chỉ số đầu vào 3: thời gian trung vị từ tin nhắn đầu tiên của khách đến phản hồi đầu tiên, tính bằng phút cho mỗi yêu cầu đặt vé (một hội thoại), chỉ tính tin đến trong khung trực 6h–23h, đo mỗi tuần. Số nền đo từ lịch sử chat 4 tuần trước khi bật AI (trước ngày 21), không lấy tuần đầu chạy AI làm nền.
