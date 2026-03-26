---
name: skill-framework-guide
description: Hướng dẫn chi tiết về framework xây dựng skill - 5 layer model, 8 loại skill, và các nguyên tắc vàng. Dùng khi cần hiểu sâu về cách thiết kế skill system.
---

# Skill Framework Guide

Hướng dẫn chi tiết về framework xây dựng skill - nền tảng lý thuyết và thực hành.

## Từ Prompt-Based sang Skill-Based

### Prompt-Based (Cách cũ)
```
Hỏi → Nhận câu trả lời → Chỉnh lại prompt → Thử lại
```
- Phù hợp cho: tác vụ ngắn, đơn lẻ, ít rủi ro
- Không phù hợp khi:
  - Có nhiều bước
  - Có nhiều nguồn dữ liệu
  - Có nhiều tiêu chí đúng/sai
  - Cần tái sử dụng
  - Cần kiểm chứng
  - Cần mở rộng cho team

### Skill-Based (Cách mới)
```
Agent hiểu ngữ cảnh
→ Gọi đúng tri thức
→ Chạy đúng quy trình
→ Dùng đúng script
→ Kiểm tra đầu ra
→ Tự cải thiện sau lỗi
```

**Prompt là câu lệnh tạm thời.**
**Skill là năng lực đóng gói.**
**Skill system là bộ nhớ vận hành.**

## Mô hình 5 Lớp Chi Tiết

### Lớp 1: Intent Layer - Mục tiêu cần đạt

Đây là lớp xác định:
- Bài toán là gì?
- Đầu ra nào được xem là hoàn thành?
- Tiêu chuẩn đúng/sai là gì?
- Phạm vi được phép xử lý đến đâu?

**Nếu không rõ lớp này, AI sẽ sinh nhiều thứ "có vẻ đúng" nhưng không giải quyết đúng việc.**

Trả lời: **Ta đang muốn hoàn thành điều gì, trong tiêu chuẩn nào?**

### Lớp 2: Knowledge Layer - Tri thức để hành động

Đây là nơi chứa:
- Domain knowledge
- Business rules
- Best practices
- Style guide
- API references
- Framework nội bộ
- Brand voice
- Template chuẩn

Trả lời: **Muốn làm đúng thì cần biết gì?**

### Lớp 3: Execution Layer - Cách thực thi

Phần nhiều người bỏ qua nhất.

Skill không nên chỉ nói "làm thế nào", mà còn nên chứa thứ agent có thể dùng trực tiếp:
- Script, command, workflow
- Query mẫu, file template
- Automation, scaffold code
- Checklist thao tác

Trả lời: **Làm bằng cách nào, theo từng bước có thể chạy được?**

### Lớp 4: Verification Layer - Kiểm chứng trước khi xong

**Lớp quan trọng nhất.**

Rất nhiều hệ AI thất bại không phải vì "không sinh ra được", mà vì:
- Không test
- Không đối chiếu
- Không mô phỏng
- Không xác thực với thực tế
- Không có tiêu chí pass/fail rõ ràng

Một skill mạnh phải có:
- Expected output
- Test cases
- Anti-patterns
- Checklist kiểm tra
- Sanity checks

Trả lời: **Làm sao biết thứ vừa tạo ra là đúng, dùng được, và đáng tin?**

### Lớp 5: Evolution Layer - Học từ lỗi và nâng cấp skill

Skill không phải tài liệu bất động.

Mỗi lần xảy ra:
- Lỗi
- Hallucination
- Output sai format
- Xử lý thiếu bước
- Hiểu sai business rule
- Vấp edge case
- Phải sửa tay nhiều

→ Đó là dữ liệu để cập nhật skill.

Trả lời: **Sau mỗi lần dùng, hệ skill thông minh hơn ở đâu?**

## 8 Loại Skill theo Vai trò

### 1. Knowledge Skills
**Dùng để cung cấp tri thức nền.**
- Phù hợp: viết nội dung, phân tích, tư vấn, đào tạo

### 2. Verification Skills
**Dùng để kiểm tra đầu ra.**
- Đây là nhóm tạo ra khác biệt lớn nhất giữa "AI trả lời hay" và "AI làm việc đáng tin"

### 3. Data Skills
**Dùng để đọc, xử lý, phân tích dữ liệu.**

### 4. Automation Skills
**Dùng để thực thi chuỗi thao tác lặp lại.**

### 5. Scaffolding Skills
**Dùng để dựng khung ban đầu.**

### 6. Review Skills
**Dùng để phản biện và nâng chất lượng.**

### 7. Runbook Skills
**Dùng cho tình huống vận hành rõ quy trình.**

### 8. Infra/CI Skills
**Dùng cho triển khai kỹ thuật và kiểm soát chất lượng.**

## Nguyên tắc Vàng

### Nguyên tắc 1: Một skill = một nhiệm vụ duy nhất

Không nhồi nhiều việc vào một skill.

**Sai:**
- `skill_viết_bài_kiểm_tra_đăng_facebook_tạo_ảnh`

