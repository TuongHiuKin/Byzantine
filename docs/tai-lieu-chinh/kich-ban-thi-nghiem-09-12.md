# Kịch bản thí nghiệm: Byzantine FL cho dự báo lưu lượng trên LargeST

*Cập nhật ngày 09/12/2026 · [tải bản Word](kich-ban-thi-nghiem-09-12.docx)*

!!! note "Đây là kịch bản cho bước tiếp theo, không phải dữ liệu của bài nộp 12/2026"
    Bài full paper nộp đợt này dùng kết quả đã chạy xong trên PeMS San Diego 2019, xem [Nội dung đã chốt cho paper](noi-dung-paper-da-chot.md). Đợt chạy toàn LargeST theo kịch bản dưới đây đang diễn ra, dự kiến có kết quả tối 10/12/2026; trang kết quả sẽ được thêm khi xong.

## 1. Mục tiêu

Trên SD 2019, nhóm đã thấy FedAvg sạch kém Local-only 13,9 % MAE ([xem chứng minh](../huong_C/index.md#chung-minh-claim)), kém ở 10/10 seed và ở 22/22 client. Vì vậy câu hỏi chính được đổi thành: **phòng thủ Byzantine phải trả giá bao nhiêu so với việc mỗi client tự học (Local-only)?**

Đợt chạy này lặp lại **đúng** lưới thí nghiệm đã khoá cho SD 2019 trên toàn bộ LargeST. Mục đích là kiểm tra kết luận trên có còn đúng khi:

- đổi quy mô, từ 22 lên 122 client;
- đổi năm, từ 2017 đến 2021 (có cả giai đoạn COVID 2020).

## 2. Dữ liệu

| Hạng mục | Giá trị |
|---|---|
| Nguồn | LargeST (NeurIPS 2023), lưu lượng cảm biến vòng PeMS California |
| Vùng | SD (716 cảm biến, 22 client), GBA (2.352 cảm biến, 31 client), GLA (3.834 cảm biến, 54 client), CA (8.600 cảm biến, 122 client) |
| Năm | 2017, 2018, 2019, 2020, 2021 |
| Số cặp vùng–năm | 4 × 5 = **20** |
| Bước thời gian | Gộp 5 phút thành 15 phút, giữ nguyên giá trị khuyết thiếu |
| Chia tập | Theo thời gian 6:2:2 (train, validation, test). Chuẩn hoá chỉ dùng số liệu của train |
| Cửa sổ | 12 bước vào (3 giờ), dự báo 12 bước tiếp theo |
| Chia client | Theo tuyến đường và hướng (Fwy + Direction). Nhóm dưới 10 cảm biến được gộp vào nhóm gần nhất |
| Loại khỏi chỉ số | Cảm biến báo gần 0 ở hơn 95 % số bước của tập train |

## 3. Mô hình và huấn luyện

- Mô hình MLP 12–64–64–12 (ReLU, 5.772 tham số), dùng chung cho từng cảm biến.
- 120 vòng FL. Mỗi vòng, mỗi client chạy 3 epoch cục bộ, mỗi epoch 32 bước Adam (batch 256, learning rate 10⁻³, loss là MAE có mặt nạ).
- Batch huấn luyện chỉ phụ thuộc vào (seed, vòng), nên mọi phương pháp thấy cùng dữ liệu trong cùng một seed. Nhờ vậy các phép so sánh được ghép cặp theo seed.

## 4. Mốc so sánh

| Mốc | Mô tả |
|---|---|
| **Local-only** (mốc chính) | Mỗi client tự huấn luyện mô hình riêng, cùng số bước, không chia sẻ |
| Centralized | Một mô hình học trên dữ liệu gộp của mọi client |
| FedAvg | Trọng số theo số cảm biến. Client độc hại vẫn giữ trọng số |

## 5. Phòng thủ (bộ gộp)

| Bộ gộp | Tham số |
|---|---|
| FedAvg | Không phòng thủ |
| Median theo toạ độ | — |
| Trimmed mean | β = 0,2 |
| Krum | Biết đúng số client độc hại f |
| Centered clipping | Tâm là kết quả gộp vòng trước, bán kính là trung vị khoảng cách, 3 vòng lặp |

**Ô không hợp lệ:** Krum bị bỏ qua khi n < 2f + 3. Trimmed mean khi f > ⌊0,2n⌋ (tức ở mức 30 % độc hại) được ghi là "gãy theo thiết kế" và không trình bày như một phát hiện.

## 6. Tấn công

Một tập client độc hại cố định trong suốt lần chạy, chọn ngẫu nhiên theo seed. Tập 10 % nằm trong tập 20 %, tập 20 % nằm trong tập 30 %. Mọi bộ gộp trong cùng seed gặp cùng một tập client độc hại.

| Tấn công | Loại | Cách làm |
|---|---|---|
| Sign-flip | Đầu độc mô hình | Client độc hại gửi −λ·Δ |
| ALIE | Đầu độc mô hình | Client độc hại gửi μ − z·σ, tính theo từng toạ độ từ cập nhật của các client trung thực |
| Nhân k (data scaling) | Đầu độc dữ liệu | Client độc hại nhân số đo cảm biến (cả đầu vào và nhãn) với k trước khi huấn luyện |

## 7. Cường độ tấn công

**Mức hiệu chỉnh (ma trận chính).** Hiệu chỉnh trên tập validation sao cho khi bị tấn công, MAE trên dữ liệu của chính client độc hại tăng **+50 %** (sai số cho phép ±0,1). Với SD 2019: λ = 0,828, k = 2,542, ALIE dùng z = 1 (không hiệu chỉnh). **Với mỗi cặp vùng–năm khác, λ và k được hiệu chỉnh lại theo đúng quy tắc +50 % này.**

**Tỉ lệ client độc hại:** 10 %, 20 %, 30 % (f = tỉ lệ × n, làm tròn).

**Quét cường độ mạnh** (ở 20 % độc hại), để xem từ mức nào bộ gộp bền bắt đầu thắng FedAvg:

| Tấn công | Mức quét |
|---|---|
| Sign-flip | λ = 4 và 16 |
| ALIE | z = 3 và 6 |
| Nhân k | k = 6 và 15 |

## 8. Số seed và số run

10 seed (0–9), 120 vòng mỗi run. Mỗi seed có 84 run, chấm trên tập test.

| Khối | Nội dung | Run mỗi seed | Run mỗi cặp vùng–năm (10 seed) |
|---|---|---|---|
| Cổng | Local-only, Centralized, FedAvg sạch | 3 | 30 |
| Ma trận chính | 5 bộ gộp × (sạch + 3 tấn công × 3 tỉ lệ) | 50 | 500 |
| Quét cường độ | 5 bộ gộp × 3 tấn công × 2 mức, cộng Local-only làm mốc | 31 | 310 |
| **Cộng** | | **84** | **840** |

**Tổng cộng: 20 cặp vùng–năm × 840 = 16.800 run.**

Chạy song song trên 5 máy. Mỗi cặp vùng–năm chạy trọn trên một máy, để mọi phép so ghép cặp theo seed nằm trên cùng một máy. Dự kiến có đủ kết quả vào khoảng chiều tối 10/12/2026.

## 9. Chỉ số đo và thống kê

| Nhóm | Chỉ số |
|---|---|
| Chỉ số chính | **Cái giá so với Local-only** = (MAE bộ gộp − MAE Local-only) / MAE Local-only × 100 %, ghép cặp theo seed |
| Độ chính xác | MAE (xe/15 phút), RMSE, lưu lượng trung bình (để phát hiện mô hình dự báo gần 0) |
| Mức client | MAE của client tệ nhất, MAE phân vị 90 % theo client, MAE từng client |
| Phát hiện | FPR (loại nhầm client trung thực), FNR (bỏ lọt client độc hại) |
| Ổn định | Số seed bị phân kỳ (MAE > 100 hoặc không hữu hạn) |
| Chi phí | Thời gian mỗi run |

**Kiểm định:**
- Wilcoxon hai phía ghép cặp trên 10 seed. Hiệu chỉnh Holm trong từng ô (5 bộ gộp, m = 5). Với quét cường độ: mỗi bộ gộp bền so với FedAvg (m = 4).
- Tương đương với Local-only: TOST, biên ±10 % MAE Local-only.
- Với 10 cặp, p hai phía nhỏ nhất là 0,002.

## 10. Quy tắc khoá kết quả

- File `KHOA.json` (khoá lúc 01:30 ngày 02/12/2026) ghi tiêu chí, tham số tấn công và mã SHA-256 của script huấn luyện, quét và phân tích. Đợt chạy toàn LargeST dùng đúng tiêu chí, lưới và quy tắc hiệu chỉnh này, không sửa script. Ngày chạy sẽ được ghi rõ trong bài.
- Mọi quyết định thiết kế làm trên tập validation. Tập test chỉ chấm một lần.
- SD 2019 được chạy lại bằng bản song song (1 luồng mỗi run). Số mới có thể lệch rất nhỏ so với bản cũ chạy 6 luồng. Bài sẽ dùng thống nhất bộ số mới.

## 11. Ngoài đợt chạy này

- **Tấn công model scaling** (γ = 3,60 hiệu chỉnh; quét γ = 10 và 50) đã chạy trên SD 2019 với file khoá thứ hai ngày 08/12/2026, báo cáo riêng trong bài. Tấn công này **không** nằm trong đợt chạy 20 cặp vùng–năm.
- Tác động vật lý (hàng đợi, thời gian đi lại) cần mô phỏng vòng kín, để cho nghiên cứu sau.

## 12. Khác gì so với đề xuất v2 đã gửi thầy (10/11/2026)

Bản đề xuất v2: [Đề xuất GAP-1 (v2, 10/11)](de-xuat-gap1-v2.md).

| Hạng mục | Đề xuất v2 (10/11) | Kịch bản hiện tại (09/12) |
|---|---|---|
| Câu hỏi chính | Bộ gộp nào chống được tấn công nào, cái giá phòng thủ so với FedAvg | Phòng thủ phải trả giá bao nhiêu **so với Local-only** (vì cổng "FedAvg tốt hơn Local-only" đã không đạt trên SD 2019) |
| Dữ liệu | SD 2019, thêm kịch bản trôi train 2019 / test 2020. GBA, CA để mở rộng sau | **4 vùng × 5 năm (20 cặp)**, mỗi cặp train và test trong cùng năm |
| Chia client | P-A (hành lang), P-B (KMeans k = 8/16/32), IID | Chỉ P-A (theo tuyến và hướng) |
| Mô hình | GRU, kiểm tra thêm STGCN | MLP 12–64–64–12. Chưa có STGCN |
| Bộ gộp | 9 cấu hình: Krum, Multi-Krum, Median, Trimmed mean (β = 0,1/0,2/0,3), Norm clipping, Bucketing + Krum/Median | 5 bộ gộp: FedAvg, Median, Trimmed mean β = 0,2, Krum, Centered clipping |
| Tấn công mô hình | Sign-flip, Gaussian, ALIE, IPM, Min-Max | Sign-flip, ALIE (model scaling chỉ trên SD 2019) |
| Tấn công cảm biến | Nhân k, kẹt giá trị, trôi dần, báo 0 xe, phát lại, có biến thể giờ cao điểm | Chỉ nhân k |
| Tỉ lệ độc hại | 0, 10, 20, 30, 40 % | 0, 10, 20, 30 % |
| Cường độ | +25 %, +50 %, +100 % | +50 % (hiệu chỉnh), cộng 2 mức quét mạnh ở 20 % |
| Seed | 10 seed cho ô chính, 3–5 seed cho ô phụ | 10 seed cho mọi ô |
| Ablation R0–R4, bộ luật kiểm tra chất lượng L1–L4 | Có | Không có trong đợt này |
| Số run | ~1.220 (GRU) + 45 (STGCN) | 840 mỗi cặp vùng–năm, tổng 16.800 |

Lý do thu hẹp: khi cổng lợi ích FL không đạt, phần lớn ma trận ban đầu (so bộ gộp với FedAvg) không còn trả lời được câu hỏi chính. Nhóm giữ lưới nhỏ nhưng đủ 10 seed cho mọi ô, rồi mở rộng theo chiều dữ liệu (vùng, năm) thay vì theo chiều số tấn công và bộ gộp.
