# Hướng C – Kết quả trên tập test

*Byzantine-robust Federated Learning trên PeMS San Diego 2019 (LargeST) · 22 client theo hành lang · MLP 12-64-64-12 · 120 vòng · 10 seed · 02/12/2026*

Tập test được khoá bằng `KHOA.json` (01:30, 02/12/2026) và chỉ chấm một lần.

## 0. Chứng minh claim: FedAvg kém hơn Local-only {#chung-minh-claim}

!!! quote "Yêu cầu của thầy"
    "FedAvg cho kết quả kém hơn cả Local-only, tức là điều kiện tiên quyết để chạy ma trận đã không được thoả mãn ==> chứng minh cái này em nha. 1 claim có thể kết luận."

### Điều kiện tiên quyết

Ma trận tấn công × bộ gộp chỉ có ý nghĩa khi học liên kết **có ích**, tức là FedAvg sạch (không tấn công) phải tốt hơn việc mỗi client tự học trên dữ liệu của mình (Local-only). Nếu FedAvg sạch đã kém Local-only thì câu hỏi "bộ gộp nào giữ được lợi ích của FL khi bị tấn công" không còn lợi ích nào để giữ.

### Claim

!!! success "Claim (đã kiểm chứng trên tập test khoá)"
    Trên PeMS San Diego 2019 với 22 client chia theo hành lang, **FedAvg sạch kém Local-only**: MAE 42,38 so với 37,22 (**+13,9 %**). FedAvg kém hơn ở **10/10 seed** (Wilcoxon ghép cặp theo seed, p = 0,002) và ở **cả 22/22 client**. Vì vậy điều kiện tiên quyết để chạy ma trận **không được thoả mãn**.

!!! note "Cách tính MAE"
    MAE ở đây là MAE gộp trên toàn bộ mẫu của tập test, nên client nhiều dữ liệu có trọng số lớn hơn. Nếu lấy trung bình đều 22 client thì MAE Local-only là 31,45 (FedAvg vẫn kém ở 22/22 client, xem bảng theo client).

!!! note "Về giá trị p"
    Với Wilcoxon chính xác và 10 cặp seed, p hai phía nhỏ nhất có thể đạt là 2/2¹⁰ ≈ 0,002, chỉ xảy ra khi cả 10 seed cùng chiều. Vì vậy p = 0,002 nghĩa là 10/10 seed cùng chiều; 0,0078 là mức sàn đó sau hiệu chỉnh Holm (m = 4).

### Bằng chứng

| Kiểm tra | Kết quả trên test | Kết quả trên validation |
|---|---|---|
| MAE Local-only (trung bình 10 seed) | 37,22 | 37,76 |
| MAE FedAvg sạch | 42,38 | 44,26 |
| Chênh lệch FedAvg so với Local-only | +13,9 % | +17,2 % |
| Số seed FedAvg kém hơn | 10/10 (từ +12,2 % đến +15,6 %) | 10/10 (từ +15,6 % đến +19,0 %) |
| Wilcoxon ghép cặp theo seed | p = 0,002 | p = 0,002 |
| Số client FedAvg kém hơn (trung bình seed) | 22/22 | 22/22 |
| Số cặp (client, seed) FedAvg kém hơn | 220/220 | 220/220 |
| Centralized (gộp toàn bộ dữ liệu) so với Local-only | +9,2 %, kém ở 10/10 seed | +11,7 %, kém ở 10/10 seed |

Kết quả giống nhau trên hai tập dữ liệu tách biệt (validation dùng để chốt thiết kế, test chỉ chấm một lần), nên đây không phải do một lần chạy may rủi.

Ngay cả Centralized, tức là gộp hết dữ liệu về một chỗ mà không có vấn đề gì về quyền riêng tư hay tấn công, cũng kém Local-only. Điều này cho thấy nguyên nhân nằm ở bản chất dữ liệu: các hành lang có lưu lượng khác nhau nhiều, nên một mô hình chung không dự báo tốt bằng mô hình riêng cho từng hành lang. Nguyên nhân không nằm ở thuật toán FedAvg.

### Theo từng client (MAE trung bình 10 seed)

