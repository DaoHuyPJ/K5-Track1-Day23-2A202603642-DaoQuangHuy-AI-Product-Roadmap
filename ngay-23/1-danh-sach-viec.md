# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

Quy ước ngày: **ngày 0 = 14/12/2026** (thứ Hai), là ngày bắt đầu lộ trình. "Ngày 30" là 30 ngày sau ngày 0. Thử nghiệm với **3 nhà xe**, ước lượng mỗi nhà xe khoảng 60 yêu cầu đặt vé qua chat mỗi ngày (ước lượng, chưa đo). Số "Day 21" lấy từ [`4-analysis.md`](https://github.com/DaoHuyPJ/K5-Track1-Day21-2A202603642-DaoQuangHuy/blob/main/ngay-21/4-analysis.md) và [`5-decision.md`](https://github.com/DaoHuyPJ/K5-Track1-Day21-2A202603642-DaoQuangHuy/blob/main/ngay-21/5-decision.md).

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Mở rộng bộ đề đặt vé từ 27 lên 200 ca (lấy từ tin nhắn thật đã ẩn danh của 3 nhà xe thử), cho đội sản phẩm | Đo được chất lượng trích trường đủ tin cậy trước khi cho AI tự gửi tin | Ta tin rằng bộ đề 200 ca có đáp án do 2 người gán độc lập sẽ cho đội đo field accuracy và lỗi nghiêm trọng đủ chắc để quyết định lên Mức 1 | Bộ đề đạt ≥ 200 ca, mỗi nhóm trong 6 nhóm ≥ 20 ca, 2 người gán khớp ≥ 90% số trường, trước ngày 45 |
| 2 | Viết prompt v3 từ v1 (luật thời gian kèm ví dụ đối chứng, thu hẹp luật phạm vi, chặn injection), cho phòng vé nhà xe | Hết lỗi đoán ngày đã qua, tự gán điểm đi và bị injection | Ta tin rằng prompt v3 xuất phát từ v1, sửa 3 hướng đã ghi ở Day 21, sẽ nâng tỷ lệ ca đạt từ 66,7% lên mức quality bar mà không gây regression | Tỷ lệ ca đạt ≥ 85%, field accuracy ≥ 95%, 0 lỗi nghiêm trọng CF1–CF5 trên bộ đề ≥ 200 ca, trước ngày 60 |
| 3 | AI đọc tin nhắn, soạn sẵn phiếu đặt vé 7 trường và câu trả lời cho nhân viên phòng vé duyệt (Mức 0), tại 3 nhà xe thử | Nhân viên phòng vé trả lời khách nhanh hơn và gõ phiếu ít hơn | Ta tin rằng phiếu nháp và câu trả lời soạn sẵn cho nhân viên phòng vé sẽ rút ngắn thời gian phản hồi khách vì nhân viên chỉ cần đọc và bấm gửi | Thời gian phản hồi trung vị giảm ≥ 40% so với số đo tuần đầu, nhân viên gửi không sửa ≥ 70% phiếu, đo trên ≥ 500 tin nhắn thật, trước ngày 75 |
| 4 | Cho AI tự gửi câu hỏi lại khi thiếu trường bắt buộc và tin từ chối ngoài phạm vi (Mức 1), cho khách nhắn tin đặt vé | Khách bổ sung đủ thông tin sớm hơn, kể cả lúc phòng vé không có người trực | Ta tin rằng để AI tự hỏi lại đúng các trường còn thiếu cho khách sẽ giúp khách có đủ thông tin đặt vé nhanh hơn mà không tăng khiếu nại, vì câu hỏi lại không hứa hẹn gì | ≥ 60% yêu cầu thiếu thông tin được khách bổ sung đủ trong 10 phút, khiếu nại < 1% số hội thoại, trên ≥ 1.000 hội thoại, trước ngày 150 |
| 5 | Phân loại rủi ro, câu báo khách đang nói chuyện với AI, xin đồng ý xử lý tên và số điện thoại, cho nhà xe và khách | Được phép chạy với khách thật và được phép lên Mức 2 | Ta tin rằng hoàn tất hồ sơ tuân thủ ngay từ Mức 0 sẽ giúp nhà xe dám bật trợ lý cho khách thật và không phải dừng hệ thống giữa chừng vì thiếu căn cứ pháp lý | 100% hội thoại có câu báo AI ở tin đầu (kiểm trên nhật ký), bản phân loại rủi ro có người phụ trách tuân thủ ký, trước ngày 21 |
| 6 | Nhật ký từng lượt AI, bảng giám sát hằng ngày, cài ca sai vào hàng chờ duyệt, cho đội sản phẩm và quản lý phòng vé | Đo được cổng trên tin nhắn thật và phát hiện người duyệt bấm đồng ý mà không đọc | Ta tin rằng ghi nhật ký từng lượt và cài sẵn ca sai vào hàng chờ duyệt sẽ cho đội số liệu thật để mở cổng và bắt được thiên lệch tự động của người duyệt | ≥ 99% lượt AI có nhật ký đủ đầu vào, đầu ra, người duyệt, phần bị sửa; người duyệt bắt được ≥ 90% ca sai cài sẵn trong 4 tuần đầu; nhật ký chạy trước ngày 21 |
| 7 | Phỏng vấn và chào bán thử gói tính theo yêu cầu đặt vé cho 10 nhà xe nhỏ và vừa | Biết nhà xe có trả tiền không, trả bao nhiêu (biến nguy hiểm nhất vì chưa có CS9) | Ta tin rằng nhà xe nhỏ thiếu người trực chat buổi tối sẽ sẵn lòng trả khoảng 1.200 đ cho mỗi yêu cầu đặt vé được xử lý | ≥ 3 trong 10 nhà xe ký thư đồng ý trả ≥ 1.000 đ mỗi yêu cầu sau giai đoạn thử, trước ngày 75 |
| 8 | AI tra lịch chạy, chỗ trống và tự giữ chỗ trong phần mềm bán vé (Mức 3), cho khách đặt vé | Khách đặt xong vé không cần nhân viên | Ta tin rằng nối AI với phần mềm bán vé của nhà xe sẽ cho khách giữ chỗ ngay trong hội thoại mà không tăng ca giữ chỗ sai | ≥ 30% yêu cầu được giữ chỗ không cần người, 0 ca giữ sai tuyến, ngày hoặc số vé trên ≥ 3.000 ca, trước ngày 330 |
| 9 | Trả lời câu hỏi chung (hành lý, điểm đón, chính sách đổi trả vé) cho khách nhắn tin | Giảm tin nhắn hỏi đáp chung nhân viên phải tự trả lời | Ta tin rằng trả lời tự động các câu hỏi chung theo tài liệu nhà xe cung cấp sẽ giảm tải tin nhắn cho nhân viên phòng vé | ≥ 50% câu hỏi chung được trả lời đúng theo tài liệu, sai < 3%, trên ≥ 300 câu hỏi, trước ngày 120 |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

Mốc thang nhóm dùng: Độ phủ 5 = mọi yêu cầu đặt vé của nhà xe thử trong quý; Công sức 1 = vài ngày một người, 3 = khoảng 1 người-tháng, 5 = nhiều người-tháng. Tự tin 1 chỉ dùng khi có số đo Day 21 hoặc căn cứ pháp lý bắt buộc.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5 | 3 | 0,8 | 2 | 0,4 | 0,6 | 0,1 | 4,28 | 3 | Tự làm | Bộ đề là tài sản riêng (tin nhắn thật, luật đặt vé riêng), rủi ro bị nuốt 0,1. Sẵn sàng dữ liệu 0,4 vì mới có 27 ca tự viết, chưa có quyền dùng tin nhắn thật; phải xong trước cổng Mức 1 |
| 2 | 5 | 4 | 0,8 | 1 | 0,4 | 0,5 | 0,3 | 9,86 | 1 | Tự làm | Công sức 1 vì hướng sửa đã ghi ở Day 21 mục 9. Tự tin 0,8 chứ không 1: v2 từng tăng điểm nhưng gây 4 ca regression. Sẵn sàng đánh giá 0,5 vì bộ đề mới 27 ca |
| 3 | 4 | 4 | 0,8 | 3 | 0,3 | 0,5 | 0,4 | 2,39 | 6 | Tự làm | Hạng 6 nhưng đưa vào tầng Bây giờ trước việc 7: Mức 0 là nguồn duy nhất của tin nhắn thật cho việc 1 và số đo cho cổng Mức 1. Phải bật trước cao điểm Tết (06/02/2027) để thu đủ mẫu |
| 4 | 3 | 3 | 0,5 | 2 | 0,3 | 0,4 | 0,4 | 1,22 | 7 | Tự làm | Để tầng Tiếp theo: chỉ làm khi qua cổng Mức 1. Tự tin 0,5 vì chưa đo tỷ lệ khách bổ sung thông tin. Rủi ro bị nuốt 0,4: luật hỏi lại gắn với 7 trường riêng của nhà xe |
| 5 | 5 | 2 | 1 | 1 | 0,8 | 0,7 | 0 | 8,75 | 2 | Tự làm | Hạn cứng: phải báo khách đang tương tác với AI ngay từ Mức 0 (Luật Trí tuệ nhân tạo, Điều 11) và phân loại rủi ro trước Mức 2 (Điều 9). Tự tin 1 vì là yêu cầu bắt buộc, không phải hy vọng |
| 6 | 5 | 2 | 0,8 | 2 | 0,6 | 0,5 | 0,2 | 2,79 | 5 | Tự làm | Không có nhật ký thì không đo được cổng Mức 1 trên tin nhắn thật (NV0 dòng 6 là Chưa). Rủi ro bị nuốt 0,2: công cụ ghi log có thể mua một phần, nhưng chỉ số đặt vé phải tự định nghĩa |
| 7 | 2 | 5 | 0,5 | 1 | 0,2 | 0,3 | 0 | 3,13 | 4 | Tự làm | Kiểm chứng biến nguy hiểm nhất (giá nhà xe trả) vì chưa có CS9; gần như không phải xây. Tự tin 0,5 vì 1.200 đ mới là ước lượng |
| 8 | 4 | 5 | 0,5 | 5 | 0,1 | 0,1 | 0,3 | 0,94 | 8 | Chờ | Cần Mức 2 ổn định và quyền truy cập phần mềm bán vé của nhà xe (sẵn sàng dữ liệu 0,1). Xem lại ngày 180 (12/06/2027) cùng quyết định lên Mức 2 |
| 9 | 3 | 2 | 0,5 | 2 | 0,3 | 0,2 | 0,9 | 0,52 | 9 | Mua | Rủi ro bị nuốt 0,9: hỏi đáp theo tài liệu là việc chung mô hình nền và tính năng trả lời tự động của nền tảng chat đã làm khá tốt; dùng tính năng có sẵn, không tự xây |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: prompt v3 có công sức thấp nhất (1, vì Day 21 đã chỉ ra 3 hướng sửa và ca kiểm chứng) mà tác động 4 trên mọi yêu cầu (độ phủ 5), nên điểm cơ bản 16, cao hơn 60% so với việc kế tiếp (10); hai hệ số AI chỉ kéo xuống còn 9,86 vì sẵn sàng trung bình 0,45 (bộ đề mới 27 ca) và rủi ro bị nuốt 0,3. Việc hạng 2 (tuân thủ, 8,75) không đứng đầu nhưng vẫn làm song song vì có hạn cứng trước khi chạy với khách thật.
