---
tieu_de: Nhật ký hoạt động
loai: tong-quan
ngay_tao: 2026-07-06
ngay_cap_nhat: 2026-07-17
nguon: []
tags:
  - nhat-ky
  - log
---

# Nhật ký hoạt động (append-only — chỉ thêm, không sửa mục cũ)

> Nhật ký **CHỈ-THÊM**, theo thời gian. Không sửa mục cũ — chỉ thêm mục mới ở cuối.
> Mỗi mục bắt đầu bằng tiền tố `## [YYYY-MM-DD] <loại> | ...` để grep được.
> Lấy 5 mục gần nhất: `grep "^## \[" wiki/log.md | tail -5`.
>
> Các loại: `ingest` (nạp nguồn) · `query` (truy vấn đáng lưu vết) · `lint` (rà soát) · `init` (khởi tạo hệ thống).

---

## [2026-07-06] init | Khởi tạo hệ thống "Bộ Não Thứ Hai" (lần đầu)
Tạo cấu trúc ba tầng (`raw/`, `wiki/`, `production/`), schema `CLAUDE.md`, và các file khởi tạo `wiki/index.md`, `wiki/log.md`, `wiki/tong-quan.md`.

## [2026-07-17] init | Khởi tạo lại hệ thống hôm nay — thay thế toàn bộ file schema
Thiết lập lại toàn bộ hệ thống theo yêu cầu: ghi đè `CLAUDE.md`, `wiki/index.md`, `wiki/log.md`, `wiki/tong-quan.md` bằng phiên bản mới; đảm bảo đủ các thư mục `wiki/thuc-the/`, `wiki/khai-niem/`, `wiki/tom-tat-nguon/`, `wiki/so-sanh/`, `raw/assets/`, `production/`. Wiki hiện rỗng; `raw/` chưa có file `.srt` nào — sẵn sàng nạp nguồn đầu tiên.

## [2026-07-25] update | Thêm 3 thư mục nghiệp vụ + format họp cho Query
Tạo `wiki/products/`, `wiki/customers/`, `wiki/competitors/` và ba `loai` tương ứng (`san-pham`, `khach-hang`, `doi-thu`) trong `CLAUDE.md` + `wiki/index.md`. Bổ sung mục 6.1 vào quy trình TRUY VẤN: format đầu ra "Tóm tắt 1 trang cho cuộc họp" (khung Mục tiêu / Bối cảnh / Điểm chính / Số liệu / Rủi ro / Đề xuất hành động / Câu hỏi mở, giới hạn 1 trang, vẫn trích dẫn đầy đủ, lưu ra `production/` nếu cần).

## [2026-07-27] query | Tóm tắt chi tiết bài học sách 'Cào Cào Lên Dốc' (Phạm Thành Long, flipbook long.aflip.in/caocao.html) thành 6 file Word theo Phần, lưu tại raw/sách-Thầy-Phạm-Thành-Long/

## [2026-07-27] lint | Rà soát 6 file Word tóm tắt so với 22 trang "Sổ Tay Đường Đời" gốc
Đối chiếu từng mục (bài học / chiến lược / việc cụ thể / thước đo / lời dặn). Mọi mô hình và con số đều đủ và đúng. Bổ sung 3 ý bị sót rồi build lại file: Chương 1 (lời dặn "bỏ qua bước định vị thì mọi bước sau đều trượt"), Chương 7 (tục ngữ "một nghề thì sống, đống nghề thì chết"), Chương 20 ("tiền khôn nhất là tiền vừa đẻ ra tiền, vừa làm ra điều có ý nghĩa"). Không phát hiện lỗi số liệu.

## [2026-07-27] ingest | Sách "Cào Cào Lên Dốc" — Phạm Thành Long (6 file Word trong raw/sách-Thầy-Phạm-Thành-Long/)
Tạo 17 trang mới: 1 tóm tắt nguồn ([[sach-cao-cao-len-doc]]); 2 thực thể ([[pham-thanh-long]], [[danh-thuc-su-giau-co]]); 13 khái niệm ([[bon-nac-thang-giau-co]], [[tai-san-va-tieu-san]], [[nhiet-ke-tai-chinh]], [[kim-tu-do]], [[nep-ngay-dmo]], [[diem-a-diem-b]], [[sau-cai-lo]], [[chon-ngach-5-yeu-to]], [[quy-trinh-ban-hang]], [[nam-don-bay-doanh-so]], [[doanh-nghiep-tu-van-hanh]], [[marketing-giang-luoi]], [[thuong-hieu-ca-nhan]], [[don-bay-muon-suc]], [[fan-cuong]], [[dau-tu-de-hat-nay-mam]], [[cho-di]]); 1 trang so sánh ([[bon-nac-thang-ap-vao-det-bo-duc-lan]]). Cập nhật `index.md` (mục lục nhóm theo nấc thang) và `tong-quan.md` (hiện trạng nguồn + khoảng trống dữ liệu).
Không phát hiện mâu thuẫn với nguồn cũ (wiki trước đó rỗng). Ghi rõ nguồn gốc mô hình theo Phụ lục sách: Kiyosaki (tài sản–tiêu sản, Kim Tứ Đồ), T. Harv Eker (6 cái lọ JARS). Các phần suy luận áp vào nghiệp vụ Đức Lan đều gắn nhãn "nhận định của LLM", kèm 3 câu hỏi mở cần anh Đức trả lời để thành dữ kiện.

## [2026-07-27] query | Báo cáo rà soát 2 tuần (13/07–27/07/2026) + đánh giá chiến lược
Tổng hợp từ ba nguồn dấu vết: file trong `raw/` (6 hóa đơn chính thức 00000022–00000027, 7 nháp, mẫu GDO80x16, `tai-san.xlsx`), git log hai vault (`DucLan`, `my-life`), và transcript 24 phiên Claude trong 14 ngày. Số liệu tài chính tính từ `raw/tai-san.xlsx`: tổng tài sản 5,053 tỷ — còn nợ 660 tr — tài sản ròng 4,393 tỷ; tiền mặt 0.
Ba phát hiện chính (nhận định của LLM): (1) wiki 24 trang đều về sách, ba thư mục `products/`/`customers/`/`competitors/` vẫn rỗng trong khi `raw/` có 5.090 file — hạ tầng dựng xong nhưng chưa nạp dữ liệu của chính xưởng; (2) đang ở nấc 2 nhưng tiêu thời gian vào việc nấc 3 (web/nhận diện/video) trong khi chưa đo bất kỳ chỉ số nào của [[nam-don-bay-doanh-so]]; (3) rủi ro bảo mật — mật khẩu và JWT token bị dán vào transcript ngày 21/7.
Sản phẩm: `production/bao-cao-2-tuan-2026-07-13-den-2026-07-27.md`.

## [2026-07-27] ingest | Sổ sách HKD — 26 hoá đơn bán hàng PDF + 16 hoá đơn nháp + thông báo thuế (raw/xưởng  bo Đức Lan/Sổ sách HKD/Hóa đơn bán hàng/)
Nạp nguồn kinh doanh ĐẦU TIÊN vào wiki — trước phiên này toàn bộ 24 trang wiki đều nói về một cuốn sách, ba thư mục `products/`, `customers/`, `competitors/` rỗng hoàn toàn.