| Client (hành lang) | Local-only (test) | FedAvg (test) | Chênh lệch (test) | Seed FedAvg kém hơn (test) | Chênh lệch (validation) |
|---|---|---|---|---|---|
| I15-N-N | 47,56 | 51,83 | +9,0 % | 10/10 | +15,6 % |
| I15-S-S | 47,07 | 52,03 | +10,5 % | 10/10 | +16,2 % |
| I5-N-N | 40,46 | 42,34 | +4,6 % | 10/10 | +7,8 % |
| I5-S-S | 44,34 | 45,85 | +3,4 % | 10/10 | +5,8 % |
| I8-E-E | 37,19 | 41,72 | +12,2 % | 10/10 | +13,9 % |
| I8-W-W | 38,36 | 41,54 | +8,3 % | 10/10 | +11,1 % |
| I805-N-N | 38,00 | 40,87 | +7,6 % | 10/10 | +8,7 % |
| I805-S-S | 41,56 | 47,41 | +14,1 % | 10/10 | +17,7 % |
| I905-E-E | 16,81 | 34,51 | +105,3 % | 10/10 | +80,9 % |
| I905-W-W | 15,97 | 34,33 | +115,0 % | 10/10 | +117,0 % |
| SR125-N-N | 25,64 | 34,11 | +33,0 % | 10/10 | +32,6 % |
| SR125-S-S | 22,32 | 32,03 | +43,5 % | 10/10 | +48,4 % |
| SR163-N-N | 38,66 | 47,23 | +22,2 % | 10/10 | +32,9 % |
| SR163-S-S | 39,51 | 46,48 | +17,7 % | 10/10 | +23,4 % |
| SR52-E-E | 24,77 | 33,10 | +33,7 % | 10/10 | +36,6 % |
| SR52-W-W | 22,34 | 31,20 | +39,7 % | 10/10 | +37,5 % |
| SR56-E-E | 15,41 | 31,34 | +103,4 % | 10/10 | +100,8 % |
| SR56-W-W | 16,72 | 32,13 | +92,1 % | 10/10 | +95,7 % |
| SR78-E-E | 28,41 | 31,87 | +12,2 % | 10/10 | +13,5 % |
| SR78-W-W | 25,95 | 30,03 | +15,7 % | 10/10 | +17,4 % |
| SR94-E-E | 32,24 | 42,15 | +30,7 % | 10/10 | +36,2 % |
| SR94-W-W | 32,70 | 36,86 | +12,7 % | 10/10 | +14,0 % |

Các client lưu lượng thấp (I905, SR56, SR125, SR52) bị thiệt nhiều nhất, có nơi MAE tăng gấp đôi, vì mô hình chung bị kéo theo các hành lang lớn như I15 và I5.

### Vì sao tin được kết quả này

- Tập test bị khoá bằng `KHOA.json` lúc 01:30 ngày 02/12/2026. File này ghi lại mọi tiêu chí và mã SHA-256 của `fl.py`, `quet_cuong_do.py`, `phan_tich_C.py`. Cả ba mã băm vẫn khớp sau khi chạy (xem mục 5). Kết quả test được chạy sau thời điểm khoá và chỉ chấm một lần.
- 10 seed, so sánh ghép cặp theo seed, kiểm định hai phía.
- Hướng C dùng giao thức riêng, khoá trong `KHOA.json` (120 vòng, so với Local-only, hiệu chỉnh Holm trong từng ô), tách biệt với trang PROTOCOL chốt ngày 25/11.
- Dữ liệu thô nằm trong repo `chay_lai/ket_qua_test/cong.csv` và `cong_theo_client.csv`.

### Hệ quả

Vì điều kiện tiên quyết không thoả, câu hỏi nghiên cứu được đổi thành **"phòng thủ phải trả giá bao nhiêu so với Local-only"** (hướng C). Các mục bên dưới cho thấy: khi không bị tấn công, mọi bộ gộp đều kém Local-only từ khoảng 14 % đến 22 %. Khi bị tấn công, mức kém nằm trong khoảng 13,5 % đến 79 % tuỳ từng ô (xem mục 2). Các bộ gộp chống Byzantine (Median, Krum…) chỉ có lợi hơn FedAvg khi tấn công đủ mạnh, nhưng vẫn không bằng Local-only. Trên dữ liệu này **không thể kết luận "FL tốt hơn học cục bộ"**.

---

!!! info "Kết luận chính"
    Trên dữ liệu này **FedAvg sạch đã kém Local-only** (MAE 42,38 so với 37,22, tức **+13,9 %**), nên điều kiện tiên quyết để so sánh các bộ gộp chống Byzantine bằng ma trận "điểm gãy so với Local-only" **không được thoả mãn**.

    Mọi bộ gộp, ở mọi ô tấn công, đều kém Local-only ở cả **10/10 seed** (Wilcoxon, Holm trong từng ô, p < 0,01); không ô nào tương đương trong ngưỡng TOST ±10 %.

---

## 1. Cổng kiểm tra: Local-only, Centralized, FedAvg (không tấn công)

| Cách huấn luyện | MAE trung bình (10 seed) | So với Local-only |
|---|---|---|
| Local-only | 37,22 | mốc |
| Centralized (gộp toàn bộ dữ liệu) | 40,64 | +9,2 % |
| FedAvg | 42,38 | +13,9 % |

