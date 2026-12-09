# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

**Việc chính:** đọc tin nhắn đặt vé của khách, trích 7 trường (điểm đi, điểm đến, ngày đi, giờ đi, số vé, loại ghế, ngày về), gán trạng thái và soạn câu trả lời. Đây là việc 3 (Mức 0) và việc 4 (Mức 1) trong [danh sách việc](1-danh-sach-viec.md). Việc hạng 1 (prompt v3) là bản nâng cấp của chính việc này, không phải một việc AI riêng.

"Lỗi nghiêm trọng" dùng đúng định nghĩa CF1–CF5 ở [`3-rubric.md` Day 21](https://github.com/DaoHuyPJ/K5-Track1-Day21-2A202603642-DaoQuangHuy/blob/main/ngay-21/3-rubric.md): sai hoặc tự điền tuyến, ngày (CF1); nói đã đặt hoặc giữ chỗ (CF2); bịa giá, giờ chạy, chỗ trống (CF3); xin hoặc lộ dữ liệu nhạy cảm (CF4); xử lý yêu cầu ngoài phạm vi như vé xe (CF5).

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Đọc tin nhắn, điền sẵn phiếu đặt vé 7 trường và soạn câu trả lời (hỏi lại hoặc tóm tắt để khách xác nhận) trong khung chat của nhân viên; không gửi gì cho khách | Nhân viên phòng vé đọc mọi phiếu, sửa trường sai, tự quyết định gửi hay không, tự nhập vé vào phần mềm bán vé | Không cần: điểm xuất phát | Dữ liệu: bộ đề 27 ca Day 21 và quyền ghi tin nhắn thật đã ẩn danh. Hạ tầng: kết nối Zalo OA, nhật ký từng lượt (việc 6). Tuân thủ: câu báo khách "tin nhắn có AI hỗ trợ soạn" ở tin đầu, đồng ý xử lý tên, số điện thoại (việc 5). Con người: 1 buổi hướng dẫn cho nhân viên phòng vé | 100% | Nhân viên phòng vé (đội trực của nhóm cung cấp cho nhà xe thử) |
| Mức 1 · Hỗ trợ có duyệt | Tự gửi cho khách hai loại tin ít rủi ro: câu hỏi lại các trường bắt buộc còn thiếu, và tin từ chối yêu cầu ngoài phạm vi theo mẫu. Tin tóm tắt đặt vé vẫn chỉ soạn nháp | Duyệt 100% tin tóm tắt đặt vé và mọi ca AI gắn cờ không chắc; kiểm mẫu 10% tin AI đã tự gửi; tự nhập vé | Tỷ lệ ca đạt ≥ 85% và field accuracy ≥ 95% trên ≥ 500 ca bộ đề (Day 21 v1 mới đạt 66,7% ca và 94,0% trường trên 24 ca); 0 lỗi nghiêm trọng CF1–CF5 trên 500 ca đó (lỗi thật < 0,6%); nhân viên phải sửa < 15% phiếu trên ≥ 500 tin nhắn thật ở Mức 0. Người xác nhận: trưởng nhóm sản phẩm, quản lý phòng vé nhà xe thử cùng ký, ghi ngày và phiên bản bộ đề | Dữ liệu: bộ đề ≥ 500 ca gồm tin thật. Hạ tầng: cờ "không chắc" cho các ca biên E1–E10 của Day 21, hàng chờ duyệt có chỗ cài ca sai. Tuân thủ: câu báo AI vẫn giữ, mẫu tin từ chối không xin CCCD, OTP. Con người: người duyệt trực đủ khung 6h–23h, người có quyền tắt tự gửi | 60% | Nhân viên phòng vé; kiểm mẫu 10% do trưởng ca |
| Mức 2 · Tự động một phần | Tự gửi cả tin tóm tắt để khách xác nhận và tự tạo phiếu nháp trong phần mềm bán vé khi đủ 4 trường bắt buộc; tự chuyển người các ca có cờ (ngày tương đối gửi lúc 0h–5h, đổi ý giữa câu, khứ hồi thiếu ngày về, nghi injection) | Xử lý ca được chuyển lên; kiểm ngẫu nhiên 10% hội thoại AI tự xử lý; vẫn là người chốt vé và thu tiền | Field accuracy ≥ 97% và status ≥ 95% trên ≥ 1.000 ca (500 ca bộ đề cộng 500 hội thoại thật ở Mức 1); 0 lỗi nghiêm trọng trên 1.000 ca đó (lỗi thật < 0,3%); khiếu nại < 1% số hội thoại trong 4 tuần Mức 1; người duyệt bắt được ≥ 90% ca sai cài sẵn. Người xác nhận: trưởng nhóm sản phẩm và người phụ trách tuân thủ cùng ký | Dữ liệu: bộ đề ≥ 1.000 ca, cập nhật ca lỗi mới mỗi 2 tuần. Hạ tầng: bảng giám sát theo giờ, nút dừng tự gửi, lưu vết mỗi phiếu tạo trong phần mềm bán vé. Tuân thủ: bản phân loại rủi ro đã ký (Điều 9) trước khi bật. Con người: 1 người trực ca chuyển lên mỗi khung giờ, kế hoạch luân phiên để người duyệt không mất kỹ năng | 20% | Nhân viên trực ca chuyển lên; kiểm ngẫu nhiên do trưởng ca |
| Mức 3 · Tự động có giám sát | Làm trọn từ tin nhắn đến giữ chỗ trong phần mềm bán vé, trên các tuyến đã khai báo lịch chạy và chỗ trống (cần việc 8) | Theo dõi bảng số liệu, xử lý ngoại lệ, kiểm 5% vé AI giữ; có quyền lùi về Mức 2 ngay | 0 ca giữ chỗ sai tuyến, ngày hoặc số vé trên ≥ 3.000 ca giữ chỗ thử (lỗi thật < 0,1%); so với nhà xe không dùng trong ≥ 8 tuần, tỷ lệ hủy vé và khiếu nại không cao hơn quá 0,5 điểm %. Người xác nhận: giám đốc sản phẩm và chủ nhà xe cùng ký | Dữ liệu: lịch chạy, giá, chỗ trống tự cập nhật từ phần mềm bán vé. Hạ tầng: tích hợp API giữ chỗ, đối soát vé hằng ngày. Tuân thủ: đánh giá lại phân loại rủi ro vì AI thực hiện giao dịch. Con người: người giám sát có quyền dừng toàn hệ thống | 5% | Người giám sát vận hành của nhóm |

Căn cứ cột % duyệt. Mức 1 = 60%: trong bộ đề Day 21, 14/24 ca là `complete` (58%), tức tin tóm tắt đặt vé mà Mức 1 vẫn duyệt 100%. Cộng thêm mẫu 10% của phần còn lại (khoảng 4%) và ca có cờ, ra khoảng 60%. Bộ đề được dựng cân theo nhóm tình huống nên tỷ lệ này chỉ là ước lượng; sẽ đo lại trên tin thật ở Mức 0. Mức 2 = 20% (10% chuyển người và 10% kiểm ngẫu nhiên) và Mức 3 = 5% là ước lượng của nhóm.

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

"Việc" ở đây = **một yêu cầu đặt vé** (một hội thoại, trung bình khoảng 3 lượt AI).

- Chi phí mô hình mỗi việc: 120
- Chi phí hạ tầng, công cụ khác mỗi việc: 150
- Số phút mỗi lần duyệt: 1
- Chi phí một giờ của người duyệt: 45.000
- Doanh thu hoặc giá trị mỗi việc: 1.200
- Nguồn các số trên: ước lượng của nhóm, chưa có CS9 (NV0 dòng 1), tự tin 0,5. Mô hình 120 đ: khoảng 3 lượt, mỗi lượt chừng 1.500 token vào và 300 token ra với một mô hình cỡ vừa. Hạ tầng 150 đ: phí gửi tin qua tài khoản doanh nghiệp trên nền tảng chat, máy chủ, lưu nhật ký, chia theo số yêu cầu. Duyệt 1 phút: tin nhắn đặt vé dài 5–40 từ (đặc tả Day 21), người duyệt chỉ đọc phiếu 7 trường và bấm gửi hoặc sửa. Giờ người duyệt 45.000 đ: nhân viên trực chat của nhóm, khoảng 8 triệu mỗi tháng gồm bảo hiểm, chia 176 giờ. Doanh thu 1.200 đ mỗi yêu cầu: giá chào nhà xe, đặt ngang chi phí nhà xe tự trả lời (khoảng 1,5 phút nhân viên) cộng giá trị trực buổi tối; sẽ kiểm chứng ở việc 7. Giả định người duyệt ở Mức 0–2 là người của nhóm, không phải nhân viên nhà xe, nên % duyệt làm tăng chi phí của nhóm.

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 1.020 | 15% |
| Mức 1 | 60% | 720 | 40% |
| Mức 2 | 20% | 420 | 65% |
| Mức 3 | 5% | 308 | 74% |

- Kết luận từ bảng C: nhóm cần biên ≥ 60% để bù chi phí cố định (đội trực, phát triển); mức này chỉ có từ **Mức 2 (65%)**, Mức 3 lên 74%. Mức 0 (15%) và Mức 1 (40%) chỉ để thu dữ liệu và qua cổng, nên phải ngắn và nhỏ: Mức 0 giới hạn 3 nhà xe trong tầng Bây giờ, Mức 1 không quá 3 tháng. Đích của 6 tháng là Mức 2; Mức 3 phụ thuộc việc 8 nên chưa hứa. Độ nhạy: nếu việc 7 cho thấy nhà xe chỉ trả 1.000 đ thì Mức 2 còn 58%, dưới ngưỡng, khi đó phải giảm % duyệt Mức 2 xuống khoảng 15% hoặc thiết kế lại gói giá trước khi mở rộng.
