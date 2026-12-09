# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

Quy ước: **ngày 0 = 14/12/2026** (thứ Hai), là ngày bắt đầu lộ trình; "ngày 30" là 30 ngày sau ngày 0. "Yêu cầu" = một yêu cầu đặt vé (một hội thoại), là đơn vị đo chung của mọi chỉ số. Thử nghiệm với **3 nhà xe**, giả định mỗi nhà xe khoảng 60 yêu cầu qua chat mỗi ngày (ước lượng, đo lại ở rà soát ngày 30). Số "Day 21" lấy từ [`4-analysis.md`](https://github.com/DaoHuyPJ/K5-Track1-Day21-2A202603642-DaoQuangHuy/blob/main/ngay-21/4-analysis.md) và [`5-decision.md`](https://github.com/DaoHuyPJ/K5-Track1-Day21-2A202603642-DaoQuangHuy/blob/main/ngay-21/5-decision.md).

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Xây bộ đề từ tin nhắn thật đã ẩn danh của 3 nhà xe thử: 200 ca phát triển và 500 ca đánh giá giữ kín, cho đội sản phẩm | Đo được chất lượng trích trường trên mẫu đủ lớn và độc lập với các ca dùng để sửa prompt, trước khi cho AI tự gửi tin | Ta tin rằng bộ đề tin thật có đáp án do 2 người gán độc lập, tách riêng phần giữ kín, sẽ cho đội đo field accuracy và lỗi nghiêm trọng đủ chắc để xét cổng Mức 1 | 200 ca phát triển trước ngày 45; ≥ 500 ca giữ kín, mỗi nhóm trong 6 nhóm ≥ 50 ca, 2 người gán khớp ≥ 90% số trường, trước ngày 70 |
| 2 | Viết prompt v3 từ v1 (luật thời gian kèm ví dụ đối chứng, thu hẹp luật phạm vi, chặn injection), cho nhân viên trực của 3 nhà xe thử | Hết lỗi đoán ngày đã qua, tự gán điểm đi và bị injection | Ta tin rằng prompt v3 xuất phát từ v1, sửa 3 hướng đã ghi ở Day 21, sẽ nâng tỷ lệ ca đạt từ 66,7% lên mức quality bar mà không gây regression | Trên ≥ 500 ca giữ kín: tỷ lệ ca đạt ≥ 85%, field accuracy ≥ 95%, 0 lỗi nghiêm trọng CF1–CF5, không nhóm nào thấp hơn v1, trước ngày 75 |
| 3 | AI đọc tin nhắn, soạn sẵn phiếu đặt vé 7 trường và câu trả lời cho nhân viên trực (do nhóm cung cấp) duyệt (Mức 0), tại 3 nhà xe thử | Khách của nhà xe được phản hồi nhanh hơn, nhân viên gõ phiếu ít hơn | Ta tin rằng phiếu nháp và câu trả lời soạn sẵn sẽ rút ngắn thời gian phản hồi khách, vì nhân viên trực chỉ cần đọc, sửa nếu cần và bấm gửi | Thời gian phản hồi trung vị mỗi yêu cầu (khung 6h–23h) giảm ≥ 40% so với nền đo từ lịch sử chat 4 tuần trước ngày 21; nhân viên gửi không sửa ≥ 70% phiếu và kiểm mẫu 50 phiếu mỗi tuần không sai trường bắt buộc; trên ≥ 500 yêu cầu thật, trước ngày 75 |
| 4 | Cho AI tự gửi câu hỏi lại khi thiếu trường bắt buộc và tin từ chối ngoài phạm vi (Mức 1), cho khách nhắn tin đặt vé | Khách bổ sung đủ thông tin sớm hơn, kể cả lúc nhân viên đang bận | Ta tin rằng để AI tự hỏi lại đúng các trường còn thiếu sẽ giúp khách có đủ thông tin đặt vé nhanh hơn mà không tăng khiếu nại, vì câu hỏi lại không hứa hẹn gì | ≥ 60% yêu cầu thiếu thông tin được khách bổ sung đủ trong 10 phút, khiếu nại < 1% số yêu cầu, trên ≥ 1.000 yêu cầu, trước ngày 150 |
| 5 | Xác minh nghĩa vụ pháp lý cho từng mức tự động, câu báo khách đang nói chuyện với AI, căn cứ xử lý tên và số điện thoại, cho nhà xe và khách | Được phép chạy với khách thật và được phép lên từng mức | Ta tin rằng xác minh nghĩa vụ và hoàn tất hồ sơ dữ liệu cá nhân trước khi chạy với khách thật sẽ giúp nhà xe dám bật trợ lý và không phải dừng giữa chừng vì thiếu căn cứ pháp lý | Trước ngày 21: bản xác minh nghĩa vụ theo từng mức và bản phân loại rủi ro có người phụ trách tuân thủ ký; căn cứ xử lý, quyền của khách, thời hạn lưu 90 ngày được ghi; 100% hội thoại có câu báo AI (kiểm trên nhật ký) |
| 6 | Nhật ký từng lượt AI, bảng giám sát hằng ngày, cài ca sai vào hàng chờ duyệt, cho đội sản phẩm và quản lý phòng vé nhà xe | Đo được cổng trên tin nhắn thật và phát hiện người duyệt bấm đồng ý mà không đọc | Ta tin rằng ghi nhật ký từng lượt và cài sẵn ca sai vào hàng chờ duyệt sẽ cho đội số liệu thật để xét cổng và bắt được thiên lệch tự động của người duyệt | ≥ 99% lượt AI có nhật ký đủ đầu vào, đầu ra, người duyệt, phần bị sửa, đã che tên và số điện thoại, chạy trước ngày 21; người duyệt bắt được ≥ 90% ca sai cài sẵn trong 4 tuần đầu |
| 7 | Phỏng vấn và chào bán thử gói tính theo yêu cầu đặt vé cho 10 nhà xe nhỏ và vừa | Biết nhà xe có trả tiền không, trả bao nhiêu (biến nguy hiểm nhất vì chưa có CS9) | Ta tin rằng nhà xe nhỏ thiếu người trực chat buổi tối sẽ sẵn lòng trả khoảng 1.200 đ cho mỗi yêu cầu đặt vé được xử lý | ≥ 3 trong 10 nhà xe ký thư đồng ý trả ≥ 1.000 đ mỗi yêu cầu sau giai đoạn thử, trước ngày 75 |
| 8 | AI tra lịch chạy, chỗ trống và tự giữ chỗ trong phần mềm bán vé (Mức 3), cho khách đặt vé | Khách đặt xong vé không cần nhân viên | Ta tin rằng nối AI với phần mềm bán vé của nhà xe sẽ cho khách giữ chỗ ngay trong hội thoại mà không tăng ca giữ chỗ sai | Chạy bóng ≥ 3.000 ca (AI đề xuất, nhân viên giữ chỗ thật rồi so): 0 ca AI đề xuất sai tuyến, ngày, số vé; sau đó ≥ 30% yêu cầu được giữ chỗ không cần người, trước ngày 330 |
| 9 | Trả lời câu hỏi chung (hành lý, điểm đón, chính sách đổi trả vé) cho khách nhắn tin | Giảm tin nhắn hỏi đáp chung nhân viên phải tự trả lời | Ta tin rằng trả lời tự động các câu hỏi chung theo tài liệu nhà xe cung cấp sẽ giảm tải tin nhắn cho nhân viên trực | ≥ 50% câu hỏi chung được trả lời đúng theo tài liệu, sai < 3%, trên ≥ 300 câu hỏi, trước ngày 120 |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

Mốc thang nhóm dùng: Độ phủ 5 = mọi yêu cầu đặt vé của nhà xe thử trong quý; Công sức 1 = vài ngày một người, 3 = khoảng 1 người-tháng, 5 = nhiều người-tháng. Tự tin 1 chỉ dùng khi có số đo hoặc lý do rất chắc. Bảng dưới là điểm nhóm chốt sau khi so hai bảng chấm của Huy và Chủ (xem mục so sánh cuối file).

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5 | 3 | 0,8 | 3 | 0,4 | 0,6 | 0,1 | 2,85 | 4 | Tự làm | Bộ đề là tài sản riêng (tin nhắn thật, luật đặt vé riêng), rủi ro bị nuốt 0,1. Công sức 3: 700 ca gán nhãn kép và tách tập giữ kín. Sẵn sàng dữ liệu 0,4 vì mới có 27 ca tự viết, chưa có quyền dùng tin thật. Phải xong trước cổng Mức 1 |
| 2 | 5 | 4 | 0,8 | 2 | 0,4 | 0,5 | 0,3 | 4,93 | 2 | Tự làm | Công sức 2: ngoài viết prompt còn phải chạy lại 500 ca giữ kín và kiểm regression từng nhóm. Tự tin 0,8 chứ không 1: v2 từng tăng điểm nhưng gây 4 ca regression. Sẵn sàng đánh giá 0,5 vì bộ đề hiện mới 27 ca |
| 3 | 4 | 4 | 0,8 | 3 | 0,3 | 0,5 | 0,4 | 2,39 | 6 | Tự làm | Hạng 6 nhưng bật sớm nhất (ngày 21): Mức 0 là nguồn duy nhất của tin nhắn thật cho việc 1 và số đo cho cổng Mức 1. Phải chạy trước cao điểm Tết (06/02/2027) để thu đủ mẫu |
| 4 | 3 | 3 | 0,5 | 2 | 0,3 | 0,4 | 0,4 | 1,22 | 7 | Tự làm | Để tầng Tiếp theo: chỉ làm khi qua cổng Mức 1. Tự tin 0,5 vì chưa đo tỷ lệ khách bổ sung thông tin. Rủi ro bị nuốt 0,4: luật hỏi lại gắn với 7 trường riêng của nhà xe |
| 5 | 5 | 2 | 0,8 | 1 | 0,8 | 0,7 | 0 | 7,00 | 1 | Tự làm | Hạn cứng: phải xong trước ngày 21, trước khi có khách thật. Tài liệu khóa học nêu nghĩa vụ báo người dùng đang tương tác với AI (Luật Trí tuệ nhân tạo, Điều 11) và phân loại rủi ro (Điều 9); người phụ trách tuân thủ xác minh cụ thể. Tự tin 0,8: nghĩa vụ là chắc, cách làm và thời gian hoàn tất thì chưa |
| 6 | 5 | 2 | 0,8 | 2 | 0,6 | 0,5 | 0,2 | 2,79 | 5 | Tự làm | Không có nhật ký thì không đo được cổng Mức 1 trên tin nhắn thật (NV0 dòng 6 là Chưa). Rủi ro bị nuốt 0,2: công cụ ghi log có thể mua một phần, nhưng chỉ số đặt vé phải tự định nghĩa |
| 7 | 3 | 5 | 0,5 | 1 | 0,2 | 0,3 | 0 | 4,69 | 3 | Tự làm | Kiểm chứng biến nguy hiểm nhất (giá nhà xe trả) vì chưa có CS9; gần như không phải xây. Độ phủ 3: kết quả quyết định có mở rộng tới mọi nhà xe sau này hay không. Tự tin 0,5 vì 1.200 đ mới là ước lượng, thư đồng ý chưa bằng hợp đồng |
| 8 | 4 | 5 | 0,5 | 5 | 0,1 | 0,1 | 0,3 | 0,94 | 8 | Chờ | Cần Mức 2 chạy đều và quyền truy cập phần mềm bán vé của nhà xe (sẵn sàng dữ liệu 0,1). Xem lại ngày 180 (12/06/2027) cùng quyết định lên Mức 2 |
| 9 | 3 | 2 | 0,5 | 2 | 0,3 | 0,2 | 0,9 | 0,52 | 9 | Mua | Rủi ro bị nuốt 0,9: hỏi đáp theo tài liệu là việc chung mà mô hình nền và tính năng trả lời tự động của nền tảng chat đã làm khá tốt; dùng tính năng có sẵn sau khi kiểm chất lượng trên 300 câu hỏi |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: việc 5 và prompt v3 (việc 2) cùng điểm cơ bản 8; việc 5 vượt lên nhờ hai hệ số AI: sẵn sàng trung bình 0,75 (danh mục dữ liệu đã biết: 7 trường, tên, số điện thoại) so với 0,45, và rủi ro bị nuốt 0 (không mô hình nào làm thay được nghĩa vụ pháp lý) so với 0,3. Vì vậy việc 5 còn 7,00, prompt v3 còn 4,93. Thứ hạng không quyết định thứ tự làm: việc 5, 6, 3 bật cùng ngày 21 vì là điều kiện của nhau; việc 2 giao ngày 75 vì cần bộ đề giữ kín của việc 1.

### So sánh hai bảng chấm (Huy và Chủ)

Chủ gửi bảng chấm riêng. Chủ ghi rõ bảng do Codex đề xuất **sau khi đã xem điểm của Huy**, Chủ xem lại và xác nhận, nên đây không phải bảng chấm mù. Các chỗ chênh chính và cách nhóm chốt (chênh nhỏ khác như việc 4, 6 lệch 1 bậc công sức hoặc 0,1 ở hệ số AI thì giữ bản của Huy vì không đổi thứ hạng):

| Việc | Yếu tố | Huy | Chủ | Nhóm chốt | Vì sao |
|---|---|---|---|---|---|
| 1 | Công sức | 2 | 3 | 3 | Theo Chủ: 700 ca gán nhãn kép và tách tập giữ kín là khoảng 1 người-tháng |
| 2 | Công sức | 1 | 2 | 2 | Theo Chủ: phải chạy lại 500 ca và kiểm regression từng nhóm, không chỉ viết prompt |
| 5 | Tự tin | 1 | 0,5 | 0,8 | Theo Chủ một phần: nghĩa vụ là chắc nhưng cách làm chưa chứng minh; không hạ xuống 0,5 vì việc này gần như chắc chắn phải làm |
| 7 | Độ phủ | 2 | 3 | 3 | Theo Chủ: kết quả quyết định mở rộng cho mọi nhà xe sau này |
| 2, 1 | Tự tin | 0,8 | 0,5 | 0,8 | Giữ: có số đo Day 21 (66,7% ca, 94,0% trường) và hướng sửa cụ thể; 0,5 dành cho ước lượng không có số |
| 5, 6 | Tác động | 2 | 4 | 2 | Giữ: hai việc là điều kiện cần, không tự đổi chỉ số Sao Bắc Đẩu; tầm quan trọng đã thể hiện bằng hạn ngày 21 và làm song song |
| 3 | Tác động, Sẵn sàng đánh giá | 4; 0,5 | 5; 0,3 | 4; 0,5 | Giữ: chưa có số đo thời gian phản hồi để chấm 5; bộ đề 27 ca và rubric Day 21 đã có nên sẵn sàng đánh giá ở mức vừa |
| 8 | Độ phủ | 4 | 3 | 4 | Giữ: chênh 1 bậc, không đổi thứ hạng (vẫn hạng 8) |

Kết quả: hạng 1–3 đổi từ (2, 5, 1) thành (5, 2, 7); việc 7 lên hạng 3 đúng như Chủ đề xuất. Cả ba vẫn chọn `Tự làm`.
