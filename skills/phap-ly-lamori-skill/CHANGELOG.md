# Nhật ký cập nhật skill pháp lý Lá Mori

## v1.2.0 — 26/12/2026 (thêm hợp tác xã)
- Thêm KNOWLEDGE_BASE mục H (HTX-01 đến HTX-11): Luật HTX 17/2023, NĐ 295/2026, NĐ 113/2024, NĐ 440/2026, NĐ 255/2026, QĐ 26/2026 Điều 8.
- Thêm chủ thể HTX Nông sản và Dược liệu Kiều Phú vào HO_SO_CHU_THE, tách khỏi hộ kinh doanh.
- Chưa kiểm: toàn văn NĐ 440/2026; NĐ 255 có áp cho giao dịch HTX với HKD không; sang tên hồ sơ công bố.

## v1.1.0 — 23/12/2026 (rà thuế theo Cổng Chính phủ và Thư viện Pháp luật)
- Sửa THUE-HKD-03: từ kỳ 2027 mốc được chọn tính TNCN theo % doanh thu là 10 tỷ (trước ghi 3 tỷ cho mọi kỳ), theo Luật 33/2026/QH16.
- Sửa THUE-HKD-10: giảm GTGT chấm dứt sau 31/12/2026, từ 01/01/2027 về 3% và 1%; chưa thấy gia hạn.
- Thêm THUE-HKD-12 và DN-05 (giảm 30% TNCN, TNDN kỳ 2026, 2027), THUE-HKD-13 (NĐ 291/2026), LD-02 (lương tối thiểu Vùng I từ 01/01/2027).
- Sửa DN-01: khoản 4, 5 Điều 10 NQ 198/2025 bị bãi bỏ từ 01/01/2027.
- Thêm chủ thể Công ty CP Thương mại và Dịch vụ La Mori, tách khỏi hộ kinh doanh.
- Thêm Sheet cảnh báo và lịch nhắc mỗi sáng (WORKFLOWS mục H).
- Chưa kiểm: bản gốc Luật 33/2026, NĐ 441/2026, NĐ 436/2026, NĐ 320/2026; dự thảo nghị định hướng dẫn Luật 33 chưa ban hành.

## v1.0.1 — 20/12/2026 (đổi tên)
Đổi tên theo tên dự án "phap-ly-lamori" cho dễ tìm: skill `phap-ly-la-mori` → `phap-ly-lamori-skill`; Drive `07_SKILL_PHAP_LY_LA_MORI` → `07_phap-ly-lamori-skill`. Bỏ bản Kiều Minh gốc (Drive 06_, repo skills/kieu-minh-legal/) vì skill này đã thay thế. Nội dung không đổi.

## v1.0 — 20/12/2026 (gộp lần đầu)
Nguồn gộp: skill KIEU MINH TAX & LEGAL V1.0 (19/12/2026; bản gốc đã bỏ ngày 20/12/2026 theo yêu cầu chị Ngân, còn trong lịch sử git, commit 3ccc9ca), thư viện `05_THU_VIEN_VAN_BAN_PHAP_LUAT` + bảng danh mục 43 dòng (18/12/2026), Sổ hồ sơ pháp lý, memory dự án, Second Brain.

### Giữ từ Kiều Minh
Quy trình 7 bước, 7 chế độ, 6 trạng thái bằng chứng, đầu ra chuẩn, cổng chất lượng, quy trình audit hóa đơn-kho-hoa hồng, các bài học. Record doanh nghiệp (TNDN, góp vốn, túi nilon...) giữ ở mục G, trạng thái cũ.

### Thay đổi để đúng chủ thể Lá Mori
- Thêm bước 0: Second Brain + xác định chủ thể là hộ kinh doanh; quy định doanh nghiệp không tự áp.
- Thêm mảng ATTP/công bố/kiểm nghiệm/nhãn và OCOP 4 sao (Kiều Minh chưa có).
- Gộp danh mục thư viện và SOURCE_REGISTRY thành một bảng 54 dòng (văn bản hoặc cụm văn bản) có link toàn văn.

### Văn bản mới đọc và lưu (20/12/2026)
| Văn bản | Điểm chính cho Lá Mori | Lưu ở |
|---|---|---|
| TT 50/2026/TT-BTC (13/05/2026, hiệu lực ngày ký) | Thay mẫu 01/TKN-CNKD, 01/CNKD, 01/BĐS, 02/BK-KTBĐS; HKD ≤01 tỷ chưa gửi Thông báo số tài khoản thì gửi Mẫu 01/BK-STK chậm nhất 31/07/2026 | Drive 07_.../van-ban-moi (PDF ký số) |
| NĐ 20/2026/NĐ-CP (15/01/2026) | Miễn TNDN 3 năm cho DNNVV đăng ký lần đầu (kèm loại trừ); phần mềm kế toán và đào tạo miễn phí cho HKD | Drive 07_.../van-ban-moi (PDF ký số) |
| NĐ 296/2026/NĐ-CP (23/07/2026, hiệu lực cùng ngày) | Đăng ký HKD do cấp xã; nộp online bằng định danh điện tử; đổi thông tin khi đang tạm ngừng | GitHub `van-ban-moi/` + Drive thư viện B |

### Record nâng lên VERIFIED_RULE (đã đọc điều khoản gốc 20/12/2026)
THUE-HKD-01 đến 09, 11; HD-01, HD-02; KT-01, KT-02; TMDT-01 đến 04; DKKD-01; TNCN-01, TNCN-02; ATTP-01, ATTP-02; NHAN-01; DN-02; OCOP-01 đến 05.
Trong đó từ record Kiều Minh: HD-002 → HD-02; TNCN-005 (giảm trừ 2026) → TNCN-02; TNCN-001 phần ngưỡng 5 triệu/10% → TNCN-01; TNDN-002 phần NĐ 20 → DN-01 (PARTIAL vì chưa rõ HKD chuyển lên DN có bị loại trừ không).

### Chưa kiểm chứng được (giữ PARTIAL hoặc REVIEW_REQUIRED)
- Giảm 20% tỷ lệ GTGT (NQ 204/2025, NĐ 174/2025): mới đọc bài Cổng Chính phủ; hết 31/12/2026, chưa thấy gia hạn.
- QCVN 8-1/8-2/8-3, QĐ 46/2007 (giới hạn để đọc phiếu kiểm nghiệm), NQ 66.13/2026 (ảnh quét), quy định sáp chống muỗi: chưa có toàn văn.
- Bảng tiêu chí OCOP phân nhóm 8 (gừng mật) và 12 (trà từ thực vật khác): chưa đọc chi tiết.
- Mức phạt ATTP, quảng cáo; Luật BVQLNTD; dữ liệu cá nhân; lao động, BHXH, công đoàn; quyết toán TNCN 2025; TNDN cho doanh nghiệp.
- Nội dung chi tiết nhãn bắt buộc theo NĐ 37/2026 và TT 30/2026 (mới kiểm hiệu lực, chưa trích điều).
- Dữ kiện chủ thể còn thiếu: doanh thu 2026 so 01 tỷ; đã gửi 01/BK-STK chưa; web đã được xác nhận thông báo chưa; số và hạn quyết định OCOP 3 sao hiện có.

### Lần rà tiếp
01/01/2027 (lịch tháng): kiểm gia hạn giảm GTGT, Luật ATTP sửa đổi, nghị định xử phạt ATTP mới.
