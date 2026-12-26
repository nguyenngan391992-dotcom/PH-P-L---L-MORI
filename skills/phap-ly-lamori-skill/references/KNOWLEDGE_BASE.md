# Thư viện tri thức pháp lý Lá Mori theo tình huống

- Tạo: 20/12/2026 (gộp từ KNOWLEDGE_BASE Kiều Minh 19/12/2026 + danh mục thư viện Lá Mori 18/12/2026). Cập nhật lần cuối: 20/12/2026.
- Mỗi record có trạng thái. **VERIFIED_RULE** ở đây nghĩa là: ngày 20/12/2026 đã đọc điều khoản trong toàn văn (thư viện Drive, repo vietwise-ai-agents `raw/phap-luat/van-ban/`, hoặc bản Công báo/Cổng Chính phủ) và kiểm hiệu lực. Trước khi áp cho kỳ sau 2026, kiểm lại văn bản sửa đổi.
- "Áp cho Lá Mori" là cách hiểu cho hộ kinh doanh; nếu dữ kiện doanh thu chưa có thì kết luận vẫn có điều kiện.

## A. Thuế hộ kinh doanh (THUE-HKD)
| ID | Quy định | Căn cứ | Trạng thái |
|---|---|---|---|
| THUE-HKD-01 | Doanh thu năm **từ 01 tỷ trở xuống**: không chịu GTGT, không nộp TNCN. Áp dụng từ 01/01/2026. | NĐ 68/2026 Điều 3 khoản 1, Điều 4 khoản 1; NĐ 141/2026 Điều 1 khoản 1 (đổi 500 triệu thành 01 tỷ), Điều 3 (hiệu lực 01/01/2026); Luật TNCN 109/2025 (VBHN 112) Điều 7 khoản 1 | VERIFIED_RULE |
| THUE-HKD-02 | Trên 01 tỷ: GTGT theo phương pháp trực tiếp = tỷ lệ % x doanh thu. **Sản xuất 3%** (hàng tự làm), **phân phối hàng hóa 1%** (hàng mua về bán lại), dịch vụ 5%, khác 2%. Doanh thu tính GTGT là tiền bán ghi trên hóa đơn gồm phụ thu. | VBHN 114/2026 Luật GTGT Điều 12 khoản 2 điểm b, c; NĐ 68/2026 Điều 3 khoản 2 | VERIFIED_RULE |
| THUE-HKD-03 | Trên 01 tỷ: TNCN. **Kỳ 2026:** doanh thu **đến 03 tỷ** được chọn (a) % trên **phần doanh thu vượt 01 tỷ**: sản xuất 1,5%, phân phối 0,5%; hoặc (b) 15% x (doanh thu trừ chi phí). Trên 3 tỷ bắt buộc (b), thuế suất 17% (3-50 tỷ). **Từ kỳ 2027: mốc được chọn (a) nâng lên 10 tỷ** (Luật 33/2026/QH16). Đã chọn (b) thì giữ ổn định 2 năm; dự thảo nghị định công bố 01/12/2026 đề xuất cho đổi trong năm 2027, chưa ban hành nên chưa áp dụng. Trừ mức 01 tỷ một lần cho tổng các ngành/địa điểm. | Luật TNCN (VBHN 112) Điều 7 khoản 2, 3; NĐ 68/2026 Điều 4 khoản 3, 5 (đã đổi mốc theo NĐ 141); Luật 33/2026/QH16 Điều 3 khoản 2, Điều 4 khoản 2 | VERIFIED_RULE cho kỳ 2026; PARTIAL cho kỳ 2027 (Luật 33 mới đọc qua bài Cổng Chính phủ và TVPL, chưa có bản gốc) |
| THUE-HKD-04 | Hạn: tự xác định ≤01 tỷ thì **thông báo doanh thu thực tế năm chậm nhất 31/01 năm sau**; vượt 01 tỷ trong năm thì khai từ quý vượt. Khai quý: hạn ngày cuối tháng đầu quý sau; khai tháng: ngày 20 tháng sau; quyết toán TNCN năm (phương pháp thu nhập): 31/03 năm sau. Nộp thuế cùng hạn nộp hồ sơ. Nộp bằng phương thức điện tử. Doanh thu đến 50 tỷ: GTGT khai theo quý. | NĐ 68/2026 Điều 8 khoản 1 điểm a, khoản 3, khoản 4 điểm a; Điều 10 khoản 1 | VERIFIED_RULE |
| THUE-HKD-05 | Mẫu: **01/TKN-CNKD** (thông báo doanh thu/tờ khai năm, cho HKD ≤01 tỷ), **01/CNKD** (tờ khai cho HKD trên 01 tỷ), 02/CNKD-TNCN-QTT (hoàn nộp thừa khi dùng phương pháp thu nhập), theo TT 18/2026 đã sửa bởi **TT 50/2026/TT-BTC** (13/05/2026, hiệu lực ngày ký). | TT 50/2026 Điều 2, 3, 4 khoản 1 (đọc bản ký số trên vanban.chinhphu.vn) | VERIFIED_RULE |
| THUE-HKD-06 | HKD ≤01 tỷ đang hoạt động, chưa nộp tờ khai quý I/2026 hoặc chưa gửi Thông báo số tài khoản/số hiệu ví điện tử thì gửi **Mẫu 01/BK-STK chậm nhất 31/07/2026**. Hạn đã qua: kiểm Lá Mori đã gửi chưa; chưa thì gửi bù và hỏi cơ quan thuế về hệ quả. | TT 50/2026 Điều 4 khoản 2 | VERIFIED_RULE (hệ quả trễ: REVIEW_REQUIRED) |
| THUE-HKD-07 | Bỏ thuế khoán và **chấm dứt thu lệ phí môn bài từ 01/01/2026**. | NQ 198/2025/QH15 Điều 10 khoản 6, 7 | VERIFIED_RULE |
| THUE-HKD-08 | Bán qua sàn TMĐT/nền tảng số **có chức năng đặt hàng và thanh toán**: sàn khấu trừ, khai thay, nộp thay. Bán qua web riêng, Facebook, Zalo **không có chức năng thanh toán**: HKD tự khai theo Điều 8-10. Doanh thu từ sàn vẫn cộng vào tổng doanh thu để xét ngưỡng; thuế sàn đã khấu trừ được trừ khi quyết toán. | NĐ 68/2026 Điều 8 khoản 1 điểm b, Điều 11 | VERIFIED_RULE |
| THUE-HKD-09 | Có địa điểm kinh doanh ngoài trụ sở: thông báo cơ quan thuế trong 10 ngày làm việc; khai chung một hồ sơ tại nơi quản lý trụ sở, nộp theo từng địa điểm. | NĐ 68/2026 Điều 8 khoản 4 điểm b, đ | VERIFIED_RULE |
| THUE-HKD-10 | Giảm 20% mức tỷ lệ % tính GTGT cho HKD (trừ nhóm loại trừ) **chỉ đến hết 31/12/2026**; ghi chú giảm trên hóa đơn; kê khai phụ lục kèm 01/CNKD. **Từ 01/01/2027 trở về 3% (sản xuất), 1% (phân phối)** và hàng 8% trở về 10%, trừ khi có văn bản gia hạn. Kiểm 23/12/2026: chưa thấy văn bản gia hạn. | NQ 204/2025/QH15, NĐ 174/2025/NĐ-CP (chưa đọc văn bản gốc) | PARTIAL |
| THUE-HKD-11 | Sản phẩm trồng trọt chưa chế biến hoặc chỉ sơ chế thông thường do tự sản xuất bán ra: không chịu GTGT. Sản phẩm Lá Mori đã chế biến (bột, bánh, trà) **không** thuộc diện này. | VBHN 114/2026 Điều 5 khoản 1 | VERIFIED_RULE (phân loại từng SP: kế toán xác nhận) |
| THUE-HKD-12 | **Giảm 30% thuế TNCN phải nộp** kỳ 2026 và 2027 cho HKD có doanh thu năm không quá **10 tỷ**, không phân biệt phương pháp tính. Không giảm GTGT. Nộp **Mẫu 01** (Phụ lục NĐ 398) cùng tờ khai quý, 6 tháng hoặc năm. Kỳ đã khai mà chưa giảm: khai bổ sung hoặc xác định khi quyết toán năm, nộp thừa được bù trừ, hoàn. Vượt 10 tỷ: nộp lại phần đã giảm bằng Mẫu 03, không tính tiền chậm nộp đến hạn khai của kỳ vượt. Sàn hoặc bên trả tiền khấu trừ thay dùng Mẫu 02. | NQ 43/2026/QH16 Điều 1; NĐ 398/2026/NĐ-CP Điều 2 (đọc bản ký số 23/12/2026) | VERIFIED_RULE |
| THUE-HKD-13 | Xử phạt thuế, hóa đơn: NĐ 291/2026 chỉ thêm mức phạt về cung cấp thông tin trao đổi thuế quốc tế, không đổi mức phạt HKD hay gặp. Nộp chậm hồ sơ khai thuế vẫn theo NĐ 125/2020 Điều 13. | NĐ 291/2026/NĐ-CP (đọc toàn văn 23/12/2026) | VERIFIED_RULE cho phần sửa đổi; mức phạt cụ thể: REVIEW_REQUIRED |

