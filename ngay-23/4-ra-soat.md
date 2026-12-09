# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

Ngày 0 = 14/12/2026. Vai trò ghi theo chức danh, không ghi tên thật. Mọi tỷ lệ tính trên số yêu cầu đặt vé (một hội thoại), chỉ trong khung trực 6h–23h.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 (13/01/2027) | Sau 9 ngày chạy Mức 0: lượng yêu cầu thật mỗi nhà xe (giả định 60 mỗi ngày); phút duyệt thật mỗi phiếu (giả định 1 phút); nhân viên gửi không sửa ≥ 50% phiếu trên ≥ 500 yêu cầu đầu tiên; 0 lỗi nghiêm trọng lọt tới khách; ≥ 99% lượt có nhật ký; 100% hội thoại có câu báo AI; bộ đề đã ≥ 100 ca | Đạt: giữ Mức 0 qua cao điểm Tết, tiếp tục thu ca. Lượng yêu cầu dưới 30 mỗi nhà xe mỗi ngày: thêm nhà xe thử hoặc dời ngày xét cổng, vì ngày 75 không còn bảo đảm đủ 500 ca. Phút duyệt > 2 phút: tính lại bảng C và trần chi phí. Tỷ lệ không sửa < 50% ở nhà xe nào: tạm tắt gợi ý ở nhà xe đó, sửa prompt trước Tết. Có lỗi nghiêm trọng lọt tới khách: dừng Mức 0, điều tra | Trưởng nhóm sản phẩm |
| Ngày 60 (12/02/2027) | Kiểm tra sơ bộ, **không mở cổng**: prompt v3 trên các ca giữ kín đã có (≥ 300 ca) đạt ≥ 85% ca, 0 lỗi nghiêm trọng; nhân viên sửa < 15% phiếu trên ≥ 500 yêu cầu thật; người duyệt bắt ≥ 90% ca sai cài sẵn; chi phí vận hành đã dùng ≤ 60 triệu đ | Đạt: giữ lịch xét cổng đầy đủ ngày 75 (cần đủ 500 ca giữ kín, tin thật và chữ ký). Chưa đạt: báo lãnh đạo ngay hôm đó (không đợi ngày 75), giữ Mức 0, sửa prompt theo nhóm lỗi mới, dời xét cổng sang ngày 90. Người duyệt bắt < 90% ca sai: tăng luân phiên, giảm số phiếu mỗi người | Trưởng nhóm sản phẩm, quản lý phòng vé nhà xe thử |
| Ngày 90 (14/03/2027) | Nếu Mức 1 đã bật từ ngày 75: khiếu nại < 1% số yêu cầu, 0 tin AI tự gửi bịa giá hay nói đã đặt, đo từ ngày thực bật. Nếu chưa bật: xét lại cổng trên ≥ 500 ca giữ kín (ca đạt ≥ 85%, 0 lỗi nghiêm trọng). Cả hai nhánh: ≥ 3 trong 10 nhà xe ký đồng ý trả ≥ 1.000 đ; thời gian phản hồi trung vị giảm ≥ 40% so với nền; chi phí vận hành ≤ 84 triệu đ | Đã bật và đạt: mở Mức 1 cho các nhà xe đã ký, chuẩn bị Mức 2. Chưa bật, nay qua cổng: bật Mức 1. Chưa bật, vẫn ở vùng giữa (80–85%): cho thêm 30 ngày lần cuối trong trần chi phí. Dưới ngưỡng dừng: thu hẹp còn 4 trường bắt buộc hoặc dừng thử. Dưới 3 nhà xe ký: dừng mở rộng, thiết kế lại gói giá | Giám đốc sản phẩm (người duyệt ngân sách) |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Chạy lại toàn bộ bộ đề giữ kín (≥ 500 ca): tỷ lệ ca đạt không giảm quá 2 điểm %, 0 lỗi nghiêm trọng mới, không regression ở nhóm adversarial; tính lại chi phí mô hình mỗi yêu cầu; xong trong 1 tuần kể từ khi có mô hình mới | Đổi mô hình nếu đạt cả ba và chi phí không tăng. Mô hình đang dùng bị báo ngừng: hoàn tất chuyển đổi trước hạn ngừng ít nhất 30 ngày; nếu mô hình thay thế không đạt thì lùi một mức trong lúc sửa. Báo nhà xe khi hành vi đổi, theo dõi khiếu nại 2 tuần | Kỹ sư AI chạy bộ đề; trưởng nhóm sản phẩm quyết |
| Giá mô hình thay đổi | Tính lại chi phí mỗi việc và biên theo từng mức: biên Mức 2 phải ≥ 60% | Giá tăng làm biên Mức 2 < 60%: tăng giá chào nhà xe, hoặc giảm % duyệt Mức 2 xuống 15% nếu cổng an toàn cho phép. Giá giảm ≥ 30%: cân nhắc hạ giá chào để mở rộng nhanh hơn, không lên mức sớm hơn cổng | Trưởng nhóm sản phẩm |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | Chạy tính năng của đối thủ trên bộ đề giữ kín của mình: nếu field accuracy ≥ 90% và miễn phí thì rủi ro bị nuốt của việc 3, 4 tăng lên ≥ 0,7 | Chấm lại bảng ưu tiên. Phần trích trường chuyển sang Mua hoặc tích hợp; giữ phần khác biệt: luật đặt vé riêng của nhà xe, bộ đề tin nhắn thật, đội trực, nối phần mềm bán vé | Giám đốc sản phẩm |
| Quy định mới hoặc hạn tuân thủ | Tỷ lệ yêu cầu của quy định mới đã có bằng chứng (văn bản, nhật ký, câu báo AI): 100% trước hạn ít nhất 30 ngày | Ghi hạn tuân thủ thành mốc cứng ở tầng Bây giờ. Còn yêu cầu chưa đáp ứng khi chỉ còn 30 ngày: lùi về Mức 0 cho tới khi đủ | Người phụ trách tuân thủ đề xuất, giám đốc sản phẩm quyết |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