**Đã đọc:** 26 hoá đơn chính thức `2C26TYY_00000001`–`00000027` (26/05/2026 → 23/07/2026), 16 hoá đơn nháp, và `Thông báo ko cấp mã.pdf`.

**Sản phẩm ra lò:** `production/bang-so-van-hanh.xlsx` — 4 sheet (Hoá đơn / Theo tuần / Theo khách / Hướng dẫn cập nhật), 225 công thức, quy ước màu đồng bộ `raw/tai-san.xlsx` (chữ xanh dương = nhập tay, chữ xanh lá = công thức, nền vàng = ô anh Đức cần điền).

**Trang mới — 7:** 5 khách hàng ([[co-huyen]], [[c-nhi]], [[c-vi]], [[hieu]], [[cty-bform]]) + 2 sản phẩm ([[gdo80x16]], [[ga90x12]]). Cập nhật `index.md` hai hạng mục Sản phẩm và Khách hàng.

**Sáu con số của 2 tuần 13/07–27/07/2026 (dữ kiện, tính từ hoá đơn):** doanh thu 38.092.500 đ · 6 đơn · 3 pháp nhân (4 tên gọi) · đơn trung bình 6.348.750 đ · chi phí CHƯA CÓ · lãi gộp CHƯA TÍNH ĐƯỢC. Doanh thu luỹ kế toàn kỳ 26/05–23/07: 158.736.500 đ / 26 đơn / 10 khách.

**Bốn phát hiện then chốt:**
1. **"cô Huyền" và "c Huyền" LÀ MỘT NGƯỜI** — cả 4 hoá đơn + 3 nháp đều ghi cùng CÔNG TY TNHH ĐỒNG PHỤC HÀ ANH, MST 0111018330, cùng địa chỉ. Đã kiểm chứng, không phải suy đoán.
2. **"c Nhi" và "c Vi" cùng một pháp nhân** — CÔNG TY TNHH LAIFUDE VINA, MST 0108137401 (mã LFD). Là hai đầu mối liên hệ, không phải hai khách. Tách hai trang wiki nhưng ghi rõ quan hệ. Hoá đơn 00000011 tên file ghi "c Vi" nhưng ô người mua ghi "C Nhi" → chưa kết luận được là một hay hai người, để thành câu hỏi mở.
3. **Hoá đơn số 00000021 bị thiếu — đã tìm ra lý do.** Cơ quan thuế ra Thông báo 262050412090 ngày 15/07/2026 từ chối cấp mã, lỗi 20019 "Chữ ký chưa được đăng ký". Đơn đó chính là nháp `C Huyền 15.7` (10.045.000 đ), được xuất lại thành hoá đơn 00000022 ngày 16/7. Không mất doanh thu, nhưng lỗi cấu hình chữ ký số chưa rõ đã xử lý dứt điểm chưa.
4. **Cty Bform vẫn chưa có hoá đơn chính thức nào tính đến 27/07/2026.** Nháp 22/7 (600 Bộ × 6.000 = 3,6 tr) ĐÃ HUỶ (anh Đức xác nhận 27/7); nháp đang dùng là 27/7 (1.200 Bộ × 6.000 = 7,2 tr) — gấp đôi số lượng, giữ nguyên giá. File nháp 22.7 giữ nguyên trong `raw/` theo quy tắc bất biến, chỉ ghi nhận việc huỷ tại trang wiki.

**Khoảng trống dữ liệu đã ghi nhận (không bịa số):** (a) hoá đơn MISA KHÔNG ghi mã mẫu dệt / khổ / màu → không nối được mẫu với khách, cột "Mẫu/Khổ" và "Màu" để trống nền vàng; (b) chưa có dữ liệu chi phí tuần → cột lãi gộp để công thức sẵn nhưng trống; (c) chưa có giá vốn của [[gdo80x16]] và [[ga90x12]] → hai trang sản phẩm để bảng giá vốn TRỐNG kèm 9 và 10 câu hỏi cụ thể.

**Mâu thuẫn số liệu cần anh Đức phân xử:** hoá đơn 00000017 là hoá đơn điều chỉnh cho 00000012 (sai đơn vị tính Bộ→Cái) nhưng ghi "điều chỉnh TĂNG 84.000". Đang tính cả hai vào doanh thu (868.000 đ cho [[c-vi]], 158.736.500 đ toàn kỳ). Nếu chỉ là sửa đơn vị tính thì phải trừ 84.000 → 784.000 đ và 158.652.500 đ.

**Ghi chú kỹ thuật:** máy không có LibreOffice lẫn Excel COM nên KHÔNG chạy được recalc để nạp giá trị đệm vào file xlsx. Đã bù bằng hai việc: (1) đặt `fullCalcOnLoad = True` để Excel tự tính lại khi mở; (2) viết script kiểm tra độc lập bằng Python — đối chiếu từng phạm vi tham chiếu, kiểm tra tổng doanh thu theo tuần khớp tổng toàn kỳ, tổng số khách/tuần khớp helper column, thứ tự sắp xếp giảm dần theo doanh thu. Tất cả đều khớp.

## [2026-07-28] update | Tự động hoá bước 3 và bước 6 của quy trình đơn hàng

Anh Đức chốt lại quy trình 7 bước và giao cho LLM đúng **hai** việc: bước 3 (ảnh cú pháp đặt bo → Excel đơn hàng) và bước 6 (nhóm Zalo "Trả hàng" → sổ thật). Các bước còn lại anh Đức tự làm, kể cả việc lên cú pháp và gửi tin nhắn Zalo. Cả hai việc chạy **khi anh gõ lệnh**, không tự động theo giờ.

**Đã dựng:**
- `tools/dh.py` — CLI duy nhất, mọi thao tác ghi Excel đi qua đây. Lệnh: `anh-moi`, `don-them`, `tra-them`, `them-khach`, `them-alias`, `mo-rong-thu-nhap`, `sua-file-don`, `soat`, `xay-tu-dien`, `ma-det`. Thêm `--thu` để chạy khô.
- `tools/tu-dien.json` — 835 mã dệt có thật (quét từ `raw/.../Thiết kế/`), 44 mã KH, 12 mã chi phí, 262 alias tên khách.
- `.claude/skills/don-hang/SKILL.md` — quy trình gọn cho mỗi phiên.
- Ba trang khái niệm: [[quy-trinh-don-hang]], [[cu-phap-dat-bo]], [[doanh-thu-that]].

**Bốn quy tắc anh Đức xác nhận 28/07/2026:**
1. Đuôi mã dệt: "Trơn"→`T`, "Kẻ"→`K`, "2 kẻ chân"→`TH`, còn lại→không đuôi + `(usb)`. Bẫy: phải kiểm "2 kẻ chân" TRƯỚC "kẻ".
2. **1 bộ = cổ + tay** → mỗi dòng "N bộ" tách thành 2 dòng; khổ tay mặc định `72x3`, kiểu tay theo kiểu của cổ.
3. Mỗi màu ghi một dòng riêng trong ô Màu sắc.
4. Thiếu khổ thì vẫn ghi đơn, ô Mẫu dệt để trống + đánh dấu `⚠ THIẾU KHỔ`.

