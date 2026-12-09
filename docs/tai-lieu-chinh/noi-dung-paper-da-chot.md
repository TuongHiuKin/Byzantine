# Nội dung đã chốt cho paper (đợt nộp 12/2026)

*Cập nhật 09/12/2026 · Bài nộp hội nghị SRC FU HCM qua CMT, hạn 12/12/2026*

!!! info "Bài nộp dùng dữ liệu nào"
    Bài full paper dùng **kết quả đã chạy xong trên dữ liệu đo thật PeMS San Diego 2019** (LargeST). Tập test được khoá ngày 02/12 và 08/12/2026, chỉ chấm một lần.
    Nhóm **không dùng dữ liệu giả lập** (chuỗi sin + nhiễu của bản ByzCity cũ) và **không dùng đợt chạy toàn LargeST đang diễn ra** cho bài nộp này. Đợt chạy đó là bước tiếp theo, theo [kịch bản thí nghiệm 09/12](kich-ban-thi-nghiem-09-12.md).

Trang này tóm tắt những gì đã chốt trong bài để thầy kiểm tra. File bài (LaTeX/PDF) không đưa lên trang công khai trước hạn nộp, vì bài sẽ được kiểm tra Turnitin. Số liệu chi tiết theo từng ô nằm ở trang [Hướng C – kết quả test](../huong_C/index.md).

## 1. Tên bài và câu hỏi chính

**What Does Byzantine Robustness Cost? Federated Traffic Forecasting on Real PeMS Data Against a Local-Only Baseline**

Bộ gộp chống Byzantine thường được đánh giá bằng cách so với FedAvg bị tấn công. Cách so đó ngầm giả định rằng học liên kết (FL) đáng để bảo vệ. Bài kiểm tra giả định này: **so với việc mỗi client tự học (Local-only), FL có bộ gộp bền phải trả giá bao nhiêu?**

| Câu hỏi | Nội dung | Trong bài |
|---|---|---|
| RQ1 | Tấn công làm sai số dự báo tăng bao nhiêu | Có |
| RQ2 | Bộ gộp bền gỡ lại được bao nhiêu, tốn thêm bao nhiêu thời gian | Có |
| RQ3 | Tác động vật lý lên hàng đợi, thời gian đi lại | Không. Cần mô phỏng vòng kín, để hướng sau |
| RQ4 | Kết quả đổi thế nào theo tỉ lệ client độc hại và cường độ tấn công | Có |

## 2. Dữ liệu và client

| Hạng mục | Đã chốt |
|---|---|
| Nguồn | LargeST (NeurIPS 2023), tập San Diego, lưu lượng cảm biến vòng PeMS |
| Phạm vi | Năm 2019, 716 cảm biến, gộp 5 phút thành 15 phút (35.040 bước), giữ nguyên giá trị khuyết |
| Chia tập | Theo thời gian 6:2:2 (train, validation, test). Chuẩn hoá chỉ dùng số liệu của train |
| Client | 22 client theo tuyến đường và hướng (ví dụ I15 hướng Bắc), mỗi client 10–95 cảm biến |
| Loại khỏi chỉ số | Cảm biến báo gần 0 ở hơn 95 % số bước train |

## 3. Mô hình, bộ gộp và tấn công

- **Mô hình:** MLP 12–64–64–12 (5.772 tham số), 120 vòng, mỗi vòng 3 epoch cục bộ × 32 bước Adam.
- **Mốc so sánh:** Local-only (mốc chính) và Centralized.
- **Bộ gộp:** FedAvg, Median theo toạ độ, Trimmed mean (β = 0,2), Krum, Centered clipping.
- **Tấn công (4 loại):** Sign-flip, ALIE, Model scaling (đầu độc mô hình) và nhân k số đo cảm biến (đầu độc dữ liệu), ở 10 %, 20 %, 30 % client độc hại.
- **Cường độ:** hiệu chỉnh trên validation để MAE của chính client độc hại tăng 50 % (λ = 0,828; γ = 3,60; k = 2,542; ALIE z = 1). Quét mạnh ở 20 % độc hại: λ = 4, 16; z = 3, 6; k = 6, 15; γ = 10, 50.

