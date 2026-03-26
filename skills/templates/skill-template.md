# SKILL.md Template

---
name: your-skill-name
description: Mô tả ngắn gọn WHAT skill làm và WHEN nên dùng. Viết third-person. Max 1024 ký tự. Use when [trigger scenarios].
---

# Your Skill Name

## Purpose

[1-3 câu về mục đích của skill. Nó giải quyết bài toán gì?]

## Use When

[Khi nào nên dùng skill này? Liệt kê trigger scenarios]
- Dùng khi [tình huống 1]
- Dùng khi [tình huống 2]
- Dùng khi [tình huống 3]

## Required Inputs

[Dữ liệu đầu vào tối thiểu để skill hoạt động]
- [Input 1]
- [Input 2]
- [Input 3]

## Expected Output

[Mô tả cụ thể đầu ra mong muốn. Đầu ra như thế nào được xem là hoàn thành?]

## Execution Approach

[Bước thực hiện - đủ rõ ràng để agent hiểu nhưng không quá vi mô. 3-7 bước là tốt nhất]

1. [Bước 1]
2. [Bước 2]
3. [Bước 3]

## Quality Criteria

[Đầu ra tốt nghĩa là gì? Checklist để đánh giá]

- [ ] [Tiêu chí 1]
- [ ] [Tiêu chí 2]
- [ ] [Tiêu chí 3]

## Verification

[Cách kiểm tra đầu ra. Có thể refer đến verify-agent-output]

## Edge Cases

[Những tình huống đặc biệt dễ gây lỗi hoặc cần xử lý khác]

- **Case 1**: [Mô tả edge case và cách xử lý]
- **Case 2**: [Mô tả edge case và cách xử lý]

## Anti-Patterns

[Những cách làm SAI cần tránh]

- [BAD] [Cách sai 1]
- [BAD] [Cách sai 2]

## References

- [.cursor/rules/skillai-conventions.mdc](.cursor/rules/skillai-conventions.mdc) - Quy uoc noi dung (bat buoc, di theo skill)
- [Link đến file liên quan trong skill]
- [Link đến skill khác trong hệ thống]

## Quy uoc noi dung (di theo skill khi copy)

- Khong dung emoji, icon trang tri, hay ky hieu kieu icon trong bat ky markdown nao.
- Checklist: PASS, FAIL, PARTIAL, NEEDS REVISION.
- Anti-pattern: tien to [BAD] hoac "Wrong:", khong dung ky hieu Unicode.
- Tat ca skill tao bang template nay deu phai co:
  - `.cursor/rules/skillai-conventions.mdc` trong thu muc skill
  - Quy uoc nay duoc ghi trong section cuoi SKILL.md
- Tac vu khong trivial: lap ke hoach co buoc verify; co bang chung truoc khi coi la xong.