**Phát hiện quan trọng — doanh thu thật khác số nộp thuế hơn 7 lần.** Sổ `Xưởng Dệt Bo Đức Lan 2026.xlsx` ghi doanh thu 2026 lũy kế **1.158.185.500 đ**, trong khi 26 hoá đơn chỉ có 158.736.500 đ. Anh Đức xác nhận hoá đơn **chỉ để tổng hợp tiền nộp thuế**, không phải doanh thu. Hệ quả: `production/bao-cao-2-tuan-2026-07-13-den-2026-07-27.md` và `production/bang-so-van-hanh.xlsx` dựng trên số hoá đơn → mọi con số "doanh thu" trong đó thực chất là số thuế. Đã ghi cảnh báo tại [[doanh-thu-that]].

**Phẫu thuật sheet THU NHẬP (chạy một lần).** Sheet có 31 khách kín chỗ ở r3–r33, ô tổng r34 = `SUM(x3:x33)`, và **13 công thức bên ngoài** trỏ thẳng vào r34 (`LỢI NHUẬN!B4..M4` và `CHI PHÍ!Q5`). Không dời thì không thêm được khách mới, mà thêm sai thì doanh thu khách mới **biến mất khỏi bảng lãi lỗ**. Đã dời khối tổng xuống r60, nới vùng cộng thành r3:r59 (chừa 26 chỗ), trỏ lại đủ 13 công thức. Kiểm chứng: mô phỏng lại toàn bộ công thức bằng Python, doanh thu 7 tháng và tổng năm khớp **tuyệt đối** với giá trị Excel đang cache, không lệch một đồng.

**Ba lớp an toàn khi ghi:** sao lưu trước mỗi lần ghi (giữ 30 bản trong `production/don-hang/sao-luu/`); chặn khi file đang mở trong Excel (dò file khoá `~$`); không đoán bừa — mã dệt lạ hoặc tên khách khớp mờ dưới 85% thì không ghi, chỉ cảnh báo. Ngưỡng 85% chọn có căn cứ: ở mức 72% thì "Mai Liên" bị khớp sai thành "C Hà Liên".

**Chống trùng hai lớp cho đơn hàng:** SHA1 của ảnh (mỗi ảnh đọc đúng một lần vĩnh viễn) + khoá nghiệp vụ `ngày + mã KH + mã dệt + màu + SL`. Đã kiểm: chạy lệnh hai lần liên tiếp thì lần hai báo 0 dòng mới.

**Sửa file đơn hàng 2026:** đổi tên sheet thành `Đơn hàng 2026`, xoá khối tổng lỗi `#REF!` đang chắn giữa vùng dữ liệu ở H6:J9, dựng lại khối tổng ở N4:P11 bằng `SUMIF` ngoài vùng dữ liệu, thêm cột L `Mã KH` để nối được với sổ thật.

**Cú pháp đặt bo — hoá ra là ảnh chụp tin nhắn Zalo, không phải chữ viết tay.** Hai ảnh đầu tiên rất nhỏ (339×109 và 552×201 px) nên chỉ tốn ~150–250 token/ảnh, rẻ hơn nhiều so với dự tính ban đầu (1.500 token).

**Việc còn treo:** (a) sổ trả hàng dừng ở 18/07, còn 10 ngày chưa vào sổ; (b) đơn Bform 28/7 thiếu khổ, cần anh Đức điền; (c) `Ga50x12` và `Ga80x9` trong sổ cũ vẫn không có file thiết kế nào; (d) Ms59 vẫn chưa rõ của khách nào.

## [2026-07-28] ingest | Nhóm Zalo "TRẢ HÀNG" 18–27/07 → sổ thật

Lần đầu chạy bước 6 của [[quy-trinh-don-hang]]. Đọc nhóm Zalo "❌: 📔 TRẢ HÀNG 💵💵💵" qua Chrome, lấy các lần trả hàng từ mốc 18/07 tới nay.

**Kết quả:** ghi **18 dòng, tổng 88.661.500 đ** vào `production/Xưởng Dệt Bo Đức Lan 2026.xlsx`, sheet `TỔNG HỢP` khối TRẢ HÀNG (hàng 237–254). Sổ tăng từ 236 lên 254 dòng; doanh thu 2026 từ 1.158.185.500 đ lên **1.246.847.000 đ**, tháng 7 từ 154.496.500 đ lên **243.158.000 đ**. Chống trùng loại đúng 3 dòng ngày 18/07 đã có sẵn; chạy lại lần hai loại sạch cả 21 dòng.

**Hai khách mới phải thêm vào sổ:** `bform` = Cty Bform, `hieu` = Hiếu. Trước đó phải mổ sheet `THU NHẬP` một lần — 31 khách kín chỗ r3–r33, ô tổng r34 bị 13 công thức ngoài trỏ vào. Đã dời khối tổng xuống r60, nới vùng cộng r3:r59, trỏ lại đủ 13 công thức. Mô phỏng lại toàn bộ: doanh thu 7 tháng và tổng năm khớp tuyệt đối trước/sau khi mổ.

**Sổ ĐÃ THIẾU 2 lần trả hàng ngày 18/07** mà trước nay không ai biết: c Tuấn Huyền 947.500 đ và c Hằng 975.000 đ. Nếu không đọc lại Zalo thì hai khoản này mất hẳn.

**Ba lỗi tự tìm ra và sửa trong phiên:**
1. `anh-moi` chạy lần hai vẫn báo còn ảnh cần đọc — file trạng thái lưu hash rút gọn 10 ký tự nhưng so bằng hash đầy đủ 40 ký tự. Hậu quả nếu để sót: mỗi lần chạy đọc lại toàn bộ ảnh cũ, tốn token vô ích.
2. `them-khach` báo "chưa mở rộng THU NHẬP" dù đã mở rộng — dùng "D34 rỗng" làm dấu hiệu, nhưng r34 bị chính khách mới đầu tiên chiếm chỗ. Đổi sang nhận diện bằng sự có mặt của khối tổng ở r60.
3. Regex mã KH chỉ cho chữ thường, trong khi sổ có sẵn mã viết hoa `Nhungth`.

**Một báo động giả cần ghi lại để không lặp:** phép đối chiếu mã KH ban đầu phân biệt hoa/thường nên báo `Nhungth` bị rơi 2,6 tr khỏi `THU NHẬP`. Thực tế **SUMIFS của Excel KHÔNG phân biệt hoa/thường** — sheet Code ghi `Nhungth`, THU NHẬP ghi `nhungth`, vẫn cộng đúng. Đã sửa `soat` so khớp hạ chữ thường và thêm hẳn phép kiểm "mã KH có giao dịch nhưng thiếu dòng THU NHẬP → tiền không lên LỢI NHUẬN".