## B. Hóa đơn, kế toán (HD, KT)
| ID | Quy định | Căn cứ | Trạng thái |
|---|---|---|---|
| HD-01 | HKD **trên 01 tỷ** bắt buộc HĐĐT có mã hoặc khởi tạo từ máy tính tiền; năm trước chưa trên 01 tỷ mà trong năm vượt thì **đăng ký trong 30 ngày** kể từ ngày cuối kỳ tính thuế có doanh thu lũy kế trên 01 tỷ. ≤01 tỷ: được đăng ký nếu có nhu cầu. Nhiều địa điểm: ghi mã địa điểm trên hóa đơn. | NĐ 141/2026 Điều 1 khoản 2 (thay khoản 5 Điều 8 NĐ 68) | VERIFIED_RULE |
| HD-02 | Thời điểm lập hóa đơn bán hàng = thời điểm **chuyển giao quyền sở hữu/quyền sử dụng** cho người mua, không phân biệt đã thu tiền. Không lấy ngày chuyển khoản làm mốc mặc định; không lùi ngày. | NĐ 254/2026 Điều 9 khoản 1 (hiệu lực 01/07/2026) | VERIFIED_RULE (ngoại lệ dịch vụ, thu trước: đọc tiếp Điều 9) |
| HD-03 | HĐĐT từ máy tính tiền, xử lý sai sót, đối chiếu POS-ngân hàng-kho-sổ (Kiều Minh HD-003). | NĐ 254/2026; TT 91/2026 | REVIEW_REQUIRED |
| KT-01 | Sổ kế toán HKD theo **TT 152/2025** (hiệu lực 01/01/2026, thay TT 88/2021): ≤ngưỡng dùng **S1a-HKD** (sổ doanh thu); nộp theo % doanh thu dùng **S2a-HKD**; nộp TNCN theo thu nhập dùng **S2b, S2c, S2d, S2e-HKD** và bảng kê mua hàng không hóa đơn. Lưu tài liệu kế toán **tối thiểu 05 năm**; được lưu điện tử. Người đại diện tự ghi hoặc bố trí người thân/thuê dịch vụ. | TT 152/2025 Điều 1-6, 8 | VERIFIED_RULE |
| KT-02 | Nhà nước cấp **miễn phí** phần mềm kế toán tích hợp HĐĐT, chữ ký số cho HKD; hỗ trợ 100% chi phí khóa đào tạo quản trị, kế toán, thuế, nhân sự cho HKD. Quy trình đăng ký do Bộ Tài chính hướng dẫn. | NĐ 20/2026 Điều 10, 11 | VERIFIED_RULE (cách đăng ký: REVIEW_REQUIRED) |
| KT-03 | Kho âm: kiểm theo SKU, kho, thời gian; không tạo nhập giả, không sửa kỳ tùy tiện (Kiều Minh KT-001). | Nguyên tắc kiểm soát | REVIEW_REQUIRED |

