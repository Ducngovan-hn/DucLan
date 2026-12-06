# BÁO CÁO TUẦN "BỘ NÃO THỨ HAI" — Xưởng Dệt Bo Đức Lan
### Tuần 30/11 → 06/12/2026

> Số liệu lấy từ `python tools/bao_cao_tuan.py --json` (git log · `wiki/log.md` · `production/dmo/` · frontmatter wiki). Không tự cộng, không suy đoán — mọi con số trích nguyên văn từ sổ.
>
> **Lưu ý:** hôm nay là Chủ Nhật 06/12 nhưng **DMO của 3 ngày cuối tuần (04/12, 05/12, 06/12 — hôm nay) chưa được tạo**. Công cụ chỉ đọc được 4 ngày DMO trong tuần (30/11 → 03/12).

---

## Bảng so sánh số liệu 2 tuần

| Chỉ số | Tuần này (30/11–06/12) | Tuần trước (23/11–29/11) |
|---|---|---|
| Commit git | 2 | 3 |
| Mục nhật ký `ingest` | 1 | 1 |
| Mục nhật ký `query` / `lint` / `update` | 0 / 0 / 0 | 0 / 0 / 0 |
| Trang wiki mới | **2** | 5 |
| Số ngày có file DMO | **4 / 7** | 7 / 7 |
| % DMO trung bình (công cụ) | **44%** | 56% |

## Nhận định: bộ não tiến hoá thế nào so với tuần trước

Tuần này **chậm lại rõ** so với tuần trước trên hầu hết chỉ số: ít commit hơn (2 so với 3), ít trang wiki mới hơn (2 so với 5), số ngày có DMO giảm (4/7 so với 7/7), và % hoàn thành DMO trung bình giảm (44% so với 56%). Mạch nếp ngày đứt từ 04/12 — ba ngày cuối tuần (Thứ Sáu, Thứ Bảy, và Chủ Nhật hôm nay) chưa có file nào.

Dù vậy, mục `ingest` vẫn giữ đều — đúng 1 lượt nạp trong tuần, như tuần trước — cho thấy việc nạp wiki không dừng hẳn, chỉ chậm nhịp. Nội dung nạp là 2 trang tóm tắt nguồn (`tom-tat-nguon/footage-xuong-2026-11-30.md`, `tom-tat-nguon/footage-xuong-2026-12-02.md`), ghi lại footage xưởng: kiện bo đen (30/11) và kiện navy kẻ đơn 100 bộ (02/12). Đây là tri thức vận hành — tình trạng nguyên liệu/đơn hàng — không phải tri thức chiến lược hay khách hàng mới.

Về sản phẩm: ngoài báo cáo tuần này, **không có sản phẩm nào khác** được ghi nhận ra `production/` trong tuần (không blog, không kịch bản quay).

## Mục III — Làm ra tiền (trích nguyên văn từ DMO)

| Ngày | Tiền về | Khách trả hàng |
|---|---|---|
| 30/11 (T2) | 0 đ — "Excel 6 lọ không có dòng 30/11 → không có tiền về" | 1 khách — a Tuân (3.750.000đ) |
| 01/12 (T3) | 0 đ — "Excel 6 lọ không có dòng 1/12 → không có tiền về" | 0 khách (Zalo "Trả hàng" 1/12 không có tin) |
| 02/12 (T4) | 19.440.000 đ — Chuyển khoản a Nghĩa; chia 6 lọ TK0 5.832.000 đ | 2 khách — cty Bform (700.000đ) · T Lương (2.375.000đ). Tổng hàng trả ghi trong ngày: 3.075.000đ |
| 03/12 (T5) | *chưa điền* — "- [ ] Có tiền thực nhận hôm nay: _______ đ" (0/14 việc, chưa tích gì) | *chưa có dòng kiểm đếm* |
| 04/12 – 06/12 | *không có file DMO* | *không có file DMO* |

Tóm lại trong tuần: **1 ngày có tiền về xác nhận** (02/12, 19.440.000đ), **2 ngày xác nhận 0 đ**, **1 ngày chưa chốt kiểm đếm** (03/12), và **3 ngày không có DMO**. Số khách trả hàng được ghi nhận: 1 khách (30/11) + 0 khách (01/12) + 2 khách (02/12) — không có dòng ghi nhận cho 03/12 và các ngày sau. Không tự cộng tổng tiền tuần vì còn thiếu dữ liệu 03/12–06/12.

## Rủi ro / điểm cần lưu ý

- **DMO Chủ Nhật 06/12 (hôm nay) chưa được tạo** tại thời điểm chạy báo cáo — chưa có khung để chốt kiểm đếm cuối tuần.
- **03/12 đã tạo DMO nhưng chưa tích việc nào (0/14)** — kiểm đếm tiền còn để trống, chưa rõ có tiền về hay không trong ngày đó.
- **3 ngày liên tiếp cuối tuần (04–06/12) không có file DMO** — nếp ngày đứt mạch, khác với tuần trước đủ 7/7 ngày.
- Tốc độ ingest/wiki giữ đều nhưng ở mức thấp hơn tuần trước (2 trang so với 5) — nếu có footage phát sinh trong các ngày thiếu DMO mà chưa cất, wiki có thể đang tụt lại so với thực tế xưởng.

## Đề xuất tuần tới

1. **Chốt DMO 03/12 và tạo bù 04–06/12** (kể cả hồi tố) để không mất dấu vết tiền về/trả hàng những ngày đó, giống cách đã làm hồi tố cho tuần 23–29/11.
2. **Tạo và chốt DMO hôm nay (06/12, Chủ Nhật)** trước khi tuần mới bắt đầu.
3. Giữ nhịp `ingest xưởng` ít nhất bằng tuần trước (5 trang/tuần) nếu còn footage tồn, để tránh dồn việc nạp nguồn.

---
*Báo cáo tự động dựa trên `tools/bao_cao_tuan.py --json`. Mọi con số tiền/khách trả hàng trích nguyên văn từ DMO từng ngày — không tự cộng tổng tuần khi dữ liệu còn thiếu hoặc chưa chốt.*