**Phát hiện lớn — nhóm CV Xưởng Bo là nguồn tốt hơn ảnh.** Chi tiết ở [[cu-phap-dat-bo]]. Hai hệ quả: (a) quy ước "khổ tay mặc định 72x3" là SAI, Bform dùng `Ta75x3`; (b) mã `Ms<n>` thật đã tới **Ms81** trong khi script cấp từ Ms61 nên hai đơn vừa ghi (Ms61 Hoàng Giang, Ms62 Bform) mang mã không đúng thực tế. Anh Đức quyết: vẫn đọc từ ảnh, việc lệch mã Ms để xử lý sau.

**Bước 3 cũng chạy trong phiên:** ghi 4 dòng (2 đơn) vào `Tong-hop-don-hang-Xbo-Duc-Lan-2026.xlsx` từ 2 ảnh trong `raw/xưởng  bo Đức Lan/Đơn hàng/`. Ảnh là ảnh chụp tin nhắn Zalo, rất nhỏ (339×109 và 552×201 px) nên chỉ tốn ~150–250 token/ảnh.

## [2026-07-28] lint | Đính chính mục ingest cùng ngày — 2 dòng trả hàng bị ghi trùng

Anh Đức phát hiện và báo. Hai điều mục ingest phía trên ghi SAI:

**1. KHÔNG có chuyện "sổ thiếu 2 lần trả hàng ngày 18/07".** Sổ đã có sẵn đủ 5 dòng ngày 18/07 tại hàng 232–236. Khi kiểm tra, chỉ nhìn 3 dòng cuối (234–236) rồi kết luận sổ chỉ có 3 dòng — sai. Hai dòng r232 (`huyen`, 947.500 đ) và r233 (`hangvp`, 975.000 đ) vẫn nằm đó từ trước.

**Hậu quả:** đã ghi thêm 2 dòng trùng ở r237–r238, cộng khống **1.922.500 đ** vào doanh thu tháng 7. Đã xoá bằng lệnh mới `dh.py xoa-tra 237 238`. Số đúng sau khi sửa: tháng 7 = **241.235.500 đ**, cả năm 2026 = **1.244.924.500 đ** (không phải 243.158.000 và 1.246.847.000 như mục trước).

**Nguyên nhân gốc — khoá chống trùng quá chặt.** Khoá cũ gồm cả nội dung: `ngày + mã KH + nội dung + thành tiền`. Cùng một lần trả hàng nhưng anh Đức viết trong sổ và viết trên Zalo khác nhau — `xanh biển 150b` so với `xanh biển 150 bộ`, `bo áo khoác 4.5kg + trắng 110 cổ` so với `bo áo khoác sz90: 53 + sz50: 25 = 4,5kg + trắng 110 cổ`. Khoá không khớp nên lọt. Đã đổi khoá thành `ngày + mã KH + thành tiền`, bỏ hẳn nội dung. Chạy lại kiểm chứng: cả 21 dòng đều bị loại đúng.

**2. Khối tổng sheet THU NHẬP đặt sai chỗ.** Việc dời khối tổng xuống r60 (chừa 26 hàng trống cho khách mới) khiến hàng tổng cách dòng khách cuối tận 24 hàng trống — anh Đức mở file ra tưởng mất hàng tổng. Công thức vẫn đúng nhưng bố cục không dùng được.

Đã sửa cách khác: khối tổng luôn nằm **ngay dưới dòng khách cuối cùng**. Khách mới chiếm đúng hàng đang chứa khối tổng, rồi đẩy khối tổng xuống 1 hàng và trỏ lại 13 công thức ngoài (`LỢI NHUẬN!B4..M4`, `CHI PHÍ!Q5`). Thêm lệnh `dh.py gon-thu-nhap` để kéo khối tổng về sát dữ liệu. Hiện khối tổng ở **r36** (`=SUM(D3:D35)`), ngay dưới `Hiếu` ở r35; hàng cộng theo quý ở r37.

**Bài học ghi lại:** khi kiểm tra một ngày đã có trong sổ hay chưa, phải quét TOÀN BỘ các dòng của ngày đó, không được suy từ vài dòng cuối. Và với sổ tiền, khoá chống trùng nên dựa vào các trường KHÔNG do người gõ tự do (ngày, mã, số tiền), tránh trường mô tả.

## [2026-07-28] lint | Dọn hàng trống khối TRẢ HÀNG + đồng bộ sheet THU NHẬP

Anh Đức yêu cầu dọn nốt hai chỗ còn dở sau lần đính chính ở trên.

**1. Xoá hẳn hàng trống r237–r238.** Sau khi `xoa-tra` xoá 2 dòng ghi trùng, hai hàng đó để trống giữa vùng dữ liệu. Đã thêm lệnh `dh.py don-tra` dồn khối TRẢ HÀNG lên: 248 dòng dữ liệu nay nằm liền mạch ở r5–r252, không còn hàng trống ở giữa.

**KHÔNG dùng `delete_rows`** — lý do phải ghi lại: cột `A` có công thức `=MONTH(B)` trải sẵn tới hàng 637, và khối CHI PHÍ (`L–P`) nằm **cùng hàng nhưng hoàn toàn độc lập** với khối TRẢ HÀNG. Xoá cả hàng sẽ kéo lệch cả hai. Nên `don-tra` chỉ dịch dữ liệu trong đúng 4 cột `B–E`. Đã kiểm chứng: khối CHI PHÍ giữ nguyên vị trí.

**2. Đồng bộ sheet THU NHẬP.** Hai lỗi:
- **STT lộn xộn:** r31=30, r32=31, r33=`'29'` (kiểu CHUỖI chứ không phải số), r34=32, r35=33. Đã đánh lại liền mạch 1–33, tất cả là số nguyên.
- **Định dạng dòng Cty Bform (r34) sai nặng:** chữ xanh trên nền cam ở cột tháng, chữ vàng trên nền đỏ ở cột tổng năm. Nguyên nhân: r34 **trước đây chính là hàng TỔNG** (có định dạng nổi bật); khi thêm khách mới vào đúng hàng đó thì giá trị bị ghi đè nhưng định dạng cũ vẫn còn.

Đã thêm lệnh `dh.py dong-bo-thu-nhap`: lấy một dòng khách sạch làm mẫu rồi chép nguyên `StyleArray` sang toàn bộ vùng khách, hàng TỔNG và hàng cộng theo quý. Phải chép cả StyleArray chứ không dựng `Font()` mới — màu chữ trong sổ dùng theme/indexed color, dựng font mới sẽ làm mất màu gốc.

**Kiểm chứng:** tiền không đổi sau cả hai thao tác — cả năm **1.244.924.500 đ**, tháng 7 **241.235.500 đ**. `soat` báo không thấy vấn đề.

## [2026-07-28] lint | Lỗi công thức gốc làm mất doanh thu mã `giang` — đã sửa

Anh Đức phát hiện mã `giang` (c Giang, Thanh Hóa) bị thiếu doanh thu. Truy ra **lỗi có sẵn trong sổ từ trước**, không phải do lần nhập này.