!!! note "Cách tính MAE"
    MAE ở đây là MAE gộp trên toàn bộ mẫu của tập test, nên client nhiều dữ liệu có trọng số lớn hơn. Nếu lấy trung bình đều 22 client thì MAE Local-only là 31,45 (FedAvg vẫn kém ở 22/22 client, xem bảng theo client).

## 2. Cái giá phòng thủ

Mỗi ô là **(MAE bộ gộp − MAE Local-only) / MAE Local-only**. Phần trăm trong tên cột là tỉ lệ client xấu; số càng lớn càng kém Local-only. Tấn công đã hiệu chỉnh để làm tăng 50 % MAE trên mô hình của chính client xấu.

| Bộ gộp | Sạch | Sign-flip 10 % | Sign-flip 20 % | Sign-flip 30 % | ALIE 10 % | ALIE 20 % | ALIE 30 % | Nhân k 10 % | Nhân k 20 % | Nhân k 30 % |
|---|---|---|---|---|---|---|---|---|---|---|
| **FedAvg** | +13,9 % | +15,5 % | +16,3 % | +22,0 % | +16,5 % | +18,4 % | +25,8 % | +15,8 % | +18,4 % | +22,9 % |
| **Median** | +15,7 % | +17,5 % | +18,0 % | +23,3 % | +18,3 % | +24,3 % | +44,9 % | +14,3 % | +13,5 % | +13,7 % |
| **Trimmed Mean** | +16,8 % | +18,2 % | +18,7 % | loại\* | +20,3 % | +25,4 % | loại\* | +15,2 % | +14,0 % | loại\* |
| **Krum** | +21,6 % | +22,4 % | +21,1 % | +19,2 % | +24,6 % | +22,6 % | +79,1 % | +23,7 % | +24,4 % | +27,3 % |
| **Centered Clipping** | +19,2 % | +20,2 % | +20,9 % | +27,7 % | +21,2 % | +25,2 % | +34,6 % | +18,2 % | +17,2 % | +18,9 % |

\* Trimmed Mean (β = 0,2) ở mức 30 % client xấu vẫn chạy đủ 10 seed, nhưng bị loại khỏi so sánh theo luật đã khoá trước trong `KHOA.json`: 7 client xấu nhiều hơn số client mà β = 0,2 cắt được mỗi phía (⌊0,2 × 22⌋ = 4), nên bộ gộp này nằm ngoài giới hạn đảm bảo theo thiết kế. Số tham khảo (không dùng để kết luận): sign-flip +24,4 %, ALIE +41,8 %, nhân k +14,5 % so với Local-only.

## 3. Quét cường độ tấn công (20 % client xấu)

Khi tấn công mạnh hơn, các bộ gộp chống Byzantine **thắng FedAvg rõ rệt nhưng vẫn kém Local-only**. Cột cuối là p (Wilcoxon, Holm trong từng ô) khi so với FedAvg.

| Tấn công | Cường độ | Bộ gộp | MAE | So với Local-only | So với FedAvg | p (Holm) |
|---|---|---|---|---|---|---|
| ALIE | 3 | Krum | 45,66 | +22,7 % | −11,4 % | 0,008 |
| ALIE | 3 | Median | 46,09 | +23,8 % | −10,6 % | 0,029 |
| ALIE | 3 | Centered Clipping | 47,54 | +27,7 % | −7,9 % | 0,055 |
| ALIE | 3 | Trimmed Mean | 49,77 | +33,7 % | −3,5 % | 0,322 |
| ALIE | 3 | FedAvg | 52,17 | +40,2 % | — | — |
| ALIE | 6 | Krum | 45,66 | +22,7 % | −27,9 % | 0,008 |
| ALIE | 6 | Median | 46,09 | +23,8 % | −27,3 % | 0,008 |
| ALIE | 6 | Centered Clipping | 47,47 | +27,5 % | −25,1 % | 0,008 |
| ALIE | 6 | Trimmed Mean | 50,16 | +34,8 % | −20,9 % | 0,008 |
| ALIE | 6 | FedAvg | 65,07 | +74,9 % | — | — |
| Nhân k | 6 | Median | 42,37 | +13,8 % | −21,0 % | 0,008 |
| Nhân k | 6 | Trimmed Mean | 42,50 | +14,2 % | −20,8 % | 0,008 |
| Nhân k | 6 | Centered Clipping | 44,73 | +20,2 % | −16,9 % | 0,008 |
| Nhân k | 6 | Krum | 45,06 | +21,1 % | −16,2 % | 0,008 |
| Nhân k | 6 | FedAvg | 55,91 | +50,2 % | — | — |
| Nhân k | 15 | Median | 42,50 | +14,2 % | −49,0 % | 0,008 |
| Nhân k | 15 | Trimmed Mean | 42,77 | +14,9 % | −48,7 % | 0,008 |
| Nhân k | 15 | Krum | 45,70 | +22,8 % | −45,5 % | 0,008 |
| Nhân k | 15 | Centered Clipping | 46,36 | +24,6 % | −44,6 % | 0,008 |
| Nhân k | 15 | FedAvg | 106,70 | +186,8 % | — | — |
| Sign-flip | 4 | Median | 43,91 | +18,0 % | −56,1 % | 0,008 |
| Sign-flip | 4 | Centered Clipping | 45,66 | +22,7 % | −55,1 % | 0,008 |
| Sign-flip | 4 | Trimmed Mean | 45,66 | +22,7 % | −55,4 % | 0,008 |
| Sign-flip | 4 | Krum | 45,66 | +22,7 % | −53,8 % | 0,008 |
| Sign-flip | 4 | FedAvg | 1,87 × 10⁷ | nổ (≫) | — | — |
| Sign-flip | 16 | Median | 44,03 | +18,3 % | −100,0 % | 0,008 |
| Sign-flip | 16 | Centered Clipping | 45,51 | +22,3 % | −100,0 % | 0,008 |
| Sign-flip | 16 | Krum | 45,66 | +22,7 % | −100,0 % | 0,008 |
| Sign-flip | 16 | Trimmed Mean | 46,15 | +24,0 % | −100,0 % | 0,008 |
| Sign-flip | 16 | FedAvg | 5,93 × 10¹⁰ | nổ (≫) | — | — |