## C. Thương mại điện tử, quảng cáo, người tiêu dùng (TMDT, QC)
| ID | Quy định | Căn cứ | Trạng thái |
|---|---|---|---|
| TMDT-01 | Web **lamori.com.vn có chức năng đặt hàng** = nền tảng TMĐT kinh doanh trực tiếp: phải được **xác nhận thông báo trước khi vận hành**; đổi tên miền, người phụ trách, GCN đăng ký HKD, nội dung công khai thì sửa đổi thông báo trong 20 ngày làm việc. Web đã thông báo trước 01/07/2026 được dùng tiếp theo hồ sơ cũ **đến hết 30/06/2027**. | NĐ 248/2026 Điều 23; Luật TMĐT 122/2025 Điều 41 khoản 1 | VERIFIED_RULE |
| TMDT-02 | Trên web phải công khai giấy tờ điều kiện kinh doanh (nếu ngành có điều kiện), thông tin chất lượng, **thông tin bắt buộc trên nhãn**; lưu dữ liệu hàng hóa đăng tải ít nhất 01 năm; HKD lưu dữ liệu hợp đồng ít nhất **01 năm** (thay vì 03 năm) trong 5 năm đầu; nhận lại hàng sai mô tả. | Luật TMĐT 122/2025 Điều 16 khoản 1, 2 | VERIFIED_RULE |
| TMDT-03 | Bán qua Facebook/Zalo/sàn trung gian: cung cấp thông tin xác thực người bán, tên và địa điểm HKD theo đăng ký, công khai thông tin chất lượng và nhãn; nếu nền tảng có chức năng đặt hàng: chỉ dùng tài khoản thanh toán của mình, nộp giấy tờ trước khi bán. | Luật TMĐT 122/2025 Điều 21 | VERIFIED_RULE |
| TMDT-04 | Livestream: trước khi live, người bán phải giao cho người livestream giấy tờ chứng minh chất lượng sản phẩm; nội dung live phải khớp quảng cáo đã xác nhận (nếu loại hàng phải xác nhận). | Luật TMĐT 122/2025 Điều 23 | VERIFIED_RULE |
| TMDT-05 | CTV, KOL, tiếp thị liên kết: phân loại pháp nhân, thù lao cá nhân, kinh doanh cá nhân; nghĩa vụ người tiếp thị liên kết; không khấu trừ trùng (Kiều Minh TMDT-001). | Luật TMĐT 122/2025 Điều 25, 26; NĐ 253/2026 | REVIEW_REQUIRED |
| QC-01 | Quảng cáo thực phẩm phải đúng bản công bố, không nói chữa bệnh; người chuyển tải (KOL) có trách nhiệm. Soát câu chữ cụ thể bằng skill `soat-noi-dung-quang-cao`. | Luật Quảng cáo sửa đổi 75/2025, NĐ 342/2025; NĐ 15/2018 Điều 26-27; xử phạt NĐ 87/2026 | PARTIAL |
| NTD-01 | Chính sách đổi trả, khiếu nại công khai; thông tin trung thực. | Luật 19/2023/QH15, NĐ 55/2024 | REVIEW_REQUIRED |
| PDP-01 | Thu số điện thoại, địa chỉ khách phải có đồng ý và mục đích rõ; có câu đồng ý trên form đặt hàng. | Luật 91/2025/QH15, NĐ 356/2025, NĐ 330/2026 | REVIEW_REQUIRED |
| DKKD-01 | Đăng ký HKD do **cơ quan đăng ký kinh doanh cấp xã** giải quyết (phòng chuyên môn hoặc UBND xã); đăng ký qua mạng bằng tài khoản định danh điện tử (VNeID/Cổng DVC); đang tạm ngừng mà đổi thông tin vẫn phải đăng ký thay đổi. Hiệu lực 23/07/2026. Kiểm ngành nghề trên GCN có đủ sản xuất thực phẩm, bán lẻ, bán online. | NĐ 296/2026 Điều 5, 16, 18, 22 (sửa NĐ 168/2025) | VERIFIED_RULE |