**Bệnh gốc:** cột `A` (tháng của khối TRẢ HÀNG) và cột `L` (tháng của khối CHI PHÍ) dùng công thức `=MONTH(B)` trải sẵn xuống tận hàng 637 và 365. Ở các hàng chưa có dữ liệu, ô ngày rỗng nên `MONTH(0)` trả về **1** — sinh ra **367 số 1 rác ở cột A** và **270 ở cột L**.

**Vì sao mất tiền:** sheet `THU NHẬP` có **116 ô** dùng dạng `SUMIFS(..., $A:$A, lookup(D$2, $A:$A))` thay vì so trực tiếp. Hàm `LOOKUP` đòi vector tra cứu phải **sắp xếp tăng dần**; đám số 1 rác ở đuôi cột A phá vỡ điều đó, nên `LOOKUP` chạy tìm kiếm nhị phân trên vector không sắp xếp và cho **kết quả không xác định**. Mã `giang` chỉ có đúng **một** giao dịch (14/04/2026, "cam, đỏ", 30.000.000 đ) nên khi cột tháng 4 tra sai là mất trắng cả dòng.

**Đã sửa** bằng lệnh mới `dh.py chuan-hoa-cong-thuc`:
- 976 ô cột tháng: `=MONTH(B)` → `=IF(B="","",MONTH(B))` — hết số 1 rác, vẫn giữ sẵn công thức cho hàng tương lai.
- 116 ô SUMIFS: bỏ `lookup()`, dùng dạng phẳng `SUMIFS(..., $A:$A, D$2)`. Ngắn hơn và đúng vì header tháng ở hàng 2 vốn đã là **số nguyên** (không phải chuỗi như nghi ban đầu).

Cũng sửa `dh.py` chỗ ghi dòng mới quá vùng công thức: nay bù bằng dạng `IF` thay vì `=MONTH(B)`.

**Kiểm chứng bằng mô phỏng SUMIFS trên bản copy:** `c Giang` ra đúng **30.000.000 đ** ở tháng 4; tổng theo từng khách cộng lại khớp tuyệt đối với tổng thô ở cả 7 tháng và cả năm (**1.244.924.500 đ**). Số ô công thức từng sheet không đổi.

**Bài học:** công thức trải sẵn xuống vùng trống là bẫy im lặng — `MONTH` của ô rỗng ra 1 chứ không ra rỗng. Và không dùng `LOOKUP` để so tháng khi đã có `SUMIFS` so trực tiếp; `LOOKUP` trên vector không sắp xếp hỏng âm thầm, không báo lỗi.

## [2026-07-28] query | Báo cáo 2 tuần 14/07–28/07 dựng lại trên SỐ THẬT — thay thế bản 13/07–27/07

Bản báo cáo trước lấy doanh thu từ hoá đơn (số nộp thuế) nên sai nguồn theo [[doanh-thu-that]]. Bản mới tính trực tiếp từ khối TRẢ HÀNG và CHI PHÍ của sổ thật.

**Số thật 14/07–28/07:** doanh thu **145.751.500 đ** · 30 lần trả hàng · **16 khách** · trung bình 4.858.383 đ/lần · chi phí ghi nhận **180.000 đ** (1 dòng). So với bản cũ dựng trên hoá đơn (38.092.500 đ / 6 đơn / 3 khách) thì chênh 3,8 lần doanh thu và 5,3 lần số khách — mọi kết luận cũ về "6 khách im lặng" và "tập trung rủi ro 71%" đều là ảo ảnh do nhìn nhầm nguồn.

**Cả năm 2026 (7 tháng):** doanh thu 1.244.924.500 đ · chi phí ghi nhận 409.568.000 đ. Tháng 7 là tháng bận nhất năm (54 lần trả hàng, 241.235.500 đ, còn 3 ngày mới hết tháng).

**Ba phát hiện chính (nhận định của LLM):**
1. **Sổ chi phí bị bỏ hoang.** 248 dòng trả hàng so với 91 dòng chi phí; tháng 5 có 25 dòng trả hàng nhưng đúng 1 dòng chi phí. Sợi cả năm chỉ ghi 3 lần (13,7% doanh thu, ngành thường 40–55%); lương nhân viên cả năm 13.992.000 đ trong khi riêng lương c Thu tháng 5 đã 4.500.000 đ; khấu hao 0 dòng dù có 10 máy. → Con số chênh 835.356.500 đ KHÔNG phải lợi nhuận.
2. **Khối THU TIỀN (cột G–J) chưa dùng một dòng nào** → không biết ai còn nợ bao nhiêu. Mâu thuẫn với bảng tài sản: sổ chênh 835 tr nhưng ngân hàng 0 đồng, còn nợ 660 tr. Nhận định: tiền có thể đang nằm ở công nợ khách chưa thu.
3. **Trộn mua tài sản vào chi phí** — mục `máy dệt` 87.000.000 đ ghi thẳng vào chi phí thay vì khấu hao, làm méo đường lợi nhuận theo tháng.

**Đánh giá nấc thang cập nhật:** với số thật, anh Đức đang ở **chân nấc 3** (không phải nấc 2 như bản cũ kết luận), nhưng nền nấc 1 bị khuyết ở khâu đo tiền.

Sản phẩm: `production/bao-cao-2-tuan-2026-07-14-den-2026-07-28.md`.


## [2026-07-29] query | Sắp xếp lại Bucket List theo 4 tầng + đánh giá đối chiếu thực trạng

**Việc 1 — sắp xếp bảng.** `production/Bucket List - Những việc muốn làm trong đời.xlsx`
xếp lại 40 mục theo thứ tự ưu tiên anh Đức đưa: **Tôi là… (10) → Tôi xây dựng/tạo ra… (11)
→ Tôi hoàn thành… (15) → Tôi sở hữu… (4)**. Đánh số chạy 1–40, mỗi nhóm chừa 3 dòng trống,
giữ font Times New Roman của bản gốc. Bản gốc đã sao lưu ra scratchpad.

Vài quyết định phân loại: "mỗi năm 1 huy chương FM" → tầng *Tôi là* (cam kết lặp lại, không
phải mốc một lần); "nghỉ 60 ngày xưởng vẫn chạy" → tầng *Xây dựng* (phép thử hệ thống);
"hoàn thành cuốn sách đầu tiên" → tầng *Xây dựng* (giá trị để lại, dù chữ "hoàn thành" nằm
trong câu).

**Việc 2 — đánh giá khách quan.** Đối chiếu bảng với sổ thật và `raw/tai-san.xlsx`.
Sản phẩm: [[danh-gia-bucket-list]].

**Năm khoảng cách chính (nhận định của LLM):**
1. Mục tiêu 100 tỷ lơ lửng vì chưa biết biên lãi thật — xem [[doanh-thu-that]].
2. Doanh thu 2,13 tỷ/năm → 100 tỷ/năm là ×47 lần, cần +47%/năm suốt 10 năm; gia công B2B
   biên mỏng gần như không đạt nếu không đổi mô hình.
3. Quỹ thời gian: riêng các cam kết định kỳ trong bảng đã ~29 h/tuần, cộng điều hành xưởng
   50–60 h/tuần → không còn chỗ cho YouTube + sách + HSK4.
