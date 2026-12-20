# Skill KIEU MINH TAX & LEGAL INTELLIGENCE V1.0 — dùng cho pháp lý Lá Mori

- **Lưu vào kho:** 20/12/2026, theo yêu cầu chị Ngân.
- **Nguồn:** bộ skill chị Ngân gửi (đóng gói 19/12/2026). Các file `SKILL.md` và `references/` giữ **nguyên văn gốc**, không sửa.
- **Bản trên Drive:** LÁ MORI - PHÁP LÝ / [06_SKILL_KIEU_MINH_THUE_PHAP_LY](https://drive.google.com/drive/folders/1dmqLaqV3b3H_F50B9PgV63yXZmE1JKLg)

## Skill này dùng để làm gì

Tra cứu, kiểm chứng và áp dụng pháp luật Việt Nam cho phần vận hành của Lá Mori ở 4 mảng:

| Mảng | Ví dụ việc dùng skill |
|---|---|
| **Kế toán** | chế độ kế toán, kho âm, đối chiếu sổ – hóa đơn – ngân hàng – kho |
| **Thuế** | GTGT, TNDN, TNCN (CTV nhận hoa hồng, quyết toán), hóa đơn điện tử, kê khai tháng/quý |
| **Thương mại điện tử** | KOL/Affiliate, bán hàng online, hóa đơn khi nhận tiền trước |
| **Nhân sự** | BHXH, BHYT, BHTN, công đoàn, người lao động nhận lương và hoa hồng |

Cách trả lời: kết luận ngắn trước, sau đó căn cứ (số hiệu, điều/khoản, hiệu lực, link gốc), việc cần làm, kiểm soát.
Có các chế độ QUICK, DEEP, AUDIT, COMPLIANCE, UPDATE, SAVE, TRAIN (xem `SKILL.md`).

## ⚠️ Phải kiểm chứng văn bản gốc trước khi áp dụng

- **Toàn bộ 23 record trong `references/KNOWLEDGE_BASE.md` đang ở trạng thái `REVIEW_REQUIRED`.**
  Đó chỉ là đầu mối tra cứu, chưa phải kết luận pháp lý. Con số, mức thuế, biểu mẫu, thời hạn trong đó
  phải mở văn bản gốc còn hiệu lực (vbpl.vn, vanban.chinhphu.vn, congbao.chinhphu.vn, gdt.gov.vn...)
  và kiểm đúng kỳ áp dụng rồi mới dùng.
- `references/SOURCE_REGISTRY.csv`: 11 văn bản `VERIFIED_METADATA` (mới xác minh số hiệu, ngày ban hành,
  hiệu lực, **chưa** xác minh nội dung điều khoản); 4 nguồn Thư viện Pháp luật `REVIEW_REQUIRED`
  (chỉ để phát hiện, không thay văn bản gốc).
- Skill viết cho **doanh nghiệp**. Lá Mori đang vận hành dạng **hộ kinh doanh** (xưởng sản xuất) nên
  nghĩa vụ thuế, hóa đơn, kế toán có thể khác (ví dụ thuế khoán/tỷ lệ % trên doanh thu của HKD).
  Mỗi lần áp dụng phải xác định đúng chủ thể (HKD Lá Mori hay công ty liên quan) trước.

## Liên kết với thư viện văn bản pháp luật Lá Mori

Toàn văn luật, nghị định, thông tư đã lưu ở Drive: LÁ MORI - PHÁP LÝ / 05_THU_VIEN_VAN_BAN_PHAP_LUAT
(nhánh B: thuế – hóa đơn – kế toán; C: TMĐT – quảng cáo – NTD; D: lao động – dân sự).
Bảng danh mục: [00 - DANH MỤC THƯ VIỆN VĂN BẢN PHÁP LUẬT LÁ MORI](https://docs.google.com/spreadsheets/d/1vT24Hxzq5MjU53D9fbOCCC9ScPDqwKnvcrlkP7QXyBI).
Khi kiểm chứng một record `REVIEW_REQUIRED`, tra thư viện này trước; văn bản chưa có thì tải bản gốc
về thư viện rồi mới kết luận.

## Cấu trúc

```
skills/kieu-minh-legal/
├── SKILL.md                     quy trình bắt buộc, chế độ, trạng thái bằng chứng
└── references/
    ├── KNOWLEDGE_BASE.md        23 tình huống (TNCN, TNDN, GTGT, hóa đơn, kế toán, TMĐT, lao động...)
    ├── SOURCE_REGISTRY.csv      danh mục văn bản gốc để tra
    ├── WORKFLOWS.md             quy trình kiểm chứng, bản tin, audit, lưu kiến thức
    ├── ANSWER_TEMPLATES.md      khung trả lời, mẫu thông báo
    └── QUALITY_GATE.md          cổng kiểm chất lượng trước khi giao
```