## D. Nhân sự, TNCN khi Lá Mori trả tiền (LD, TNCN)
| ID | Quy định | Căn cứ | Trạng thái |
|---|---|---|---|
| TNCN-01 | Trả tiền công, thù lao, hoa hồng cho cá nhân cư trú **không ký HĐLĐ hoặc HĐ dưới 3 tháng**: mỗi lần chi **từ 05 triệu trở lên** khấu trừ **10%** trước khi trả; dưới 05 triệu chỉ khấu trừ khi cá nhân yêu cầu; cá nhân chỉ có thu nhập này và ước tổng sau giảm trừ chưa tới mức chịu thuế thì làm **cam kết** để tạm chưa khấu trừ. Áp dụng từ 01/07/2026; khoản chi trước đó theo văn bản cũ (ngưỡng 2 triệu, REVIEW_REQUIRED). | NĐ 253/2026 Điều 50 khoản 2, Điều 69 | VERIFIED_RULE |
| TNCN-02 | Giảm trừ gia cảnh **15,5 triệu/tháng** bản thân, **6,2 triệu/tháng** mỗi người phụ thuộc; biểu lũy tiến **5 bậc**; áp dụng cho thu nhập tiền lương, kinh doanh **từ kỳ tính thuế 2026**. Không áp mức 2026 cho quyết toán 2025 (11 triệu/4,4 triệu, 7 bậc: REVIEW_REQUIRED). | Luật TNCN (VBHN 112) Điều 9, 10, điều hiệu lực khoản 2 | VERIFIED_RULE |
| TNCN-03 | CTV nhận hoa hồng: phân loại thực chất tiền công hay kinh doanh độc lập trước khi chọn cách khấu trừ; không gắn 10% cho mọi CTV (Kiều Minh TNCN-001). | NĐ 253/2026; TT 87/2026 | PARTIAL |
| TNCN-04 | Quyết toán CTV 2025, mẫu 05/QTT-TNCN và phụ lục 05-1/05-2 không phân theo ủy quyền; ủy quyền là điều kiện riêng (Kiều Minh TNCN-002 đến 007). | Văn bản kỳ 2025 | REVIEW_REQUIRED |
| LD-01 | Người làm thường xuyên ở xưởng: ký HĐLĐ, trả lương, giờ làm, an toàn lao động; rà diện BHXH, BHYT, BHTN theo hợp đồng thực chất. | Bộ luật Lao động (VBHN 18/2026); Luật BHXH | REVIEW_REQUIRED |
| LD-02 | Lương tối thiểu từ **01/01/2027**, Vùng I (có xã **Kiều Phú**, Hà Nội): **5.700.000 đồng/tháng, 27.400 đồng/giờ**. Lương khoán, sản phẩm, tuần, ngày quy đổi cũng không được thấp hơn. Phải rà lại hợp đồng; không được cắt tiền làm thêm giờ, làm đêm, bồi dưỡng. | NĐ 399/2026/NĐ-CP Điều 3, 4, 5; Phụ lục mục 1 (thay NĐ 293/2025) | VERIFIED_RULE |
| CD-01 | Công đoàn: kinh phí của NSDLĐ khác đoàn phí; không mặc định phải lập công đoàn cơ sở (Kiều Minh CD-001). | NĐ 105/2026 | REVIEW_REQUIRED |

