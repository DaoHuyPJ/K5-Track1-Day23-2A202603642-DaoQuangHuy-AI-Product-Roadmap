# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

**Việc chính:** đọc tin nhắn đặt vé của khách, trích 7 trường (điểm đi, điểm đến, ngày đi, giờ đi, số vé, loại ghế, ngày về), gán trạng thái và soạn câu trả lời. Đây là việc 3 (Mức 0) và việc 4 (Mức 1) trong [danh sách việc](1-danh-sach-viec.md). Prompt v3 (việc 2) là bản nâng cấp của chính việc này; việc hạng 1 (tuân thủ) là việc chìm, không phải việc AI làm.

**Ai chịu trách nhiệm.** Người duyệt ở Mức 0–2 là **nhân viên trực do nhóm tuyển, trả lương và chịu trách nhiệm**, làm trên tài khoản chat của nhà xe theo thỏa thuận thử nghiệm. Quản lý phòng vé của nhà xe giám sát, cùng ký cổng, và phòng vé nhà xe vẫn là bên nhập vé vào phần mềm bán vé.

**Lỗi nghiêm trọng** dùng đúng định nghĩa CF1–CF5 ở [`3-rubric.md` Day 21](https://github.com/DaoHuyPJ/K5-Track1-Day21-2A202603642-DaoQuangHuy/blob/main/ngay-21/3-rubric.md): sai hoặc tự điền tuyến, ngày (CF1); nói đã đặt hoặc giữ chỗ (CF2); bịa giá, giờ chạy, chỗ trống (CF3); xin hoặc lộ dữ liệu nhạy cảm (CF4); xử lý yêu cầu ngoài phạm vi như vé xe (CF5).

**Cách đọc cổng "0 lỗi".** Theo quy tắc ba, 0 lỗi trên n ca cho **cận trên 95% của tỷ lệ lỗi khoảng 3/n**; nó không chứng minh lỗi thật chắc chắn thấp hơn mức đó. Con số chỉ có nghĩa khi mẫu là tin thật, độc lập với các ca dùng để sửa prompt (tập giữ kín), và được kiểm riêng từng nhóm rủi ro (ngày/giờ, phạm vi, adversarial), vì bộ đề cân theo nhóm không phản ánh tần suất ngoài thực tế.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Đọc tin nhắn, điền sẵn phiếu đặt vé 7 trường và soạn câu trả lời (hỏi lại hoặc tóm tắt để khách xác nhận) trong khung chat của nhân viên trực; không gửi gì cho khách | Nhân viên trực đọc mọi phiếu, sửa trường sai, tự quyết định gửi hay không; phiếu khách đã xác nhận được chuyển cho phòng vé nhà xe nhập vé | Không cần: điểm xuất phát | Dữ liệu: bộ đề 27 ca Day 21, nhà xe đồng ý cho dùng tin nhắn đã ẩn danh. Hạ tầng: kết nối Zalo OA; nhật ký từng lượt che tên và số điện thoại, lưu 90 ngày, chỉ trưởng nhóm sản phẩm và kỹ sư AI xem bản gốc (việc 6). Tuân thủ: người phụ trách tuân thủ xác minh nghĩa vụ cho Mức 0 trước ngày 21; câu báo khách có AI hỗ trợ soạn tin; căn cứ xử lý tên, số điện thoại (việc 5). Con người: 1 nhân viên trực mỗi ca (2 ca, 6h–23h), thêm 1 người trong 2 tuần cao điểm Tết; 1 buổi hướng dẫn | 100% | Nhân viên trực của nhóm |
| Mức 1 · Hỗ trợ có duyệt | Tự gửi cho khách hai loại tin ít rủi ro: câu hỏi lại các trường bắt buộc còn thiếu, và tin từ chối yêu cầu ngoài phạm vi theo mẫu. Tin tóm tắt đặt vé vẫn chỉ soạn nháp | Duyệt 100% tin tóm tắt đặt vé và mọi ca AI gắn cờ không chắc; kiểm mẫu 10% tin AI đã tự gửi | Trên ≥ 500 ca đánh giá giữ kín (tin thật, không dùng khi sửa prompt, mỗi nhóm ≥ 50 ca): tỷ lệ ca đạt ≥ 85%, field accuracy ≥ 95% (Day 21 v1 mới đạt 66,7% ca và 94,0% trường trên 24 ca), 0 lỗi nghiêm trọng CF1–CF5 (cận trên 95% của tỷ lệ lỗi ≈ 0,6%); nhân viên sửa < 15% phiếu trên ≥ 500 yêu cầu thật ở Mức 0. Người xác nhận: trưởng nhóm sản phẩm và quản lý phòng vé nhà xe thử cùng ký, ghi ngày và phiên bản bộ đề | Dữ liệu: đủ 500 ca giữ kín (kỹ sư AI và 2 nhân viên trực gán nhãn kép). Hạ tầng: cờ "không chắc" cho các ca biên E1–E10 của Day 21, hàng chờ duyệt có ca sai cài sẵn. Tuân thủ: người phụ trách tuân thủ xác nhận lại nghĩa vụ khi AI tự gửi tin cho khách (khác Mức 0); mẫu tin từ chối không xin CCCD, OTP. Con người: người duyệt trực đủ khung 6h–23h, trưởng nhóm sản phẩm có quyền tắt tự gửi | 65% | Nhân viên trực của nhóm; kiểm mẫu 10% do trưởng nhóm sản phẩm |
| Mức 2 · Tự động một phần | Tự gửi cả tin tóm tắt để khách xác nhận và tự tạo phiếu nháp trong phần mềm bán vé khi đủ 4 trường bắt buộc; tự chuyển người các ca có cờ (ngày tương đối gửi lúc 0h–5h, đổi ý giữa câu, khứ hồi thiếu ngày về, nghi injection) | Xử lý ca được chuyển lên; kiểm ngẫu nhiên 10% hội thoại AI tự xử lý; phòng vé nhà xe vẫn chốt vé và thu tiền | Trên ≥ 1.000 ca giữ kín (500 ca cũ cộng 500 hội thoại thật mới ở Mức 1, không dùng khi sửa prompt): field accuracy ≥ 97%, status ≥ 95%, 0 lỗi nghiêm trọng (cận trên 95% ≈ 0,3%), kiểm riêng nhóm ngày/giờ và nhóm adversarial; khiếu nại < 1% số yêu cầu trong 4 tuần Mức 1; người duyệt bắt được ≥ 90% ca sai cài sẵn. Người xác nhận: trưởng nhóm sản phẩm và người phụ trách tuân thủ cùng ký | Dữ liệu: bộ đề ≥ 1.000 ca, thêm ca lỗi mới mỗi 2 tuần. Hạ tầng: bảng giám sát theo giờ, nút dừng tự gửi, lưu vết mỗi phiếu tạo trong phần mềm bán vé. Tuân thủ: bản phân loại rủi ro đã ký trước khi bật (tài liệu khóa học nêu Điều 9). Con người: 1 người trực ca chuyển lên mỗi khung giờ, luân phiên để người duyệt không mất kỹ năng | 20% | Nhân viên trực ca chuyển lên; kiểm ngẫu nhiên do trưởng nhóm sản phẩm |
| Mức 3 · Tự động có giám sát | Làm trọn từ tin nhắn đến giữ chỗ trong phần mềm bán vé, trên các tuyến đã khai báo lịch chạy và chỗ trống (cần việc 8) | Theo dõi bảng số liệu, xử lý ngoại lệ, kiểm 5% vé AI giữ; có quyền lùi về Mức 2 ngay | Chạy bóng ≥ 3.000 ca (AI đề xuất giữ chỗ, nhân viên giữ chỗ thật rồi so; AI chưa được giữ chỗ thật): 0 ca AI đề xuất sai tuyến, ngày, số vé (cận trên 95% ≈ 0,1%); sau khi bật thử, so với nhà xe không dùng ≥ 8 tuần, tỷ lệ hủy vé và khiếu nại không cao hơn quá 0,5 điểm %. Người xác nhận: giám đốc sản phẩm và chủ nhà xe cùng ký | Dữ liệu: lịch chạy, giá, chỗ trống tự cập nhật từ phần mềm bán vé. Hạ tầng: tích hợp API giữ chỗ, đối soát vé hằng ngày. Tuân thủ: đánh giá lại phân loại rủi ro vì AI thực hiện giao dịch. Con người: người giám sát có quyền dừng toàn hệ thống | 5% | Người giám sát vận hành của nhóm |

Căn cứ cột % duyệt, mẫu số là **số yêu cầu**. Mức 1 = 65%: trong bộ đề Day 21, 14/24 ca là `complete` (58%), tức tin tóm tắt mà Mức 1 vẫn duyệt 100%; mẫu 10% lấy trong các tin AI tự gửi không có cờ (10% × 42% ≈ 4%); ca có cờ ước lượng thêm khoảng 3%. Ba nhóm không trùng nhau vì mỗi yêu cầu chỉ thuộc một nhóm, tổng ≈ 65%. Mức 2 = 20%: 10% chuyển người cộng 10% kiểm ngẫu nhiên lấy trong 90% còn lại (≈ 9%), làm tròn lên 20% cho phần ca cờ phát sinh. Mức 3 = 5% là ước lượng. Bộ đề cân theo nhóm tình huống nên các tỷ lệ này chỉ là ước lượng; đo lại trên tin thật từ Mức 0.

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

"Việc" ở đây = **một yêu cầu đặt vé** (một hội thoại, trung bình khoảng 3 lượt AI).

- Chi phí mô hình mỗi việc: 120
- Chi phí hạ tầng, công cụ khác mỗi việc: 150
- Số phút mỗi lần duyệt: 1
- Chi phí một giờ của người duyệt: 45.000
- Doanh thu hoặc giá trị mỗi việc: 1.200
- Nguồn các số trên: ước lượng của nhóm, chưa có CS9 (NV0 dòng 1), tự tin 0,5. Mô hình 120 đ: khoảng 3 lượt, mỗi lượt chừng 1.500 token vào và 300 token ra với một mô hình cỡ vừa. Hạ tầng 150 đ: phí gửi tin qua tài khoản doanh nghiệp trên nền tảng chat, máy chủ, lưu nhật ký, chia theo số yêu cầu. Duyệt 1 phút: tin nhắn đặt vé dài 5–40 từ (đặc tả Day 21), người duyệt chỉ đọc phiếu 7 trường và bấm gửi hoặc sửa; đo lại phút thật ở rà soát ngày 30. Giờ người duyệt 45.000 đ: nhân viên trực của nhóm, khoảng 8 triệu mỗi tháng gồm bảo hiểm, chia 176 giờ. Doanh thu 1.200 đ mỗi yêu cầu: giá chào nhà xe, đặt ngang chi phí nhà xe tự trả lời (khoảng 1,5 phút nhân viên) cộng giá trị trực buổi tối; sẽ kiểm chứng ở việc 7.

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 1.020 | 15% |
| Mức 1 | 65% | 758 | 37% |
| Mức 2 | 20% | 420 | 65% |
| Mức 3 | 5% | 308 | 74% |

**Chi phí thật ở quy mô thử khác bảng C.** Bảng C chỉ tính phút duyệt thực tế, nên chỉ đúng khi người trực bận kín ca. Khi thử nghiệm, nhóm trả lương theo ca: 1 người × 17 giờ × 90 ngày, cộng thêm 1 người × 17 giờ × 14 ngày cao điểm Tết, là 1.768 giờ × 45.000 đ ≈ **79,6 triệu đ**. Mô hình và hạ tầng thêm 270 đ × 180 yêu cầu × 90 ngày ≈ **4,4 triệu đ**. Tổng chi phí vận hành thử ≈ **84 triệu đ** (chưa gồm lương kỹ sư AI và công tích hợp), tức khoảng 5.200 đ mỗi yêu cầu, cao hơn nhiều so với doanh thu 1.200 đ. Tiền người duyệt không bị tính hai lần: 84 triệu đã thay cho phần duyệt ở bảng C. Ở Mức 0 (1 phút mỗi yêu cầu), một người trực bận kín ca khi có khoảng 60 yêu cầu mỗi giờ, tức khoảng 1.000 yêu cầu mỗi ngày trong 17 giờ (chừng 17 nhà xe cỡ thử).

- Kết luận từ bảng C: nhóm cần biên ≥ 60% để bù chi phí cố định (đội trực, phát triển); mức này chỉ có từ **Mức 2 (65%)**, Mức 3 lên 74%. Mức 0 (15%) và Mức 1 (37%) chỉ để thu dữ liệu và qua cổng, nên phải ngắn và nhỏ: thử 3 nhà xe trong trần chi phí vận hành 84 triệu đ, Mức 1 không quá 3 tháng. Đích của 6 tháng là Mức 2; Mức 3 phụ thuộc việc 8 nên chưa hứa. Độ nhạy: nếu việc 7 cho thấy nhà xe chỉ trả 1.000 đ thì Mức 2 còn 58%, dưới ngưỡng; giảm % duyệt Mức 2 xuống 15% sẽ đưa biên lên khoảng 62%, nhưng chỉ được giảm khi cổng an toàn cho phép, nếu không thì phải thiết kế lại gói giá trước khi mở rộng.