4. Tầng "Sở hữu" có 3/4 mục là **tiêu sản** theo [[tai-san-va-tieu-san]].
5. Định vị lệch nấc: theo tài sản ròng 4,393 tỷ là **nấc 3**; theo tài sản sinh dòng tiền
   (≈ 0) vẫn là **nấc 1** — [[bon-nac-thang-giau-co]].

**Con số đáng nhớ:** bỏ đất ra, máy 580 tr trừ nợ 660 tr = **âm 80 triệu**.

**Bốn mục bảng đang thiếu:** trả hết 660 tr nợ · người thay ở xưởng · biên lợi nhuận (không
chỉ doanh thu) · cho đi định kỳ (mới 1/40 mục).

**Định hướng chốt:** 12 tháng tới chỉ làm 3 mục — (1) lắp hai đồng hồ chi phí + công nợ và
ra giá vốn 1 mét bo, (2) HM T10/2026 → FM T3/2027, (3) trả xong nợ xã hội 200 tr. Hoãn
YouTube 100.000 USD (0 video sau 2 lần thử). Chèn bậc thang giữa cho các mục lớn — hiện chỉ
6/40 mục (15%) có mốc thời gian.

## [2026-08-20] update | he-thong-content | Dựng bộ "Một ngày làm content xưởng bo": SOP + checklist + lịch 28 ngày + kho 100 ý tưởng + guideline social; agent dao-dien-28ngay + lệnh /kich-ban-ngay, /offload, /kich-ban-dung; tools/offload_content.py; 3 trang wiki/products.

## [2026-08-21] query | Tinh chi phi nguyen lieu thang 7 (~87,56 tr) + luu cong thuc dinh muc -> khai-niem/chi-phi-nguyen-lieu

## [2026-08-21] query | Tinh chi phi NVL T1-T8/2026 tu Google Sheet (~652,09tr = dinh muc 474,6tr + gan 177,5tr); ghi vao sheet CHI PHI (dong Soi/Nhuom/Do, tach 42/23/3) theo lenh anh Duc

## [2026-08-22] ingest | So sach: them 17 don tra hang (13-21/8, +52.948.500d) + 6 khoan chi phi (10-18/8, +54.216.571d) tu Zalo vao Google Sheet TONG HOP

## [2026-08-22] query | Phân tích kênh YouTube "Rib collar cuff manufacturer" @Andy88330 (Yinmei Textile) — đối thủ CÙNG NGÀNH bo cổ/bo tay — qua 2 agent + tự phân tích audio: 30 video, 19 sub, viral MAY RỦI (2 clip jacquard 30k/28.8k view = 77% nhưng 0 like/0 comment; median 318). Bài học: hoa văn+tiêu đề sạch+ngắn+hook chữ-to; tránh nhét SĐT vào tiêu đề, 30/30 không tag, khoe vải rời, bỏ lơ comment hỏi mua. -> trang doi-thu yinmei-rib-collar + sản phẩm production/content/phan-tich-yinmei-va-goi-y-shorts-2026-08-22.md.

## [2026-08-23] query | Báo cáo tháng 23/07–23/08/2026 (thực tế + đánh giá + cố vấn)

Tổng hợp từ log (20 mục), sổ thật (đến 30/07), git log, ~98 phiên Claude, và các thư mục
`production/content` · `production/dmo` · `tools/` · `.claude/`.

**Tiến bộ chính (dữ kiện):** đã lắp "đồng hồ giá vốn" — [[chi-phi-nguyen-lieu]] (68.000 đ/kg
gộp, 1 bộ = 2.288 đ NL), tính được chi phí NVL T1–T8 ≈ 652 tr; dựng 3 hệ thống lớn (đo tiền,
nếp ngày DMO, content bán hàng) với 7 script, 7+ skill, agent `dao-dien-28ngay`, 3 lệnh;
phân tích đối thủ Yinmei; Bucket List 4 tầng + mô hình 6 lọ.

**Ba phát hiện chính (nhận định):** (1) đồng hồ CÔNG NỢ (khối THU TIỀN) — việc số một tháng
trước — vẫn chưa lắp sau nguyên tháng; (2) mở nhiều hệ thống mới hơn là đóng: content/DMO/
đối thủ dựng xong chưa chạy ra kết quả (0 video đăng, DMO mới 3 ngày); (3) nhịp làm việc dồn
toa — 63/98 phiên rơi vào 5 ngày 19–23/08.

**Cố vấn:** đừng xây thêm; bắt 3 hệ thống đã có nhả ra 3 con số — 1 biên lãi gộp thật · 4
video đăng · 14 ngày DMO liên tục; và lắp nốt đồng hồ công nợ.

Sản phẩm: `production/bao-cao-thang-2026-07-23-den-08-23.md`.

## [2026-08-28] query | Biên lợi nhuận + lãi từng mặt hàng bo (T3–T7) → trang [[bien-loi-nhuan-bo]]

Tính từ Google Sheet "Xưởng Dệt Bo Đức Lan 2026" (tab LỢI NHUẬN/CHI PHÍ). Biên lũy kế T3–T7
**≈ 43,2%** sau khi làm sạch chi phí. Lãi từng mặt hàng (chi phí đầy đủ ~99.756 đ/kg): bộ 44,0%
(lãi ~2.642/cái) · cạp 23,7% · gấu 21,4% · hàng cân 20,2%. Phát hiện: **bộ gánh lãi cho cả xưởng**
(bán 178k/kg) trong khi cạp/gấu/hàng cân chỉ bán ~125–131k/kg → biên mỏng.

**Ghi vào sheet (theo lệnh anh Đức):** tách "sửa chữa xưởng" (gác xép + điều hòa = 88,71 tr, T4–T6)
ra khỏi chi phí vận hành; **khấu hao gộp 8 năm = 924.063 đ/tháng** từ T4/2026, ghi vào ô Khấu hao
(dòng 12 tab CHI PHÍ) cho T4→T8; dòng "Sửa chữa" cũ đưa ra ngoài bảng (dòng 29) để không tính đúp.
Tổng tiền & tab LỢI NHUẬN tự cập nhật (đều là công thức); đã kiểm chứng lại số. Kết nối googlesheets
(alias `hn`) qua Composio lần đầu trong phiên này.

## [2026-09-02] ingest | Footage content xưởng 04/08 (thử 1 ngày) → trang [[footage-xuong-2026-08-04]]: 13 ảnh (bo cam nhiều biến thể + bo cổ polo thành phẩm + bảng màu + cân/máy dệt), mục lục footage để dựng content; cập nhật index.md thêm mục con "Footage content xưởng".

## [2026-09-02] ingest | Footage content xưởng 01-30/08 + 01/09 (29 ngày còn lại, tiếp bản mẫu 04/08) → 29 trang [[footage-xuong-2026-08-xx]] trong tom-tat-nguon/. Tổng 30 ngày, 175 mục (ảnh+video). Điểm đắt: 19/08 (bộ hero bo màu ngoài trời), 22/08 (14 video máy dệt chạy). Screenshot đơn/biên lai/sổ tay đánh dấu "nội bộ — không đăng"; kiện có SĐT/tên khách ghi "che trước khi đăng". Cập nhật index.md liệt kê đủ 30 ngày.