**Đúng:**
- `write-facebook-post`
- `verify-facebook-post`
- `generate-cover-image-brief`
- `publish-social-content`

Một skill càng đơn nhiệm, agent càng dễ chọn đúng và dùng đúng.

### Nguyên tắc 2: Skill là folder, không phải 1 file

Một folder skill có thể chứa:
- Hướng dẫn
- Examples
- Scripts
- Templates
- Test cases
- Data mẫu
- Changelog

Context tốt không đến từ một đoạn text dài, mà đến từ **cấu trúc rõ**.

### Nguyên tắc 3: Luôn có verification đi kèm

Không có verification thì skill chỉ là generator.

Muốn skill trở thành năng lực thực thi đáng tin, phải có:
- Checklist
- Tiêu chí đạt
- Test case
- Lỗi thường gặp
- Cách đối chiếu

### Nguyên tắc 4: Cấu trúc tốt hơn kiểm soát cứng

**Sai lầm lớn:**
```
Bước 1 làm cái này
Bước 2 làm cái kia
Bước 3 không được lệch
Bước 4 bắt buộc câu này
Bước 5 không được khác
```
→ Agent bị "ngộp", thiếu linh hoạt, xử lý kém khi gặp biến thể.

**Cách đúng:**
```
- Xác định mục tiêu
- Cung cấp context chuẩn
- Đưa công cụ phù hợp
- Định nghĩa tiêu chí xác minh
- Cho agent đủ không gian để thích nghi
```

**Tư duy đúng:** Đừng cố điều khiển từng cử động của AI. Hãy thiết kế môi trường để AI hành động tốt.

## Cơ chế Verification: 4C Framework

### C1: Correctness - Có đúng không?
- Đúng logic?
- Đúng dữ kiện?
- Đúng quy trình?
- Đúng format?

### C2: Completeness - Có đủ không?
- Đủ phần chưa?
- Đủ đầu vào chưa?
- Có bỏ sót bước quan trọng không?

### C3: Context-fit - Có hợp ngữ cảnh không?
- Đúng ngành chưa?
- Đúng đối tượng chưa?
- Đúng mục tiêu chưa?
- Đúng mức độ kỹ thuật chưa?

### C4: Consequence - Dùng thật có ổn không?
- Nếu đem đi gửi khách hàng thì có vấn đề gì?
- Nếu chạy script thật có gây lỗi gì?
- Nếu giao cho team thì có hiểu sai không?

**Câu hỏi cuối cùng:** Nếu kết quả này được dùng ngay trong thực tế, rủi ro lớn nhất là gì?

## Công thức vận hành

```
SCOPE → SKILL → EXECUTE → VERIFY → EVOLVE
```

| Bước | Mô tả |
|------|--------|
| **SCOPE** | Xác định bài toán, mục tiêu, đầu ra |
| **SKILL** | Chọn hoặc tạo module phù hợp |
| **EXECUTE** | Cho agent thực thi với tri thức + công cụ + workflow |
| **VERIFY** | Kiểm tra bằng checklist, test, đối chiếu |
| **EVOLVE** | Cập nhật skill từ lỗi và edge case |

Đây là vòng lặp tạo ra **năng lực tích lũy**.

## Lộ trình triển khai 30 ngày

### Giai đoạn 1: Gom lại các tác vụ lặp lại
Chọn 10 tác vụ bạn làm nhiều nhất.

### Giai đoạn 2: Chuẩn hóa 5 skill đầu tiên
Ưu tiên:
- 2 skill viết nội dung
- 2 skill đào tạo/tư vấn
- 1 skill verification

### Giai đoạn 3: Gắn template + examples + checklist
Biến skill từ "hướng dẫn" thành "module dùng được".

### Giai đoạn 4: Dùng thật trên 5-10 bài toán
Theo dõi:
- Skill nào giúp tiết kiệm thời gian nhất
- Skill nào output chưa ổn
- Lỗi lặp lại ở đâu

### Giai đoạn 5: Tạo gotchas và cập nhật version
Sau mỗi lần vấp lỗi, cập nhật skill ngay.

## References

- Xem `agent-system-design` để bắt đầu thiết kế skill
- Xem `scaffold-cursor-agent-project` để tạo Cursor skill
- Xem `verify-agent-output` để kiểm tra chất lượng
- Xem `evolve-agent-skill` để nâng cấp skill

## Quy uoc noi dung

- Khong dung emoji, icon trang tri, hay ky hieu kieu icon trong bat ky markdown nao.
- Checklist: PASS, FAIL, PARTIAL, NEEDS REVISION.
- Anti-pattern: tien to [BAD] hoac "Wrong:", khong dung ky hieu Unicode.
- Tat ca skill tao theo framework nay deu phai co quy uoc nay trong `.cursor/rules/` ben trong.
- Tac vu khong trivial: lap ke hoach co buoc verify; co bang chung truoc khi coi la xong.
- Chi tiet: xem `.cursor/rules/skillai-conventions.mdc` trong thu muc nay.