Huy và Chủ mỗi người viết 3 lý do. Nhóm gộp lý do "AI đoán sai ngày, giờ" của Huy với lý do "chất lượng ngoài thực tế thấp hơn bộ đề" của Chủ thành lý do 1, và lấy lý do "nhà xe không trả tiền" của Chủ làm lý do 2 vì chưa có CS9. Hai lý do không vào top 3 vẫn có biện pháp trong lộ trình: người duyệt bấm gửi mà không đọc (việc 6, cài ca sai) và tích hợp, quyền dữ liệu, nhân sự trực chưa sẵn sàng (việc 5 và dòng 6 tầng Bây giờ).

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | Chất lượng ngoài thực tế thấp hơn bộ đề: prompt được sửa trên chính các ca dùng để chấm, ca Tết và cách viết địa phương không có trong bộ đề; AI vẫn đoán ngày đã qua, mặc định "7h" là 7 giờ sáng, tự gán điểm đi (nhóm lỗi G1–G3 ở Day 21), khách bị ghi sai chuyến, nhà xe tắt trợ lý | Điều kiện dừng | Dòng 8, tầng Bây giờ: trên ≥ 500 ca giữ kín còn < 80% ca đạt hoặc ≥ 1 lỗi nghiêm trọng vào ngày 75 thì dừng lên Mức 1 và thu hẹp phạm vi; cổng dòng 5 chỉ tính ca giữ kín từ tin thật, không dùng khi sửa prompt |
| 2 | Nhà xe không trả tiền hoặc dùng không đều: thử miễn phí thấy tiện nhưng 1.000–1.200 đ mỗi yêu cầu không đáng với họ; lượng 60 yêu cầu mỗi nhà xe mỗi ngày không xảy ra | Việc tầng Bây giờ | Việc 7 (chào giá 10 nhà xe, cần ≥ 3 nhà xe ký thư đồng ý trước ngày 75), dòng 1 tầng Bây giờ; rà soát ngày 30 đo lượng yêu cầu thật mỗi nhà xe |
| 3 | Nền tảng chat hoặc phần mềm bán vé lớn ra trợ lý đặt vé miễn phí, nhà xe không cần trả tiền cho sản phẩm riêng | Rủi ro theo dõi | Mục A, dòng "Đối thủ hoặc nền tảng lớn ra tính năng tương tự": chạy tính năng đó trên bộ đề giữ kín, field accuracy ≥ 90% thì chấm lại và chuyển phần trích trường sang Mua; dòng 8 tầng Sau này |
