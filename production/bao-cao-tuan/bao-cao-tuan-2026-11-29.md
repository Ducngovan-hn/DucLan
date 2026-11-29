# BÁO CÁO TUẦN "BỘ NÃO THỨ HAI" — Xưởng Dệt Bo Đức Lan
### Tuần 23/11 → 29/11/2026

> Số liệu lấy từ `python tools/bao_cao_tuan.py --json` (git log · `wiki/log.md` · `production/dmo/` · frontmatter wiki). Không tự cộng, không suy đoán — mọi con số trích nguyên văn từ sổ.
>
> **Lưu ý quan trọng:** tuần này **gần như trắng dữ liệu**. Chỉ có **1 file DMO** được tạo (`DMO-2026-11-23.md`, Thứ Hai) và **chưa tích việc nào (0/17 = 0%)**. Từ 24/11 (Thứ Ba) đến 29/11 (Chủ Nhật, hôm nay) **không có file DMO nào được tạo**, **không có commit git nào**, **không có mục nhật ký nào** (`ingest`/`query`/`lint`/`update`), và **không có trang wiki mới**. DMO Chủ Nhật hôm nay cũng **chưa tồn tại**.

---

## Bảng so sánh số liệu 2 tuần

| Chỉ số | Tuần này (23/11–29/11) | Tuần trước (16/11–22/11) |
|---|---|---|
| Commit git | **0** | 14 |
| Mục nhật ký `ingest` | **0** | 6 |
| Mục nhật ký `query` / `lint` / `update` | 0 / 0 / 0 | 1 / 0 / 0 |
| Trang wiki mới | **0** | 7 |
| Số ngày có file DMO | **1** (chỉ 23/11, khung trống) | 7 / 7 |
| % DMO trung bình (công cụ) | **0%** | 64% |

## Nhận định: bộ não tiến hoá thế nào so với tuần trước

Tuần 23/11–29/11 **dừng hẳn** so với tuần trước — không phải "chậm lại" mà là **không có hoạt động nào được ghi nhận** trên mọi chỉ số đo được: 0 commit (so với 14), 0 mục `ingest`/`query` (so với 7), 0 trang wiki mới (so với 7), và DMO chỉ có đúng 1 ngày được tạo khung (23/11) nhưng **chưa tích một việc nào** trong 17 việc. 6 ngày còn lại của tuần (24–29/11) **không có file DMO** — nghĩa là nếp ngày không được tạo tiếp, không phải chỉ là chưa chốt.

Vì không có `ingest` nào trong tuần, **không có loại tri thức mới nào được nạp vào wiki** — không footage xưởng, không nguồn khác. Cũng không có sản phẩm nào ra (không blog, không kịch bản, không báo cáo con nào khác ngoài báo cáo tuần này).

So với tuần trước (64% DMO trung bình, nếp đều mỗi ngày, 6 trang tóm tắt nguồn từ footage xưởng), đây là một khoảng trống rõ rệt. Cần xác minh với anh Đức: có lý do cụ thể trong tuần (đi vắng, bận việc khác, máy/điện thoại không ghi được) hay chỉ đơn giản là chưa ghi lại dù việc vẫn có làm ngoài đời.

## Mục III — Làm ra tiền (trích nguyên văn từ DMO)

Chỉ có 1 file DMO trong tuần (23/11), và cả hai dòng kiểm đếm tiền đều **chưa điền số** (còn để trống `_______ đ`, chưa tích):

| Ngày | Tiền về | Khách trả hàng |
|---|---|---|
| 23/11 (T2) | *chưa điền* — "- [ ] ⬜ Có tiền thực nhận hôm nay (> 0 mới tính hoàn thành): _______ đ" | *không có dòng kiểm đếm khách trả hàng trong trích xuất* |
| 24/11 – 29/11 | *không có file DMO* | *không có file DMO* |

Không có ngày nào trong tuần có số tiền hoặc số khách trả hàng được ghi lại — **tất cả đều "chưa có"**, không phải "0 đ đã xác nhận". Không thể nêu "mấy ngày có tiền / mấy ngày 0 / mấy khách trả hàng" vì dữ liệu thô không tồn tại.

## Rủi ro / điểm cần lưu ý

- **DMO Chủ Nhật 29/11 (hôm nay) chưa được tạo** tại thời điểm chạy báo cáo này.
- **6/7 ngày trong tuần không có file DMO** — nếp ngày bị đứt từ 24/11, khác hẳn mạch đều đặn của 3 tuần gần nhất.
- **Không có hoạt động ingest/wiki nào** — nếu có footage hoặc nguồn đã phát sinh trong tuần nhưng chưa đưa vào, wiki đang bị tụt lại so với thực tế xưởng.
- Vì thiếu dữ liệu DMO, **không thể đối chiếu doanh thu/trả hàng của tuần này** với bất kỳ nguồn nào khác trong vault.

## Đề xuất tuần tới

1. **Xác nhận với anh Đức lý do khoảng trống 24–29/11** — xưởng có nghỉ/đi vắng hay chỉ chưa ghi lại — để quyết định có cần bù dữ liệu (DMO hồi tố, ingest footage dồn) hay không.
2. **Tạo và chốt DMO hôm nay (29/11, Chủ Nhật)** trước khi tuần mới bắt đầu, tránh mất luôn cả tuần không có dấu vết nào.
3. Nếu có footage/nguồn đã phát sinh trong tuần nhưng chưa cất, **chạy `ingest xưởng` ngay khi có thể** để không dồn việc nạp nguồn.

---
*Báo cáo tự động dựa trên `tools/bao_cao_tuan.py --json`. Mọi con số tiền/khách trả hàng trích nguyên văn từ DMO từng ngày — không tự cộng tổng tuần khi dữ liệu còn thiếu hoặc chưa chốt.*