## E. ATTP, công bố, kiểm nghiệm, nhãn (ATTP, NHAN)
| ID | Quy định | Căn cứ | Trạng thái |
|---|---|---|---|
| ATTP-01 | **NĐ 46/2026 và NQ 66.13/2026 đang tạm ngưng**; trong thời gian đó **NĐ 15/2018 tiếp tục có hiệu lực**; hồ sơ nộp trước tạm ngưng giải quyết theo NĐ 15. Tạm ngưng kéo dài đến khi Luật ATTP sửa đổi và nghị định hướng dẫn có hiệu lực. Luật ATTP sửa đổi chưa thông qua (tin 21/11/2026: lùi sang Kỳ họp thứ 3 QH khóa XVI). | NQ 15/2026/NQ-CP Điều 1, 2, 4 | VERIFIED_RULE (tiến độ Luật ATTP: theo dõi hằng tháng) |
| ATTP-02 | **Tự công bố** thực phẩm đã qua chế biến bao gói sẵn: hồ sơ gồm bản tự công bố + **phiếu kiểm nghiệm trong 12 tháng tính đến ngày nộp**, của phòng được chỉ định hoặc đạt ISO 17025; đăng công khai và nộp 1 bản cho cơ quan quản lý. Đổi thành phần, nhãn, tên: làm lại. | NĐ 15/2018 Điều 4, 5 | VERIFIED_RULE |
| ATTP-03 | Cơ sở nhỏ lẻ không thuộc diện cấp GCN cơ sở đủ điều kiện ATTP; Lá Mori đang ở diện **cam kết** theo hồ sơ. Lưu ý OCOP: tiêu chí 9 cho 3 sao ghi "GCN đủ điều kiện ATTP", 4 sao ghi "chứng nhận ISO, HACCP"; Lá Mori dùng HACCP (hạn 30/09/2027) làm minh chứng, hỏi Hội đồng tỉnh nếu bị đòi GCN. | NĐ 15/2018 Điều 12 khoản 1; 77/VBHN-BNNMT Điều 2; QĐ 26/2026 Phụ lục II | PARTIAL |
| ATTP-04 | Đọc phiếu kiểm nghiệm: đối chiếu giới hạn vi sinh, kim loại nặng, độc tố vi nấm của nhóm SP (QCVN 8-1, 8-2, 8-3, QĐ 46/2007). Chưa lưu toàn văn trong thư viện. | QCVN 8-x/BYT | REVIEW_REQUIRED |
| ATTP-05 | Xử phạt ATTP (không công bố, phiếu quá hạn, nhãn sai, quảng cáo sai). Bộ Y tế đang dự thảo nghị định mới. | NĐ 115/2018 sửa bởi NĐ 124/2021 | PARTIAL |
| NHAN-01 | Nhãn theo **NĐ 37/2026** (hiệu lực 23/01/2026, thay NĐ 43/2017 và 111/2021). Nhãn, bao bì đúng quy định cũ đã in trước 23/01/2026 được dùng tiếp **không quá 02 năm** (đến 23/01/2028). | NĐ 37/2026 Điều 98 khoản 4 | VERIFIED_RULE |
| NHAN-02 | Nội dung bắt buộc trên nhãn thực phẩm (tên, thành phần, định lượng, NSX, HSD, xuất xứ, tổ chức chịu trách nhiệm, bảo quản, cảnh báo); nhãn phải khớp bản công bố. | NĐ 37/2026 chương nhãn | PARTIAL (chưa trích điều cụ thể) |
| NHAN-03 | Ghi thành phần và giá trị dinh dưỡng theo **TT 30/2026/TT-BYT** (hiệu lực 10/07/2026, thay TT 29/2023). | TT 30/2026/TT-BYT | PARTIAL |
| SHTT-01 | Nhãn hiệu 585971 hiệu lực 10 năm đến 15/09/2032; gia hạn trước hạn. OCOP 4 sao chấm điểm cao hơn khi nhãn hiệu trên bao bì đã có GCN. | Luật SHTT (VBHN 160/2026) | PARTIAL |

