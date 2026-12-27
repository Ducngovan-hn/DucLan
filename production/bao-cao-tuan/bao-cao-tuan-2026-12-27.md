# Báo cáo tuần — Bộ Não Thứ Hai (2026-12-27)

**Tuần này:** 21/12 – 27/12/2026 · **Tuần trước:** 14/12 – 20/12/2026
*(Nguồn số liệu: `tools/bao_cao_tuan.py --json`, chạy đúng lúc báo cáo này sinh ra.)*

## 1. Bảng so sánh số liệu 2 tuần

| Chỉ số | Tuần trước (14/12–20/12) | Tuần này (21/12–27/12) |
|---|---|---|
| Commit git | 1 | **5** |
| Mục nhật ký `ingest` | 0 | **1** |
| Mục nhật ký `query` | 0 | 0 |
| Mục nhật ký `lint` | 0 | 0 |
| Mục nhật ký `update` | 0 | 0 |
| Trang wiki mới | 0 | **6** |
| Số ngày có file DMO | 7/7 | **4/7** |
| % DMO trung bình | 55% | **34%** |

## 2. Bộ não tiến hoá thế nào?

Sau một tuần đứng yên (14–20/12), tuần này bộ não **hoạt động trở lại mạnh ở phía wiki** nhưng **chùng xuống ở phía nếp ngày**.

Về nạp tri thức: ngày 21/12 anh Đức nạp footage xưởng đóng kiện của cả giai đoạn 11–21/12 (6 ngày, 10 ảnh) trong một lần, sinh ra 6 trang `tom-tat-nguon` mới (`footage-xuong-2026-12-11` đến `-21`) — nhưng chỉ ghi 1 dòng log `ingest` cho cả đợt. Đây là loại tri thức thuần vận hành xưởng (đóng kiện, màu/size, đơn của A.Nghĩa, bộ navy...), không phải tri thức phân tích hay so sánh. Không có mục `query` hay `lint` nào — nghĩa là tuần này chỉ nạp, chưa có truy vấn hay rà soát nào được ghi lại.

Về nếp ngày: đây là điểm đáng chú ý nhất. Công cụ chỉ thấy **4 file DMO** trong cả tuần (21, 22, 23, 24/12) — **thiếu hẳn 3 ngày cuối tuần: Thứ Sáu 25/12, Thứ Bảy 26/12 và cả hôm nay, Chủ Nhật 27/12**. Đáng lưu ý: commit ngày 21/12 ghi "DMO hồi tố 11→20/12: chốt 10 ngày" — tức là 10 ngày DMO của tuần trước đó cũng được chốt muộn, dồn vào ngày 21/12. Ngày 24/12 đã có file nhưng **chưa tick việc nào** (0/21, 0%) — có vẻ chỉ mới tạo file, chưa làm/chốt. % DMO trung bình 34% vì vậy thấp hơn tuần trước (55%), và con số này còn bị kéo xuống bởi việc thiếu hẳn 3 ngày cuối tuần, không được tính vào mẫu.

Tóm lại: **wiki tiến, DMO/nếp ngày lùi**. Ba ngày gần nhất (25–27/12) hoàn toàn chưa có dấu vết trong hệ thống — kể cả hôm nay là Chủ Nhật, ngày lẽ ra phải chốt DMO và tạo DMO ngày mai, nhưng **DMO Chủ Nhật 27/12 vẫn chưa được tạo/chốt** tại thời điểm chạy báo cáo này.

## 3. Cột "III. Làm ra tiền" — nguyên văn số liệu công cụ

**Tuần này** (chỉ có dữ liệu cho 21–24/12, vì 25–27/12 chưa có file DMO):
- 21/12: `TỔNG 0 đ` — "Excel 6 lọ không có dòng 21/12 → không có tiền về"; khách trả hàng: **0 khách** — "nhóm Zalo Trả hàng không có đơn... tin cuối là 20/12 a Minh".
- 22/12: `TỔNG 0 đ` (lý do tương tự); khách trả hàng: **0 khách**.
- 23/12: `TỔNG 0 đ`; riêng có **1 khoản chi**: "Đặt cọc mua máy tính (chuyển khoản 21:28) — 2.000.000 đ", TỔNG CHI 2.000.000đ; khách trả hàng: **0 khách**.
- 24/12: ô kiểm đếm tiền còn để trống (`_______ đ`) — **chưa chốt**, không có dòng khách trả hàng nào được ghi.

Như vậy, trong 3 ngày đã chốt kiểm đếm của tuần này, **cả 3 ngày đều 0đ tiền về và 0 khách trả hàng** — khác hẳn tuần trước.

**Tuần trước** (đối chiếu): 2/7 ngày có tiền về — 14/12 "cty Bform 700.000 đ" và 19/12 "c Linh 715.000 đ"; 5/7 ngày còn lại `TỔNG 0 đ`. Khách trả hàng ghi nhận ở 5/7 ngày: 14/12 cty Thanh Huyền, 15/12 c Hoàn, 16/12 a Nghĩa, 18/12 a Tuân, 20/12 **2 khách** (a Tuân + a Minh); 2 ngày (17/12, 19/12) ghi rõ 0 khách.

## 4. Đề xuất cho tuần tới

1. **Chốt ngay DMO 3 ngày đang thiếu (25, 26, 27/12)**, đặc biệt hôm nay 27/12 — nếu không chốt trong hôm nay, phần kiểm đếm tiền và khách trả hàng của 3 ngày này sẽ khó nhớ lại chính xác, và tuần sau sẽ lại thiếu dữ liệu như tuần 14–20/12 từng gặp.
2. Ngày 24/12 đã tạo file nhưng chưa tick việc nào (0%) — nên tick lại hoặc xác nhận đó là ngày thực sự không làm gì, để % DMO trung bình phản ánh đúng.
3. Ba ngày liên tiếp (21–23/12) đều ghi nhận 0đ tiền về và 0 khách trả hàng — nên kiểm tra xem đây là thực tế xưởng (ít đơn trả dịp cuối năm) hay do chưa cập nhật Excel 6 lọ/Zalo nhóm "Trả hàng" kịp thời.
