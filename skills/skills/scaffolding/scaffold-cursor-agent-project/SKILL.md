---
name: scaffold-cursor-agent-project
description: Dựng khung project cho Cursor Agent Skills. Dùng khi cần tạo skill mới cho Cursor, xây dựng cấu trúc thư mục skill hoàn chỉnh với đầy đủ layers.
---

# Scaffold Cursor Agent Project

Dựng khung project cho Cursor Agent Skills - skill đầu tiên cần có khi xây dựng hệ skill.

## Khi nào dùng

- Cần tạo skill mới cho Cursor IDE
- Cần xây dựng cấu trúc thư mục skill hoàn chỉnh
- Cần đóng gói một quy trình thành skill cho Cursor agent

## Required Inputs

- Tên skill (kebab-case, max 64 ký tự)
- Mục đích skill (1-2 câu mô tả)
- Tình huống kích hoạt (trigger scenarios)
- Loại skill: personal (~/.cursor/skills/) hay project (.cursor/skills/)

## Expected Output

Thư mục skill hoàn chỉnh theo cấu trúc chuẩn:

```
skill-name/
├── SKILL.md              # Required: frontmatter + markdown body
├── intent.md             # Intent Layer
├── knowledge/            # Knowledge Layer
│   └── domain.md
├── verification/        # Verification Layer
│   ├── CHECKLIST.md
│   └── test-cases.md
├── evolution/           # Evolution Layer
│   ├── gotchas.md
│   ├── failure-cases.md
│   └── CHANGELOG.md
└── scripts/             # Execution Layer (optional)
    └── helper.py
```

## Execution Approach

### Bước 1: Xác định metadata

Xác định:
- Tên skill (kebab-case, max 64 ký tự, chỉ chữ thường/số/gạch ngang)
- Mô tả (description): viết third-person, chứa WHAT + WHEN, max 1024 ký tự
- Loại: personal hay project
- Trigger: khi nào agent nên dùng skill này

### Bước 2: Tạo cấu trúc thư mục

Tạo thư mục theo cấu trúc chuẩn:

```bash
mkdir -p skill-name/knowledge
mkdir -p skill-name/verification
mkdir -p skill-name/evolution
mkdir -p skill-name/scripts
```

### Bước 3: Viết SKILL.md

Viết file `SKILL.md` theo template chuẩn với YAML frontmatter:

```markdown
---
name: skill-name
description: Mô tả ngắn gọn. Use when [trigger scenarios].
---

# Skill Name

## Purpose
[1-2 câu về mục đích]

## Use When
- [Trigger 1]
- [Trigger 2]

## Required Inputs
- [Input 1]
- [Input 2]

## Expected Output
[Mô tả đầu ra cụ thể]

## Execution Approach
1. [Bước 1]
2. [Bước 2]

## Quality Criteria
- [ ] [Tiêu chí 1]
- [ ] [Tiêu chí 2]

## Verification
[Cách kiểm tra bằng verify-agent-output]

## Edge Cases
- [Edge case 1]
- [Edge case 2]
```

### Bước 4: Tạo các file layer

Tạo file cho từng layer:
- `intent.md` - Mục tiêu và đầu ra mong muốn
- `knowledge/domain.md` - Tri thức nền
- `verification/CHECKLIST.md` - Checklist kiểm tra
- `evolution/CHANGELOG.md` - Lịch sử thay đổi

### Bước 5: Verify bằng verify-agent-output

Dùng verify-agent-output kiểm tra skill vừa tạo.

## Quality Criteria

- [ ] Tên skill đúng format (kebab-case, max 64 ký tự)
- [ ] Description viết third-person, chứa WHAT + WHEN
- [ ] SKILL.md có frontmatter đúng định dạng
- [ ] Cấu trúc thư mục đầy đủ 5 layers
- [ ] Mỗi layer có nội dung cụ thể, không trống
- [ ] Verification layer có checklist cụ thể
- [ ] Evolution layer có CHANGELOG.md

## Edge Cases

- **Tên trùng**: Kiểm tra xem đã có skill tên tương tự chưa
- **Scope quá rộng**: Tách thành nhiều skill nhỏ hơn
- **Scope quá hẹp**: Gom lại thành 1 skill nếu các phần quá liên quan
- **Thiếu knowledge**: Thêm examples vào knowledge/ trước khi dùng

- [SKILL.md](SKILL.md) - Hướng dẫn chính
- [.cursor/rules/skillai-conventions.mdc](.cursor/rules/skillai-conventions.mdc) - Quy uoc noi dung (di theo skill khi copy)

## Quy uoc noi dung

- Khong dung emoji, icon trang tri, hay ky hieu kieu icon trong bat ky markdown nao.
- Checklist: PASS, FAIL, PARTIAL, NEEDS REVISION.
- Anti-pattern: tien to [BAD] hoac "Wrong:", khong dung ky hieu Unicode.
- Tat ca skill tao bang skill nay deu phai co `.cursor/rules/` ben trong, mang quy uoc di.
- Tac vu khong trivial: lap ke hoach co buoc verify; co bang chung truoc khi coi la xong.
- Chi tiet: xem `.cursor/rules/skillai-conventions.mdc` trong thu muc nay.
