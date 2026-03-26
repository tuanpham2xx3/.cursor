---
name: scaffold-standalone-agent
description: Dựng khung project cho standalone AI agent (Claude Desktop, n8n, custom bot). Dùng khi cần tạo agent độc lập, không phụ thuộc Cursor IDE.
---

# Scaffold Standalone Agent

Dựng khung project cho standalone AI agent - agent chạy độc lập (Claude Desktop, n8n, custom bot, v.v.).

## Khi nào dùng

- Cần tạo Claude Desktop agent với custom instructions
- Cần xây dựng n8n workflow với AI node
- Cần deploy custom AI bot (Discord, Slack, Telegram)
- Cần tạo agent với system prompt và tools riêng
- Cần xây dựng AI assistant cho website/app

## Required Inputs

- Tên agent
- Mục đích sử dụng (use case chính)
- Nền tảng triển khai (Claude Desktop, n8n, custom bot, web, etc.)
- Tools/capabilities cần thiết
- Knowledge base đi kèm (nếu có)

## Expected Output

Cấu trúc thư mục agent hoàn chỉnh:

```
agent-name/
├── SKILL.md              # System prompt / main instructions
├── intent.md             # Intent Layer
├── knowledge/            # Knowledge Layer
│   ├── domain.md
│   ├── style-guide.md
│   ├── examples-good.md
│   └── examples-bad.md
├── tools/                # Tools & capabilities
│   ├── tool-1.md
│   └── tool-2.md
├── workflows/            # Execution Layer
│   ├── main-workflow.md
│   └── sub-workflows/
├── verification/         # Verification Layer
│   ├── CHECKLIST.md
│   └── test-conversations.md
└── evolution/            # Evolution Layer
    ├── gotchas.md
    ├── failure-cases.md
    └── CHANGELOG.md
```

## Execution Approach

### Bước 1: Xác định Intent

Viết `intent.md` trả lời:
- Agent này là ai? (persona)
- Làm gì? (capabilities)
- Không làm gì? (boundaries)
- Đầu ra như thế nào là tốt?
- Ngữ cảnh sử dụng?

### Bước 2: Thiết kế System Prompt

Viết phần core instructions trong `SKILL.md`:

```markdown
---
name: agent-name
description: [Mô tả WHAT + WHEN]
---

# Agent Name

## Identity
[Bạn là ai? Mô tả persona]

## Core Purpose
[Mục đích chính, 1-2 câu]

## Boundaries
- [Được phép làm gì]
- [KHÔNG làm gì]

## Tone & Style
[Giọng văn, phong cách giao tiếp]

## Workflow
[Bước thực hiện khi nhận request]

## Handling Edge Cases
[Cách xử lý khi không chắc chắn / thiếu thông tin]
```

### Bước 3: Xây dựng Knowledge Layer

Tạo các file tri thức:
- `knowledge/domain.md` - Domain knowledge cần thiết
- `knowledge/style-guide.md` - Style guide riêng (nếu có)
- `knowledge/examples-good.md` - Ví dụ output tốt
- `knowledge/examples-bad.md` - Ví dụ output kém

### Bước 4: Định nghĩa Tools/Capabilities

Trong `tools/`:
- Mô tả từng tool/capability
- Input/output của mỗi tool
- Khi nào dùng tool nào
- Limitations của mỗi tool

### Bước 5: Thiết kế Workflow

Trong `workflows/`:
- `main-workflow.md` - Luồng chính
- Các sub-workflow cho từng use case cụ thể

### Bước 6: Verify bằng verify-agent-output

Chạy verify với 4C framework:
- Correctness: Prompt có đúng intent không?
- Completeness: Đủ context chưa?
- Context-fit: Phù hợp nền tảng triển khai chưa?
- Consequence: Agent có thể gây hại gì không?

## Platform-Specific Notes

### Claude Desktop (~/.claude/)
```
.directive/
├── .system-prompt.md
├── projects/
│   └── agent-name/
│       ├── SKILL.md
│       └── knowledge/
```

### n8n
```
nodes/
├── agent-name/
│   ├── node.ts
│   ├── operations/
│   └── verification/
```

### Custom Bot (Discord/Slack/Telegram)
```
bot/
├── src/
│   ├── agent.ts
│   └── handlers/
├── config/
│   └── system-prompt.md
└── tests/
```

## Quality Criteria

- [ ] Intent rõ ràng, đầu ra được định nghĩa cụ thể
- [ ] System prompt viết third-person, đủ dài để có context, đủ ngắn để không overflow
- [ ] Có examples cụ thể (tốt + xấu)
- [ ] Có verification checklist cụ thể
- [ ] Có edge cases được xử lý
- [ ] Phù hợp với nền tảng triển khai

## Edge Cases

- **Prompt quá dài**: Dùng progressive disclosure, chỉ load khi cần
- **Hallucination**: Thêm explicit reminders về boundaries trong prompt
- **Tool calling sai**: Thêm explicit instructions về khi nào dùng tool nào
- **Missing context**: Định nghĩa rõ "khi không biết thì hỏi lại"

## References

- Xem `agent-system-design` cho nguyên tắc thiết kế
- Xem `verify-agent-output` để verify agent sau khi tạo
- Xem `evolve-agent-skill` để cập nhật agent từ thực tế

## Quy uoc noi dung

- Khong dung emoji, icon trang tri, hay ky hieu kieu icon trong bat ky markdown nao.
- Checklist: PASS, FAIL, PARTIAL, NEEDS REVISION.
- Anti-pattern: tien to [BAD] hoac "Wrong:", khong dung ky hieu Unicode.
- Tat ca agent tao bang skill nay deu phai co quy uoc nay trong system prompt hoac README di kem.
- Tac vu khong trivial: lap ke hoach co buoc verify; co bang chung truoc khi coi la xong.
- Chi tiet: xem `.cursor/rules/skillai-conventions.mdc` trong thu muc nay.
