---
name: agent-system-design
description: Thiết kế kiến trúc hệ thống agent và skill theo mô hình 5 lớp. Dùng khi cần xây dựng agent mới, thiết kế skill system, hoặc cải tổ hệ thống năng lực hiện có.
---

# Agent System Design

Hướng dẫn thiết kế agent và skill system theo mô hình 5 lớp có cấu trúc.

## Khi nào dùng

- Cần xây dựng agent/AI assistant mới
- Cần thiết kế hệ thống skill cho cá nhân hoặc team
- Cần cải tổ hoặc mở rộng skill system hiện có
- Cần đóng gói quy trình thành năng lực tái sử dụng

## Mô hình 5 Lớp

### Lớp 1: Intent Layer

**Mục tiêu**: Xác định rõ bài toán, đầu ra, tiêu chuẩn đúng/sai.

Trả lời các câu hỏi:
- Agent này dùng để làm gì?
- Đầu ra như thế nào được xem là hoàn thành?
- Tiêu chuẩn đúng/sai là gì?
- Phạm vi xử lý đến đâu?

**Output**: Một `intent.md` ngắn gọn (dưới 200 từ).

### Lớp 2: Knowledge Layer

**Mục tiêu**: Cung cấp tri thức để agent hành động đúng.

Chứa:
- Domain knowledge, business rules
- Best practices, style guide
- API references, framework nội bộ
- Brand voice, template chuẩn
- Examples tốt và xấu

**Output**: Thư mục `knowledge/` với các file markdown.

### Lớp 3: Execution Layer

**Mục tiêu**: Cung cấp cách thực thi cụ thể.

Chứa:
- Script, command, workflow
- Query mẫu, file template
- Automation, scaffold code
- Checklist thao tác

**Output**: Thư mục `scripts/` hoặc `workflows/`.

### Lớp 4: Verification Layer

**Mục tiêu**: Kiểm chứng đầu ra trước khi xong.

Chứa:
- Expected output definition
- Test cases, anti-patterns
- Checklist kiểm tra
- Sanity checks, compare expected vs actual

**Output**: Thư mục `verification/` với `CHECKLIST.md`.

### Lớp 5: Evolution Layer

**Mục tiêu**: Học từ lỗi và nâng cấp skill.

Chứa:
- `gotchas.md` - những lỗi thường gặp
- `failure-cases.md` - các trường hợp thất bại
- `edge-cases.md` - edge cases đã gặp
- `CHANGELOG.md` - lịch sử thay đổi

## Cấu trúc thư mục skill chuẩn

```
skill-name/
├── SKILL.md              # Required: hướng dẫn chính
├── intent.md             # Mục tiêu, đầu ra
├── knowledge/            # Tri thức nền
│   ├── domain.md
│   └── examples.md
├── verification/        # Kiểm chứng
│   ├── CHECKLIST.md
│   └── test-cases.md
├── evolution/           # Học từ lỗi
│   ├── gotchas.md
│   ├── failure-cases.md
│   └── CHANGELOG.md
└── scripts/             # Script chạy được (optional)
    └── helper.sh
```

## Thiết kế Skill - Checklist

Trước khi tạo skill, trả lời:

- [ ] **Một skill = một nhiệm vụ duy nhất** (không nhồi nhiều việc)
- [ ] **Skill là folder, không phải 1 file** (đủ context cấu trúc)
- [ ] **Luôn có verification đi kèm** (biến generator thành năng lực)
- [ ] **Cấu trúc tốt hơn kiểm soát cứng** (đủ linh hoạt, không ngộp agent)

## 8 Loại Skill theo Vai trò

| Loại | Mục đích | Ví dụ |
|------|----------|-------|
| Knowledge | Cung cấp tri thức nền | domain-overview, brand-voice |
| Verification | Kiểm tra đầu ra | verify-proposal, verify-code |
| Data | Đọc, xử lý, phân tích dữ liệu | analyze-report, clean-data |
| Automation | Thực thi chuỗi thao tác lặp lại | create-folder-structure |
| Scaffolding | Dựng khung ban đầu | scaffold-project, scaffold-agent |
| Review | Phản biện và nâng chất lượng | review-business-logic |
| Runbook | Tình huống vận hành có quy trình rõ | client-onboarding, bug-triage |
| Infra/CI | Triển khai kỹ thuật | deploy-app, ci-checklist |

## Các bước thiết kế

### Bước 1: Xác định tác vụ lặp lại có giá trị cao

Ưu tiên những việc:
- Làm nhiều lần, dễ sai, tốn thời gian
- Có format lặp lại, có thể chuẩn hóa

### Bước 2: Tách thành unit độc lập

Thay vì 1 skill lớn, tách thành nhiều skill nhỏ, mỗi skill 1 nhiệm vụ.

### Bước 3: Đóng gói dạng folder

Theo cấu trúc chuẩn ở trên.

### Bước 4: Viết SKILL.md

Theo template chuẩn:

```markdown
---
name: skill-name
description: Mô tả ngắn (WHAT + WHEN)
---

# Skill Name

## Purpose
[Skill này dùng để làm gì]

## Use When
[Trigger hoặc tình huống sử dụng]

## Required Inputs
[Dữ liệu đầu vào tối thiểu]

## Expected Output
[Định nghĩa rõ đầu ra]

## Execution Approach
[Bước thực hiện - đủ rõ, không quá vi mô]

## Quality Criteria
[Đầu ra tốt nghĩa là gì]

## Verification
[Cách kiểm tra]

## Edge Cases
[Những tình huống dễ sai]

## References
[Link đến file khác trong skill]
```

### Bước 5: Chạy verify-agent-output

Dùng 4C framework kiểm tra skill trước khi dùng thật.

### Bước 6: Ghi nhận lesson learned

Dùng evolve-agent-skill cập nhật sau mỗi lần dùng.

## Công thức vận hành

```
SCOPE → SKILL → EXECUTE → VERIFY → EVOLVE
```

## References

- Xem `verify-agent-output` để kiểm tra skill sau khi tạo
- Xem `evolve-agent-skill` để cập nhật skill sau khi dùng
- Xem `skill-framework-guide` để hiểu sâu framework 5 lớp

## Quy uoc noi dung

- Khong dung emoji, icon trang tri, hay ky hieu kieu icon trong bat ky markdown nao.
- Checklist: PASS, FAIL, PARTIAL, NEEDS REVISION.
- Anti-pattern: tien to [BAD] hoac "Wrong:", khong dung ky hieu Unicode.
- Tac vu khong trivial: lap ke hoach co buoc verify; co bang chung truoc khi coi la xong.
- Chi tiet: xem `.cursor/rules/skillai-conventions.mdc` trong thu muc nay.
