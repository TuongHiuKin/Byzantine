# Hướng C – Kết quả trên tập test

*Byzantine-robust Federated Learning trên PeMS San Diego 2019 (LargeST) · 22 client theo hành lang · MLP 12-64-64-12 · 120 vòng · 10 seed · 02/12/2026*

Tập test được khoá bằng `KHOA.json` (01:30, 02/12/2026) và chỉ chấm một lần.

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

## 2. Cái giá phòng thủ

Mỗi ô là **(MAE bộ gộp − MAE Local-only) / MAE Local-only**. Phần trăm trong tên cột là tỉ lệ client xấu; số càng lớn càng kém Local-only. Tấn công đã hiệu chỉnh để làm tăng 50 % MAE trên mô hình của chính client xấu.

| Bộ gộp | Sạch | Sign-flip 10 % | Sign-flip 20 % | Sign-flip 30 % | ALIE 10 % | ALIE 20 % | ALIE 30 % | Nhân k 10 % | Nhân k 20 % | Nhân k 30 % |
|---|---|---|---|---|---|---|---|---|---|---|
| **FedAvg** | +13,9 % | +15,5 % | +16,3 % | +22,0 % | +16,5 % | +18,4 % | +25,8 % | +15,8 % | +18,4 % | +22,9 % |
| **Median** | +15,7 % | +17,5 % | +18,0 % | +23,3 % | +18,3 % | +24,3 % | +44,9 % | +14,3 % | +13,5 % | +13,7 % |
| **Trimmed Mean** | +16,8 % | +18,2 % | +18,7 % | gãy\* | +20,3 % | +25,4 % | gãy\* | +15,2 % | +14,0 % | gãy\* |
| **Krum** | +21,6 % | +22,4 % | +21,1 % | +19,2 % | +24,6 % | +22,6 % | +79,1 % | +23,7 % | +24,4 % | +27,3 % |
| **Centered Clipping** | +19,2 % | +20,2 % | +20,9 % | +27,7 % | +21,2 % | +25,2 % | +34,6 % | +18,2 % | +17,2 % | +18,9 % |

\* Trimmed Mean với β = 0,2 không xử lý được 30 % client xấu, ghi là "gãy theo thiết kế" và bỏ khỏi so sánh.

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