## 4. Quy tắc khoá và thống kê

- Mọi quyết định thiết kế làm trên tập validation.
- **02/12/2026:** khoá tiêu chí, tham số Sign-flip, ALIE, nhân k và mã SHA-256 của script huấn luyện, quét, phân tích; sau đó chấm test một lần (30 run mốc, 500 run ma trận, 310 run quét).
- **08/12/2026:** Model scaling được thêm cho đủ bộ tấn công, hiệu chỉnh theo cùng quy tắc, khoá riêng bằng file khoá thứ hai rồi chấm 250 run test một lần. Bài báo cáo phần này tách riêng.
- 10 seed, ghép cặp theo seed. Wilcoxon hai phía + hiệu chỉnh Holm; TOST với biên ±10 % để kiểm tra tương đương với Local-only.
- Mọi con số trong bài do một script sinh ra từ file kết quả; script đó kiểm tra lại mã băm của cả hai file khoá.

## 5. Kết quả chính

| Kết quả | Số liệu (tập test, 10 seed) |
|---|---|
| FedAvg sạch so với Local-only | MAE 42,38 so với 37,22, **kém 13,9 %**, kém ở 10/10 seed (p = 0,002) và 22/22 client |
| Centralized so với Local-only | Kém 9,2 % ở 10/10 seed: khác biệt đến từ dữ liệu giữa các tuyến, không phải do FedAvg |
| Bộ gộp bền khi không tấn công | Kém Local-only 15,7–21,6 % |
| Mọi ô tấn công hợp lệ | **71/71 ô kém Local-only** (47 ô khoá 02/12 + 24 ô model scaling), ít nhất 13,5 %, không ô nào tương đương |
| Tấn công ở mức hiệu chỉnh | Bộ gộp bền không hơn FedAvg với Sign-flip, ALIE, Model scaling; riêng nhân k thì Median và Trimmed mean hơn FedAvg |
| Tấn công mạnh | FedAvg phân kỳ (ví dụ λ = 16: 10/10 seed; γ = 50: 10/10 seed). Bộ gộp bền giữ MAE 42,4–50,2, tức kém Local-only 13,8–34,8 %, và hơn FedAvg có ý nghĩa ở 22/24 ô quét và cả 8 ô model scaling mạnh |
| Chi phí tính toán | 35,9–36,2 giây mỗi run cho mọi bộ gộp, không khác biệt đáng kể |

**Kết luận của bài:** so với FedAvg, bộ gộp bền có giá trị khi tấn công mạnh. So với Local-only thì không: không bộ gộp nào, dưới bất kỳ điều kiện nào đã thử (kể cả không tấn công), bằng được việc mỗi client tự học. Bài đề xuất các benchmark về độ bền cho dự báo lưu lượng phải báo cáo kèm mốc Local-only.

## 6. Giới hạn và bước tiếp theo

- Một vùng (San Diego), một năm (2019), một mô hình (MLP). Client có nhiều cảm biến và đủ một năm dữ liệu, điều này có lợi cho Local-only.
- 10 seed chỉ cho p nhỏ nhất là 0,002, đủ cho các hiệu ứng 10/10 seed nhưng không đủ để xếp hạng các bộ gộp bền với nhau.
- Chưa có RQ3 (tác động vật lý), chưa có mô hình đồ thị (STGCN).
- **Bước tiếp theo:** chạy cùng lưới thí nghiệm trên toàn LargeST (4 vùng × 5 năm) theo [kịch bản 09/12](kich-ban-thi-nghiem-09-12.md), để kiểm tra kết luận khi đổi quy mô và đổi năm.