## [2026-09-02] update | kich-ban-dung | Bo cổ áo polo là gì? (Ngày 1/28, nhóm KT) · 10 clip/ảnh thật (video máy dệt 22/08 + hero bo 19/08 + macro bo 08/08 + bảng màu/bo cổ 04/08) · giọng AI (edge-tts vi-VN-NamMinh) · short dọc 9:16 44.7s, phụ đề cháy chữ nhấn cam. Thiếu: video kéo giãn động (Shot 5) + anh Đức talking-head CTA (Shot 7). Xuất: production/content/dung/2026-09-02-bo-co-polo-la-gi.mp4 + 3 gói đăng. Liên hệ [ĐIỀN] chờ anh Đức điền SOP.

## [2026-09-04] ingest | Footage content xưởng 03/09 (bó bo Trắng 100/ya 100 + biên lai NCC nội bộ) & 04/09 (đống vải bo xanh ngọc) → 2 trang footage-xuong-2026-09-03/04 trong tom-tat-nguon/; cập nhật index.md

## [2026-09-07] ingest | Footage content xưởng 07/09 (bó bo trắng + navy "81 bộ" + màn hình máy dệt) → footage-xuong-2026-09-07; cập nhật index.md

## [2026-09-08] ingest | Footage content xưởng 08/09 (kho bó bo cam/navy + máy dệt/cuộn sợi + đơn M C Hằng + vải trắng) → footage-xuong-2026-09-08; cập nhật index.md

## [2026-09-09] ingest | Footage content xưởng 09/09 (kiện Viettel + kho bó bo + 7 chứng từ hợp đồng/đơn/biên bản Bform, đánh dấu nội bộ) → footage-xuong-2026-09-09. 2 ủy nhiệm chi XBO T8 không lưu. my-life 9/9 giữ IMG_6743 (ghi chú DMO của anh Đức)

## [2026-09-10] ingest | Footage xưởng 10/9: 2 kiện bo thành phẩm đóng gói theo đơn (IMG_6754, IMG_6760). Nguồn: footage-content/2026-content-xuong-bo

## [2026-09-12] ingest | Footage xuong 12/9: chuoi soi->may det->bo->dong goi (10 anh+3 video). Nguon: footage-content/2026-content-xuong-bo
## [2026-09-13] ingest | Footage xuong 13/9: 3 kien bo thanh pham dong goi theo don. Nguon: footage-content/2026-content-xuong-bo

## [2026-09-14] ingest | Footage xuong 14/9: 2 kien bo thanh pham dong goi. Uy nhiem chi tien dien T8 (11.788.455d) khong luu anh. Nguon: footage-content/2026-content-xuong-bo

## [2026-09-15] ingest | Footage xuong 15/9: 2 kien bo dong goi + 1 kien gui khach. Nguon: footage-content/2026-content-xuong-bo

## [2026-09-16] ingest | Footage xuong 16/9: toan canh xuong (hero) + 4 kien bo dong goi. Nguon: footage-content/2026-content-xuong-bo

## [2026-09-17] ingest | Footage xuong 17/9: chuoi soi/vai->may det->bo->dong goi (8 anh) + chung tu noi bo. Nguon: footage-content/2026-content-xuong-bo

## [2026-09-18] ingest | Footage xuong 18/9: 1 kien bo (160 bo). Nguon: footage-content/2026-content-xuong-bo
## [2026-09-19] ingest | Footage xuong 19/9: 2 kien bo. Nguon: footage-content/2026-content-xuong-bo
## [2026-09-20] ingest | Footage xuong 20/9: bo dong goi + cho hang giao + co bo. Nguon: footage-content/2026-content-xuong-bo
## [2026-09-21] ingest | Footage xuong 21/9: bo nhieu mau + vai bo ke soc. Nguon: footage-content/2026-content-xuong-bo

## [2026-09-23] ingest | Định lượng Thầy Lương — bo Tím than kẻ Cam (ảnh ghi tay) → trang [[dinh-luong-thay-luong-tim-than-cam]] trong tom-tat-nguon/. Ảnh lưu tại raw/xưởng  bo Đức Lan/Định lượng/. Cập nhật index.md.

## [2026-09-23] update | Thầy Lương là khách hàng (không phải thợ nhuộm nội bộ) — tạo trang [[thay-luong]] trong wiki/customers/, kèm ví dụ tính nguyên liệu cho đơn 4500 bộ áo khoác + 4500 bộ áo hè (anh Đức xác nhận số đúng): ≈693,86kg tím than + ≈129,29kg cam. Cập nhật liên kết ở [[dinh-luong-thay-luong-tim-than-cam]] và index.md.

## [2026-09-22] ingest | Footage xuong 22/9: 1 kien bo. Nguon: footage-content/2026-content-xuong-bo
## [2026-09-23] ingest | Footage xuong 23/9: ghi tinh soi don a Truong + may det + 2 kien bo. Nguon: footage-content/2026-content-xuong-bo
## [2026-09-24] ingest | Footage xuong 24/9: 2 kien bo dong goi. Nguon: footage-content/2026-content-xuong-bo

## [2026-09-25] ingest | Footage xuong 25/9: 1 kien bo + phieu gui hang nha xe. Nguon: footage-content/2026-content-xuong-bo

## [2026-09-26] ingest | Footage xuong 26/9: 3 kien bo dong goi. Nguon: footage-content/2026-content-xuong-bo

## [2026-09-27] ingest | Footage xuong 27/9: mau vai bo + 3 kien bo dong goi. Nguon: footage-content/2026-content-xuong-bo

## [2026-09-28] ingest | Footage xuong 28/9: chuoi soi->may det->bo->kho (5 anh + video mau mau). Nguon: footage-content/2026-content-xuong-bo

## [2026-09-29] ingest | Footage xuong 29/9: 1 kien bo (no/tron). Nguon: footage-content/2026-content-xuong-bo
## [2026-09-30] ingest | Footage xuong 30/9: 3 kien bo dong goi phan size. Nguon: footage-content/2026-content-xuong-bo

## [2026-10-01] ingest | Footage xuong 1/10: 1 kien bo. Nguon: footage-content/2026-content-xuong-bo

## [2026-10-02] ingest | footage xuong 02/10 (3 anh: dong kien, don Vuong 100 bo)

## [2026-10-03] ingest | footage xuong 03/10 (5 anh: mau bo ke, bang mau, don moi Ms336 a Nghia 300 bo)

## [2026-10-05] ingest | footage xuong 05/10 (1 anh: kien bo dong tui)

## [2026-10-06] ingest | footage xuong 06/10 (3 kien bo: navy ke trang, xanh la ke 530 bo)

## [2026-10-07] ingest | footage xuong 07/10 (1 kien bo cam 90)

## [2026-10-08] ingest | footage xuong 08/10 (1 anh: can bao hang)

## [2026-10-09] ingest | footage xuong 09/10 (1 anh: may det dang chay)
## [2026-10-10] ingest | footage xuong 10/10 (1 kien bo do do 200 bo)

