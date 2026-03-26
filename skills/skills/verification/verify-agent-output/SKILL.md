---
name: verify-agent-output
description: Kiểm chứng đầu ra của agent và skill bằng 4C framework. Dùng sau khi agent tạo output, sau khi xây skill mới, hoặc khi cần đánh giá chất lượng.
---

# Verify Agent Output

Kiểm chứng đầu ra của agent và skill bằng 4C framework.

## Khi nào dùng

- Sau khi agent tạo output quan trọng
- Sau khi xây skill mới
- Trước khi giao sản phẩm cho khách hàng/team
- Khi cần đánh giá chất lượng một skill hoặc agent
- Trước khi commit/production deployment

## 4C Framework - Cấu trúc kiểm tra

### C1: Correctness - Có đúng không?

```
□ Logic đúng?
□ Dữ kiện chính xác?
□ Quy trình đúng chuẩn?
□ Format đúng spec?
□ Type-safe, không có type errors?
□ No syntax errors?
□ No security vulnerabilities?
□ No hallucinations (với LLM outputs)?
```

### C2: Completeness - Có đủ không?

```
□ Đủ các phần bắt buộc chưa?
□ Đủ đầu vào cần thiết chưa?
□ Có bỏ sót bước quan trọng nào không?
□ Dependencies đầy đủ?
□ Error handling đầy đủ?
□ Documentation đầy đủ?
□ Tests đầy đủ?
□ Edge cases được cover?
```

### C3: Context-fit - Có hợp ngữ cảnh không?

```
□ Đúng ngành/domain?
□ Đúng đối tượng người dùng?
□ Đúng mục tiêu/business goal?
□ Đúng mức độ kỹ thuật?
□ Phù hợp brand voice/style?
□ Phù hợp culture/organization?
□ Đúng language/locale?
□ Phù hợp với constraints (time, budget)?
```

### C4: Consequence - Dùng thật có ổn không?

```
□ Nếu gửi khách hàng: có vấn đề gì không?
□ Nếu chạy production: có gây lỗi gì không?
□ Nếu giao team: có hiểu sai không?
□ Rủi ro lớn nhất là gì?
□ Worst case scenario?
□ Có data privacy concerns?
□ Có security concerns?
□ Có legal/compliance concerns?
```

## Verification Checklist Template

Dán vào đầu ra để verify:

```markdown
## Verification Report

**Date**: [Ngày verify]
**Skill/Output**: [Tên skill/output được verify]
**Verifier**: [Agent/User]

### C1: Correctness
- [ ] [ ] Item 1
- [ ] [ ] Item 2
**Status**: PASS / PARTIAL / FAIL
**Notes**: [Ghi chú nếu có vấn đề]

### C2: Completeness
- [ ] [ ] Item 1
- [ ] [ ] Item 2
**Status**: PASS / PARTIAL / FAIL
**Notes**: [Ghi chú nếu có vấn đề]

### C3: Context-fit
- [ ] [ ] Item 1
- [ ] [ ] Item 2
**Status**: PASS / PARTIAL / FAIL
**Notes**: [Ghi chú nếu có vấn đề]

### C4: Consequence
- [ ] [ ] Item 1
- [ ] [ ] Item 2
**Status**: PASS / PARTIAL / FAIL
**Notes**: [Ghi chú nếu có vấn đề]

### Overall
**Result**: PASS / NEEDS REVISION / FAIL

**Summary**: [Tóm tắt kết quả]
**Action Required**: [Nếu cần sửa, ghi rõ cần sửa gì]
```

## Specific Checklists

### Cho SKILL.md

```markdown
### SKILL.md Checklist
- [ ] Description viết third-person
- [ ] Description chứa WHAT + WHEN
- [ ] Có Purpose rõ ràng
- [ ] Có Use When trigger scenarios
- [ ] Có Required Inputs đầy đủ
- [ ] Có Expected Output định nghĩa cụ thể
- [ ] Có Execution Approach
- [ ] Có Quality Criteria
- [ ] Có Verification section
- [ ] Có Edge Cases
- [ ] SKILL.md < 500 lines
- [ ] Không có time-sensitive info
- [ ] Consistent terminology
```

### Cho Code/Implementation

```markdown
### Code Checklist
- [ ] Logic đúng, handles edge cases
- [ ] No security vulnerabilities
- [ ] No syntax errors
- [ ] Tests pass
- [ ] Error handling đầy đủ
- [ ] Follows style conventions
- [ ] Documentation updated
- [ ] Dependencies documented
- [ ] No hardcoded secrets
- [ ] Handles missing inputs gracefully
```

### Cho Content/Writing

```markdown
### Content Checklist
- [ ] Đúng đối tượng người đọc
- [ ] Đúng ngữ cảnh/mục đích
- [ ] Ngôn ngữ rõ ràng, không mơ hồ
- [ ] Không có lỗi fact
- [ ] Có structure/logic flow rõ
- [ ] Đủ chi tiết (không thiếu, không thừa)
- [ ] Tone/phong cách phù hợp
- [ ] Call-to-action rõ ràng (nếu cần)
```

## Anti-Patterns

Những lỗi thường gặp cần check:

```
[BAD] Hallucination: Agent tạo ra thông tin không có thật
[BAD] Incomplete: Bỏ sót steps quan trọng
[BAD] Wrong format: Output không đúng spec
[BAD] Over-engineering: Làm phức tạp hơn cần thiết
[BAD] Under-engineering: Thiếu error handling, edge cases
[BAD] Stale info: Dùng thông tin cũ, không còn đúng
[BAD] Inconsistent: Terminology thay đổi giữa các phần
[BAD] No verification: Không test, không check
```

## Output Cuối Cùng

Sau khi verify, luôn trả lời câu hỏi:

> **"Nếu kết quả này được dùng ngay trong thực tế, rủi ro lớn nhất là gì?"**

Câu hỏi này nâng chất lượng từ "có vẻ ổn" lên "đủ tin cậy để dùng".

## References

- Xem `evolve-agent-skill` để cập nhật skill từ verification failures
- Xem `agent-system-design` để hiểu nguyên tắc thiết kế

## Quy uoc noi dung

- Khong dung emoji, icon trang tri, hay ky hieu kieu icon trong bat ky markdown nao.
- Ket qua verification: PASS, FAIL, PARTIAL, NEEDS REVISION — khong dung emoji.
- Anti-pattern: tien to [BAD] hoac "Wrong:", khong dung ky hieu Unicode.
- Checklist trong verification reports deu phai dung nhan chu, khong dung ky hieu cam xuc.
- Tac vu khong trivial: lap ke hoach co buoc verify; co bang chung truoc khi coi la xong.
- Chi tiet: xem `.cursor/rules/skillai-conventions.mdc` trong thu muc nay.
