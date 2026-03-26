---
name: evolve-agent-skill
description: Học từ lỗi và nâng cấp agent/skill sau mỗi lần sử dụng. Dùng khi agent thất bại, output không đạt, gặp edge case, hoặc muốn cải thiện skill.
---

# Evolve Agent Skill

Học từ lỗi và nâng cấp agent/skill sau mỗi lần sử dụng.

## Khi nào dùng

- Sau khi dùng skill và gặp vấn đề
- Khi agent output sai format, thiếu bước, hoặc hallucination
- Khi gặp edge case chưa được xử lý
- Định kỳ review và cải thiện skill
- Khi muốn nâng cấp skill từ v1 lên v2

## Giới thiệu Evolution Layer

Evolution Layer là lớp quan trọng nhất để skill trở nên thông minh hơn theo thời gian. Không giống documentation tĩnh, Evolution Layer là "bộ nhớ vận hành" tích lũy.

## Cấu trúc Evolution Layer

```
evolution/
├── gotchas.md          # Những lỗi thường gặp
├── failure-cases.md    # Các trường hợp thất bại
├── edge-cases.md       # Edge cases đã gặp
├── lessons-learned.md  # Bài học rút ra
├── improvements.md     # Ideas cải tiến
└── CHANGELOG.md        # Lịch sử thay đổi
```

## Chi tiết từng file

### gotchas.md

Những lỗi/phím tắt/caveat mà người dùng skill cần biết.

```markdown
# Gotchas

## Common Pitfalls

### 1. [Tên lỗi]
**Vấn đề**: [Mô tả lỗi]
**Nguyên nhân**: [Tại sao lỗi xảy ra]
**Cách nhận biết**: [Dấu hiệu nhận biết]
**Cách xử lý**: [Cách fix]
**Cách phòng ngừa**: [Cách tránh]

### 2. ...
```

### failure-cases.md

Các trường hợp thất bại cụ thể đã xảy ra.

```markdown
# Failure Cases

## Case 1: [Tên case]
**Ngày**: [Ngày xảy ra]
**Ngữ cảnh**: [Tình huống ban đầu]
**Xảy ra gì**: [Mô tả thất bại]
**Tác động**: [Hậu quả]
**Root cause**: [Nguyên nhân gốc]
**Resolution**: [Cách fix]
**Lessons**: [Bài học]

## Case 2: ...
```

### edge-cases.md

Các edge case đã gặp và cách xử lý.

```markdown
# Edge Cases

## Case 1: [Tên edge case]
**Mô tả**: [Edge case là gì]
**Thường xuất hiện khi**: [Tình huống trigger]
**Xử lý đúng**: [Cách xử lý đúng]
**Sai**: [Cách sai đã từng làm]
**Status**: Handled / Needs Fix / Workaround

## Case 2: ...
```

### CHANGELOG.md

```markdown
# Changelog

## v1.3 - [Ngày]
### Added
- [Tính năng mới]

### Changed
- [Thay đổi]

### Fixed
- [Bug fix]

### Removed
- [Tính năng bị loại bỏ]

## v1.2 - [Ngày]
...
```

## Quy trình Evolution

### Bước 1: Nhận diện vấn đề

Khi xảy ra vấn đề:
- Ghi nhận ngữ cảnh (context)
- Mô tả vấn đề cụ thể
- Xác định loại vấn đề:
  - Hallucination?
  - Missing steps?
  - Wrong format?
  - Edge case?
  - Knowledge gap?
  - Tool error?

### Bước 2: Phân loại và ghi nhận

Ghi vào file phù hợp:

```
Nếu là lỗi chung → gotchas.md
Nếu là thất bại cụ thể → failure-cases.md
Nếu là edge case → edge-cases.md
Nếu là bài học → lessons-learned.md
```

### Bước 3: Xác định root cause

Tìm nguyên nhân gốc:
- Intent không rõ?
- Knowledge thiếu?
- Execution có lỗi?
- Verification không đủ?

### Bước 4: Đề xuất fix

- **Quick fix**: Sửa ngay trong SKILL.md
- **Medium fix**: Thêm vào verification checklist
- **Long-term fix**: Tạo test case, thêm examples

### Bước 5: Cập nhật CHANGELOG

Luôn cập nhật CHANGELOG khi có thay đổi.

## Evolution Checklist

Mỗi lần evolution, đảm bảo:

- [ ] Vấn đề được ghi nhận vào file phù hợp
- [ ] Root cause được phân tích
- [ ] Fix được áp dụng vào skill
- [ ] CHANGELOG được cập nhật
- [ ] Có test/verification cho fix mới

## Templates

### Template ghi nhận failure

```markdown
## [Tên failure]

**Date**: YYYY-MM-DD
**Skill**: [Tên skill]
**Severity**: Critical / High / Medium / Low
**Context**: [Ngữ cảnh]

**What happened**: [Mô tả]
**Expected**: [Đáng lẽ phải ra sao]
**Actual**: [Thực tế ra sao]

**Root cause**: [Nguyên nhân gốc]
**Fix applied**: [Cách fix]
**Prevention**: [Cách phòng ngừa]
```

### Template ghi nhận lesson

```markdown
## [Tên lesson]

**Date**: YYYY-MM-DD
**Source**: [Từ đâu - failure, observation, suggestion]

**Lesson**: [Bài học ngắn gọn]

**Detail**: [Giải thích chi tiết]

**Applied to**: [Skill nào được update]

**Action**: [Cụ thể phải làm gì]
```

## Review Định Kỳ

Mỗi tuần/tháng, nên:

1. **Review failure-cases**: Có pattern nào không?
2. **Review edge-cases**: Đã xử lý hết chưa?
3. **Review gotchas**: Còn lỗi mới nào?
4. **Update CHANGELOG**: Đảm bảo đầy đủ
5. **Test skill với known issues**: Verify fix đã hoạt động

## Công thức nhớ

```
SKILL → USE → FAIL → RECORD → FIX → UPDATE
```

1. **SKILL**: Xây skill theo cấu trúc
2. **USE**: Dùng trong thực tế
3. **FAIL**: Gặp vấn đề (sẽ gặp)
4. **RECORD**: Ghi nhận vào evolution layer
5. **FIX**: Áp dụng fix vào skill
6. **UPDATE**: Cập nhật CHANGELOG

## References

- Xem `verify-agent-output` để nhận diện vấn đề cần evolve
- Xem `agent-system-design` để hiểu cấu trúc skill

## Quy uoc noi dung

- Khong dung emoji, icon trang tri, hay ky hieu kieu icon trong bat ky markdown nao.
- Trang thai vu parallax: HANDLED, NEEDS_FIX, WORKAROUND — khong dung emoji.
- Checklist: PASS, FAIL, PARTIAL, NEEDS REVISION.
- Anti-pattern: tien to [BAD] hoac "Wrong:", khong dung ky hieu Unicode.
- Muc do nghiem trong: CRITICAL, HIGH, MEDIUM, LOW — khong dung icon cam xuc.
- Tac vu khong trivial: lap ke hoach co buoc verify; co bang chung truoc khi coi la xong.
- Chi tiet: xem `.cursor/rules/skillai-conventions.mdc` trong thu muc nay.