## F. OCOP
Chi tiết ở `OCOP_4_SAO.md`. Record chính: OCOP-01 đến OCOP-05, VERIFIED_RULE theo QĐ 26/2026/QĐ-TTg.

## G. Doanh nghiệp (cho Công ty CP Thương mại và Dịch vụ La Mori, hoặc khi HKD cân nhắc chuyển lên công ty)
| ID | Quy định | Căn cứ | Trạng thái |
|---|---|---|---|
| DN-01 | DNNVV đăng ký kinh doanh lần đầu: **miễn TNDN 03 năm** từ khi được cấp GCN ĐKDN lần đầu. Không áp dụng nếu thành lập do sáp nhập, chia tách, chuyển đổi loại hình; hoặc người đại diện/người góp vốn cao nhất từng giữ vai trò đó ở DN đang hoạt động hay giải thể chưa đủ 12 tháng. HKD chuyển thành DN có bị coi là "chuyển đổi loại hình" không: chưa thấy câu trả lời trong văn bản đã đọc. | NQ 198/2025 Điều 10 khoản 4; NĐ 20/2026 Điều 7 khoản 3. **Từ 01/01/2027** khoản 4 và 5 Điều 10 NQ 198 bị bãi bỏ, quy định miễn chuyển vào Luật Thuế TNDN theo Luật 33/2026/QH16: tra lại điều kiện khi áp dụng | PARTIAL |
| DN-02 | DN có tổng doanh thu năm **từ 01 tỷ trở xuống** được miễn TNDN (không áp cho công ty con, công ty liên kết với DN không đủ điều kiện). | NĐ 141/2026 Điều 2 (bổ sung khoản 15 Điều 4 NĐ 320/2025) | VERIFIED_RULE |
| DN-03 | Thuế suất TNDN 15% (doanh thu ≤3 tỷ), 17% (3-50 tỷ), ngưỡng là đầu mối (Kiều Minh TNDN-001). | Luật 67/2025, NĐ 320/2025, NĐ 441/2026 | REVIEW_REQUIRED |
| DN-04 | Góp vốn, chi phí hoa hồng, chi qua tài khoản cá nhân, thuế suất bao bì, túi nilon (Kiều Minh DN-001, TNDN-003, GTGT-001, GTGT-002, MT-001). | Theo từng văn bản | REVIEW_REQUIRED |
| DN-05 | Giảm **30% thuế TNDN** phải nộp kỳ 2026 và 2027 cho DN có doanh thu năm không quá 10 tỷ; tự xác định khi tạm nộp quý; tính sau khi đã trừ ưu đãi khác. Vượt 10 tỷ thì nộp đủ, xử lý chậm nộp theo NĐ 252/2026 Điều 24 khoản 3. | NQ 43/2026/QH16 Điều 1 khoản 2; NĐ 398/2026/NĐ-CP Điều 3 | VERIFIED_RULE |

