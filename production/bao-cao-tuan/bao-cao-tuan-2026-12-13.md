# Báo cáo tuần — Bộ Não Thứ Hai (2026-12-13)

**Tuần này:** 07/12 – 13/12/2026 · **Tuần trước:** 30/11 – 06/12/2026
*(Nguồn số liệu: `tools/bao_cao_tuan.py --json`, chạy lúc báo cáo này sinh ra.)*

## 1. Bảng so sánh số liệu 2 tuần

| Chỉ số | Tuần trước (30/11–06/12) | Tuần này (07/12–13/12) |
|---|---|---|
| Commit git | 3 | 4 |
| Mục nhật ký `ingest` | 1 | 2 |
| Mục nhật ký `query` | 0 | 0 |
| Mục nhật ký `lint` | 0 | 0 |
| Mục nhật ký `update` | 0 | 0 |
| Trang wiki mới | 2 | 4 |
| Số ngày có file DMO | 7 | **5** (⚠️ xem mục 4) |
| % DMO trung bình | 47% | 36% |

## 2. Bộ não tiến hoá thế nào?

Về **nhật ký nạp tri thức (ingest)**, tuần này nhanh hơn tuần trước: 2 mục ingest so với 1, và số trang wiki mới tăng gấp đôi (4 so với 2) — toàn bộ là `tom-tat-nguon/footage-xuong-*` (tóm tắt footage xưởng các ngày 03, 04, 07, 10/12), cộng một lần bổ sung chi phí XBO tháng 11 (8.100.000đ — Nguyễn Hữu Tiến) vào footage ngày 10/12. Vẫn chưa có mục `query` hay `lint` nào — tức tuần này chưa có truy vấn nào được lưu vết thành tri thức tích luỹ, cũng chưa có đợt rà soát sức khoẻ wiki.

Nội dung nạp vào tuần này nghiêng về **vận hành xưởng + khách hàng mới**: mẫu màu mới, đơn Ms463, kiện xanh 450, hợp đồng nguyên tắc HKD, và theo git log còn có việc "dệt trọn 3/3 mối (Phong, A Phương, C Linh)" + "làm hợp đồng c Nhi (khách mới)" ngày 10/12. Không có sản phẩm nào ra `production/` ngoài chính báo cáo tuần này.

Ngược lại, **% DMO trung bình giảm** từ 47% xuống 36%, và **số ngày có DMO giảm từ 7 xuống 5** — nếp ngày lỏng hơn tuần trước.

## 3. Cột "III. Làm ra tiền" — nguyên văn số liệu công cụ

Các dòng kiểm đếm tiền của 5 ngày đã có DMO tuần này:

- **07/12 (Thứ Hai):** `| TỔNG | | 0 đ | Excel 6 lọ không có dòng 7/12 → không có tiền về |`. Trả hàng **1 khách**: a Nghĩa (2.925.000đ).
- **08/12 (Thứ Ba):** `| TỔNG | | 0 đ | Excel 6 lọ không có dòng 8/12 → không có tiền về |`. Trả hàng: 0 khách.
- **09/12 (Thứ Tư):** `| TỔNG | | 0 đ | Excel 6 lọ không có dòng 9/12 → không có tiền về |`. Trả hàng: 0 khách.
- **10/12 (Thứ Năm):** `| TỔNG | | 0 đ | Excel 6 lọ chưa có dòng 10/12 → sẽ cập nhật khi anh nhập Excel |`. Trả hàng: 0 khách (bảng tay 10/12 không có mục trả hàng).
- **11/12 (Thứ Sáu):** DMO mới tạo, 0/14 việc tick, chưa có dòng kiểm đếm tiền nào (ô "tiền thực nhận" và "chia 6 lọ" còn để trống `_______ đ`).

**Tóm lại:** trong 5 ngày đã ghi nhận, **0 ngày có tiền về > 0đ**, cả 5 ngày đều "0 đ" hoặc chưa điền; **1 khách trả hàng** được ghi (a Nghĩa, 2.925.000đ, ngày 07/12). Không tự cộng tổng vì ngày 10/12 còn ghi rõ "chưa cập nhật" và 11/12 chưa có số liệu.

## 4. Lưu ý quan trọng — DMO chưa chốt

Hôm nay là **Chủ Nhật 13/12**, nhưng công cụ chỉ thấy **5 file DMO** (07–11/12). **DMO ngày 12/12 (Thứ Bảy) và 13/12 (Chủ Nhật) chưa được tạo/chốt** — kiểm tra trực tiếp `production/dmo/` xác nhận không có `DMO-2026-12-12.md` và `DMO-2026-12-13.md`. Vì vậy % DMO trung bình (36%) và số ngày (5) của tuần này **chưa đại diện đủ cho cả tuần** — có thể tăng lên khi anh Đức chốt 2 ngày còn thiếu.

## 5. Đề xuất cho tuần tới

1. **Chốt DMO 12/12 và 13/12** trước khi xem báo cáo này là số liệu cuối — hiện tuần đang thiếu 2/7 ngày.
2. **Nhập Excel sổ thật** cho các ngày chưa có dòng (08, 09, 10/12) — 3 ngày liên tiếp "0đ" có thể là do chưa nhập, không hẳn là không có tiền về, nên cần đối chiếu lại.
3. Khách mới c Nhi vừa ký hợp đồng (10/12) — nên theo dõi và tạo trang `wiki/customers/` cho khách này nếu đơn đủ lớn, tích luỹ thành tri thức lâu dài thay vì chỉ nằm trong tóm tắt footage.
