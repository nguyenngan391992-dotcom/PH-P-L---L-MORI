# Quy trình làm việc

- Tạo: 20/12/2026 (gộp WORKFLOWS Kiều Minh và lịch thư viện Lá Mori). Cập nhật lần cuối: 23/12/2026.

## A. Kiểm chứng một câu hỏi pháp luật
Xác định chủ thể (mặc định HKD Lá Mori) → lập mốc thời gian → tìm record trong KNOWLEDGE_BASE → mở toàn văn (thư viện Drive trước, nguồn chính thức sau) → tìm điều/khoản/điểm và điều hiệu lực → tìm sửa đổi, bãi bỏ, tạm ngưng, chuyển tiếp → so phạm vi với dữ kiện → ghi bằng chứng → kết luận → QUALITY_GATE.
Nguồn không mở được: PARTIAL hoặc REVIEW_REQUIRED. Chỉ VERIFIED_RULE khi có đủ điều khoản, hiệu lực và kỳ áp dụng. Không dùng một công văn riêng làm quy tắc chung.
Mẹo nguồn (đã thử 12/2026): tìm trang bằng WebSearch giới hạn congbao.chinhphu.vn hoặc vanban.chinhphu.vn; trang vanban.chinhphu.vn `?docid=` có link PDF datafiles (nhiều PDF là ảnh ký số, phải đọc bằng mắt); trang Công báo có bản Word, chuyển sang Markdown bằng `tools/van_ban_docx_sang_md.py` của repo vietwise-ai-agents. vbpl.vn thường trả 403.

## B. Rà văn bản hằng tháng (ngày 1, 9:17 giờ VN, lịch "Cập nhật thư viện pháp luật Lá Mori hằng tháng")
1. Mốc từ lần rà thành công trước (xem CHANGELOG.md).
2. Tra nguồn chính thức cho 6 mảng: thuế HKD, hóa đơn-kế toán, TMĐT-quảng cáo-NTD-dữ liệu cá nhân, lao động-TNCN, ATTP-nhãn-chất lượng, OCOP. Bắt buộc kiểm: Luật ATTP sửa đổi (khi thông qua thì NĐ 46/2026 hết tạm ngưng), gia hạn giảm GTGT, nghị định xử phạt ATTP mới, thay đổi ngưỡng doanh thu HKD.
3. Mỗi tin: số hiệu, điều, link, ngày ban hành, hiệu lực, chuyển tiếp, cũ-mới, tác động lên Lá Mori, việc cần làm, ai làm, hạn, trạng thái.
4. Phân nhóm: xử lý ngay / có hiệu lực trong 30 ngày / dự thảo-tham khảo. Không lặp tin cũ.
5. Không có tin mới: nói rõ đã kiểm nguồn nào, không khẳng định "không có thay đổi nào".
6. Văn bản mới cần lưu: tải toàn văn vào thư mục con đúng mảng trong `05_THU_VIEN...`, thêm dòng vào Sheet danh mục và `SOURCE_REGISTRY.csv`, ghi CHANGELOG. Không ghi đè file cũ; bản bị thay thì đổi trạng thái RETIRED.

## C. Rà hồ sơ chủ thể (hằng tháng và trước kỳ khai thuế)
1. Doanh thu lũy kế so 01 tỷ → còn dưới ngưỡng hay đã phải khai quý, đăng ký HĐĐT trong 30 ngày.
2. Hạn khai: 31/01 (thông báo doanh thu năm), cuối tháng đầu quý (nếu khai quý), 31/03 (quyết toán TNCN nếu theo thu nhập).
3. Khoản chi cho người không HĐLĐ: từ 05 triệu/lần đã khấu trừ 10% hoặc có cam kết chưa.
4. Sổ hồ sơ pháp lý: phiếu kiểm nghiệm sắp quá 12 tháng (nhắc T-60, T-30), bản công bố khớp nhãn, GCN OCOP sắp hết 36 tháng (cửa sổ nộp 180-120 ngày trước hạn), HACCP hết 30/09/2027, nhãn cũ hết 23/01/2028, nhãn hiệu hết 15/09/2032.
Mỗi nghĩa vụ ghi: đối tượng, kỳ/hạn, căn cứ, bằng chứng, người làm, trạng thái. Trống, 0 và "không áp dụng" là ba trạng thái khác nhau.

## D. Audit hồ sơ OCOP
Chọn SP → xác định phân nhóm → mở bảng tiêu chí đúng phân nhóm trong QĐ 26/2026 → điền minh chứng từng ô có dấu sao (OCOP_4_SAO.md) → liệt kê ô thiếu, ai bổ sung, hạn → điền nháp Mẫu 02. Không tự chấm điểm thay Hội đồng.

## E. Audit hóa đơn, kho, hoa hồng (giữ từ Kiều Minh)
- Hóa đơn-kho: ghép mã đơn, chứng từ giao hàng, hóa đơn, ngân hàng/POS, sổ. Gắn cờ chênh lệch; phiếu thu/chuyển khoản không đủ để kết luận thời điểm hóa đơn. Kiểm tồn theo SKU/kho/đơn vị tính, ngày giờ; thiếu giờ thì ghi "không xác định thứ tự trong ngày". Xuất danh sách ngoại lệ, không sửa trực tiếp.
- Hoa hồng CTV: hợp đồng/quy chế + bảng doanh số + gross/thuế/net + file ngân hàng + chứng từ khấu trừ. Đối chiếu theo mã CTV, kỳ, lần chi. Không gộp tiền chi lại thành phát sinh mới; cấn trừ cần hồ sơ và căn cứ.

## F. Lưu tri thức
Record có ID ổn định, phiên bản, câu hỏi, kỳ, quy định, nguồn, đoạn điều khoản, điều kiện, ngoại lệ, trạng thái, ngày kiểm tra, tác động, việc cần làm, người duyệt. Lưu lịch sử trước khi thay. Không tự nâng trạng thái. Sửa SKILL.md thì sửa bản gốc ở Drive `07_phap-ly-lamori-skill` và GitHub cùng lúc, ghi CHANGELOG.

## G. Lộ trình học (TRAIN)
Level 1: nhận diện sắc thuế và chủ thể (HKD hay DN). Level 2: chọn điều khoản, mẫu, tính số. Level 3: so kỳ cũ-mới, audit hồ sơ. Level 4: dựng checklist, kiểm soát, cảnh báo hạn. Người học tự trả lời trước, rồi kiểm chứng và sửa.

## H. Cảnh báo thuế và nhắc đến khi xong
Sheet cảnh báo id `1PE-vqc1LYdTAl4TYlbOs3F4Hb41w64IjgDGnHs-MibE`. Văn bản mới có việc phải làm: thêm một dòng vào tab So sánh quy định và một dòng mã TH tiếp theo vào tab Cảnh báo (chép công thức cột B và F từ dòng trên). Mỗi sáng gửi mail nhắc mọi dòng có trạng thái khác "Đã xong" và "Không áp dụng". Chỉ đổi sang "Đã xong" khi chị Ngân hoặc kế toán xác nhận; ghi ngày và người xác nhận. Người nhận lấy từ tab Cài đặt, luôn cc chị Ngân. Không tự nộp tờ khai hay nộp thuế thay.