## H. Hợp tác xã (HTX Nông sản và Dược liệu Kiều Phú, hoặc khi Lá Mori cân nhắc đứng qua HTX)
| ID | Quy định | Căn cứ | Trạng thái |
|---|---|---|---|
| HTX-01 | HTX có tư cách pháp nhân, từ 05 thành viên chính thức; được kinh doanh ngành không cấm, theo dõi riêng giao dịch nội bộ và bên ngoài. | Luật HTX 17/2023 Điều 4 khoản 7, Điều 9 | VERIFIED_RULE |
| HTX-02 | Mỗi thành viên 01 phiếu, không theo vốn góp. ĐHTV thông qua phương án kinh doanh, liên kết, góp vốn; HĐQT bổ nhiệm, cách chức Giám đốc. | Điều 61 khoản 4, Điều 64, Điều 66 khoản 8 | VERIFIED_RULE |
| HTX-03 | Một thành viên góp tối đa **30%** vốn điều lệ, góp đủ trong 06 tháng. Được góp bằng quyền SHTT; cũng được cho HTX dùng tài sản qua hợp đồng mà **không** góp vốn, không chuyển sở hữu. | Điều 73, 74 | VERIFIED_RULE |
| HTX-04 | Trích quỹ chung không chia ít nhất **5%** thu nhập từ giao dịch bên ngoài. | Điều 84 khoản 2 | VERIFIED_RULE |
| HTX-05 | Địa điểm kinh doanh ngoài trụ sở phải đăng ký, xử lý 03 ngày làm việc. Đổi người đại diện, đổi ngành cần nghị quyết ĐHTV. | NĐ 295/2026 Điều 35, 38, 41 | VERIFIED_RULE |
| HTX-06 | Một người không được đại diện HTX để giao dịch với chính mình: hợp đồng HTX với HKD Lá Mori do Chủ tịch HĐQT ký bên HTX, chị Ngân ký bên HKD. | BLDS 2015 Điều 141 khoản 3 | VERIFIED_RULE |
| HTX-07 | Thu nhập HTX từ trồng trọt và chế biến nông sản được miễn thuế TNDN nếu nguyên liệu nông sản từ 30% giá thành, hạch toán riêng và đủ các điều kiện khác. HTX làm kế toán, HĐĐT riêng; GTGT khấu trừ khi doanh thu từ 01 tỷ. | VBHN 113/2026 Điều 4; NĐ 320/2025; VBHN 114/2026 Điều 12 | VERIFIED_RULE (áp cho từng SP: kế toán tính) |
| HTX-08 | HTX nộp TNDN có giao dịch với bên liên kết phải theo giá thị trường. Đối tác là HKD do cùng một người điều hành có thuộc diện này không: Điều 5 nói "doanh nghiệp", chưa rõ. | Luật 108/2025 Điều 4 khoản 17; NĐ 255/2026 Điều 2, 5 | PARTIAL |
| HTX-09 | HTX được làm chủ thể OCOP nhưng nộp hồ sơ mới. QĐ 26/2026 không có thủ tục sang tên GCN; **chủ thể không còn sản xuất sản phẩm OCOP thì GCN bị thu hồi**, thời gian 15 ngày. Đừng dừng SP ở HKD trước khi hỏi văn phòng OCOP. | QĐ 26/2026 Điều 5, 6, 7, Điều 8 khoản 1 điểm đ, khoản 4 | VERIFIED_RULE |
| HTX-10 | Không thấy cơ chế chuyển HKD thành HTX (Điều 108 chỉ nói tổ hợp tác), nên công bố, HACCP, tem phải làm lại đứng tên HTX. | Luật HTX Điều 108; NĐ 15/2018 Điều 4, 5, 11, 12 | PARTIAL (suy luận, hỏi cơ quan nhận hồ sơ) |
| HTX-11 | NĐ 440/2026 (13/12/2026) thay NĐ 113/2024 từ **01/02/2027**. | NĐ 440/2026 | PARTIAL (mới đọc tóm tắt và vài trang bản gốc) |

## Bài học giữ lại (từ Kiều Minh, bổ sung cho Lá Mori)
- Hỏi doanh thu năm so ngưỡng 01 tỷ trước mọi câu hỏi thuế của Lá Mori; đó là công tắc của gần hết nghĩa vụ.
- Không áp mức giảm trừ 2026 vào quyết toán 2025 chỉ vì nộp hồ sơ năm 2026.
- Không đánh đồng tiền chuyển khoản với doanh thu, thời điểm hóa đơn hay chi phí.
- Hạn chốt sổ nội bộ không phải hạn pháp định.
- Không dùng 05-1/05-2 như hai bảng "ủy quyền/không ủy quyền".
- NĐ 46/2026 về ATTP có trên Công báo nhưng **đang tạm ngưng**: đừng làm hồ sơ công bố theo nó.
- QĐ 148/2023 về OCOP đã hết hiệu lực; dùng QĐ 26/2026.
- Phiếu kiểm nghiệm "12 tháng" tính đến ngày nộp hồ sơ công bố, không phải hạn dùng phiếu cho mọi việc khác; OCOP cần thêm "phiếu kiểm nghiệm định kỳ" khi đánh giá lại.