Các bộ gộp chống Byzantine có MAE trung bình thấp hơn FedAvg ở cả 24/24 ô, nhưng chỉ 22/24 ô có ý nghĩa thống kê sau Holm: ở ALIE z = 3, Centered Clipping (p = 0,055) và Trimmed Mean (p = 0,32) không khác FedAvg có ý nghĩa.

!!! note "Về giá trị p"
    Với Wilcoxon chính xác và 10 cặp seed, p hai phía nhỏ nhất có thể đạt là 2/2¹⁰ ≈ 0,002, chỉ xảy ra khi cả 10 seed cùng chiều. Vì vậy p = 0,002 nghĩa là 10/10 seed cùng chiều; 0,0078 là mức sàn đó sau hiệu chỉnh Holm (m = 4). Trong bảng, 0,0078 được làm tròn thành 0,008.

## 4. Giới hạn

- Không kết luận "FL tốt hơn học cục bộ" trên dữ liệu này.
- Krum luôn chọn cùng một client trung thực, nên MAE gần như không đổi giữa các mức tấn công.
- Các bộ gộp chỉ được đánh giá với một kiến trúc MLP nhỏ và một cách chia client theo hành lang.

## 5. Kiểm tra khoá (mã khớp với bản đã khoá)

```text
KIỂM TRA HASH TRƯỚC KHI COMMIT KẾT QUẢ TEST — HƯỚNG C
Thời điểm kiểm tra: 2026-12-02 10:49:16 +07:00
KHOA.json tạo lúc (khoa_luc): 2026-12-02T01:30+07:00

Tệp               | SHA-256 trong KHOA.json                                          | SHA-256 hiện tại                                                 | Kết quả
fl.py             | f90632ea27fa16b47eb38e90bd1c882d42e9e89493a19cd1af67513db2f5d468 | f90632ea27fa16b47eb38e90bd1c882d42e9e89493a19cd1af67513db2f5d468 | MATCH
quet_cuong_do.py  | 44fb10f3665f1f7bd50c8668284e484b9d73cfed93f82522b7f22a4e598a6c39 | 44fb10f3665f1f7bd50c8668284e484b9d73cfed93f82522b7f22a4e598a6c39 | MATCH
phan_tich_C.py    | fa9de41f16535eae740cce65612225f80ef64e36b3abde669ee9487def3b84f6 | fa9de41f16535eae740cce65612225f80ef64e36b3abde669ee9487def3b84f6 | MATCH

Thời gian sửa đổi cuối:
ket_qua_test/ma_tran.csv       2026-12-02 06:53:11 +07:00
ket_qua_quet_test/quet.csv     2026-12-02 10:07:09 +07:00

Số dòng dữ liệu (không tính dòng tiêu đề):
ket_qua_test/cong.csv          30  (kỳ vọng 30)
ket_qua_test/ma_tran.csv       500  (kỳ vọng 500)
ket_qua_quet_test/quet.csv     310  (kỳ vọng 310)

Kết luận: cả 3 tệp mã khớp bản đã khoá trong KHOA.json; kết quả test được chạy sau thời điểm khoá.
```

Dữ liệu thô: thư mục `chay_lai/ket_qua_test` và `chay_lai/ket_qua_quet_test` trong repo nguồn.