## [2026-10-11] ingest | footage xuong 11/10 (4 anh: dong kien, can, giao nhieu don)

## [2026-10-12] ingest | footage xuong 12/10 (6 anh: gom nhieu don, dong kien+bao)

## [2026-10-13] ingest | footage xuong 13/10 (4 anh: mau bo phoi vien + may det)

## [2026-10-14] ingest | footage xuong 14/10 (6 anh+1 video: dong bao, can, giao hang lon)

## [2026-10-15] ingest | footage xuong 15/10 (2 kien bo ke do-trang, cam)

## [2026-10-16] ingest | footage xuong 16/10 (9 anh: can, dong bao, giao hang - don Co Tuan Huyen)

## [2026-10-17] ingest | footage xuong 17/10 (5 anh: kien bo xanh la 220 bo + mau bo)

## [2026-10-18] ingest | footage xuong 18/10 (1 mau bo xanh la vien trang)

## [2026-10-19] ingest | footage xuong 19/10 (4 anh: soi do/hong, mau bo, kien+bao) + bo sung kien bo 18/10

## [2026-10-20] ingest | footage xuong 20/10 (1 kien bo 600 co)
## [2026-10-21] ingest | footage xuong 21/10 (32 anh: can + giao hang lon, mau bo, nha xe Van Anh)

## [2026-10-22] ingest | footage xuong 22/10 (don moi Cty May Bonita, phieu xuat kho, so cong no, may det)
## [2026-10-23] ingest | footage xuong 23/10 (6 kien bo thanh pham, don xam 350 bo)

## [2026-10-26] ingest | footage xuong 26/10 (kien bo + don moi Ms393 ao khoac do ke 250 cai)

## [2026-10-28] ingest | footage xuong 28/10 (4 kien bo thanh pham: cam ke, navy neon, do do)

## [2026-10-29] ingest | footage xuong 29/10 (1 kien bo navy ke + xanh la + cam)

## [2026-10-30] ingest | footage xuong 30/10 (1 bo xanh duong dong goi)

## [2026-10-31] ingest | footage xuong 31/10 (mau bo xam + kien bo do-trang Sz34/36 x500)

## [2026-11-02] ingest | footage xuong 02/11 (4 anh: kien bo nhieu mau + mau bo)

## [2026-11-03] ingest | footage xuong 03/11 (2 kien bo: tim than 500, cam 115, trang 50 co)

## [2026-11-04] ingest | footage xuong 04/11 (1 chong kien bo hong/xam/do)

## [2026-11-05] ingest | footage xuong 05/11 (6 anh): bang dat ao + duyet mau mau; kien bo trang ke/navy ke/xanh duong/xanh ngoc (can thanh pham)

## [2026-11-06] ingest | footage xuong 06/11 (4 anh): may det chay + mau cam/navy + kien bo den T10; ghi nhan tien dien T10 12.751.401d

## [2026-11-15] ingest | footage xuong 08-12/11 (5 ngay, 44 anh): may det + soi + nhieu don dong kien (500 co, 500 bo, 100 bo, 150 bo), don C Hiep 100 doi bo tay, giao hang Green Van; chi phi XBO T10 (11,44tr + 8,418tr) + khoan gieng 1tr

## [2026-11-16] ingest | footage xuong 16/11 (5 anh): mau do + kien navy ke (don 500 S256:100 S234:200) + cam + do (Day 110/Do 100); trang so doanh thu-cong no

## [2026-11-17] ingest | footage xuong 17/11 (7 anh): may det van hanh + kho kien bo navy/den/do + don 40 doi bo; giao hang len xe tai

## [2026-11-18] ingest | footage xuong 18/11 (3 anh): kien bo navy ke + xanh reu (don 90 bo, Cau 100/Co+tay 100)

## [2026-11-19] ingest | footage xuong 19/11 (1 anh): chong kien bo den/do dong goi cho giao

## [2026-11-20] ingest | footage xuong 20/11 (1 anh): chong kien bo den/do dong goi trong kho

## [2026-11-21] query | Tinh + ghi chi phi NVL (soi/nhuom/do) T8-T11/2026 vao Google Sheet CHI PHI

Boc san luong khoi TRA HANG T8-T11 tu ban song Google Sheet (skill `chi-phi-nvl`), tinh gia von
dinh muc (soi 42k + nhuom 23k + do 3k = 68k/kg). Quy uoc anh Duc chot: dong ghi "bo" = bo thuong
(ke ca "ao khoac ... bo" cua hungt/huyen/luong); chi dong quy ra kg moi tinh theo kg thuc; dong co
chu "Tong" dung so tong; ao khoac ghi "cai" (khach tuan) = gau 0,0985kg.

San luong: T8 ~1.342,7kg | T9 ~1.350,6kg | T10 ~2.300kg (dot bien do don luong 671,6kg ngay 21/10)
| T11 ~870,4kg (den 19/11). Chi phi NVL: T8 91,3tr | T9 91,8tr | T10 156,4tr | T11 59,2tr;
TONG 4 thang ~398,7tr (soi 246,3tr + nhuom 134,9tr + do 17,6tr).

Ghi de 12 o J4:M6 (So cung, am). T1-T8 von la so cung gia von dinh muc; T9-T11 TRUOC day la cong thuc
SUMIFS keo tien THUC CHI -> nay doi thanh gia von dinh muc (nhat quan phuong phap, loi nhuan muot theo
san luong). T8 cap nhat -27,2tr -> -56,4tr (truoc tinh thieu vi chua het thang). Backup cong thuc goc
luu o scratchpad/backup_chiphi_soi_nhuom_do.txt. Loi nhuan sau ghi: T8 86,8tr (39,7%) | T9 99,3tr (42%)
| T10 159,0tr (40,7%) | T11 83,4tr (45,9%, chua tron thang). Bien khop muc ~43% o [[bien-loi-nhuan-bo]].

## [2026-11-22] ingest | footage xuong 21-22/11 (2 anh): kien bo xanh duong (21); kien bo do/navy ke don do 591/den 50/tim than 30 (22)

## [2026-11-29] ingest | footage xuong 23-28/11 (5 ngay, 13 anh): so doanh thu (23); mau do do + kien (25); bao tai A Phuc + Vang 350/trang 100 (26); kien den/do (27); nhieu kien can don 500/S12 100 + Dua 60 (28)

## [2026-12-02] ingest | footage xuong 30/11 + 02/12 (4 anh): kien bo den (30/11); kien navy ke + can don 100 bo (02/12)

## [2026-12-10] ingest | footage xuong 03-10/12 (4 ngay, 14 anh): nhieu mau mau (03); don Ms463 (04); kien xanh 450 (07); mau navy + hop dong nguyen tac HKD (10)

## [2026-12-10] ingest | bo sung chi phi XBO T11 8.100.000d (Nguyen Huu Tien) vao footage xuong 10/12

## [2026-12-21] ingest | footage xuong 11-21/12 (6 ngay, 10 anh): nhieu don dong kien (cam/t.than/trang, tim/vang, 300 Sz36:100/Sz34:200, A Nghia, 110c); bo navy ke; chong kien den
