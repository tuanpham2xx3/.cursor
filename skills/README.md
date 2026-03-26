# SKILLAI - Personal AI Agent OS

Hệ thống skill cho việc xây dựng, vận hành và mở rộng các AI agent và skill system. Cấu trúc bám **5 lớp** + **playbook vận hành** (plan / verify / subagent / filesystem-as-context) trong `docs/agent-playbook.md`.

## Kiến trúc 5-Layer Model

Mỗi skill trong hệ thống này được thiết kế theo 5 lớp:

| Lớp | Chức năng | Câu hỏi |
|------|-----------|----------|
| **Intent** | Mục tiêu cần đạt | Ta đang muốn hoàn thành điều gì? |
| **Knowledge** | Tri thức để hành động | Muốn làm đúng thì cần biết gì? |
| **Execution** | Cách thực thi | Làm bằng cách nào, theo từng bước? |
| **Verification** | Kiểm chứng | Làm sao biết thứ vừa tạo ra là đúng? |
| **Evolution** | Học từ lỗi | Sau mỗi lần dùng, hệ thông minh hơn ở đâu? |

## Phân loại Skill (8 loại)

```
skills/
├── master/              # Skill hướng dẫn xây skill
│   └── agent-system-design/
├── scaffolding/         # Dựng khung ban đầu
│   ├── scaffold-cursor-agent-project/
│   ├── scaffold-standalone-agent/
│   └── scaffold-rag-system/
├── verification/        # Kiểm tra đầu ra
│   └── verify-agent-output/
├── evolution/           # Học từ lỗi & nâng cấp
│   └── evolve-agent-skill/
└── knowledge/           # Tri thức nền
    └── skill-framework-guide/
```

## Luồng vận hành cốt lõi

```
SCOPE → SKILL → EXECUTE → VERIFY → EVOLVE
```

1. **SCOPE**: Xác định bài toán, mục tiêu, đầu ra
2. **SKILL**: Chọn hoặc tạo module phù hợp
3. **EXECUTE**: Cho agent thực thi với tri thức + công cụ + workflow
4. **VERIFY**: Kiểm tra bằng checklist, test, đối chiếu
5. **EVOLVE**: Cập nhật skill từ lỗi và edge case

## Cách sử dụng

### Khi cần xây một skill mới
```
1. Dùng agent-system-design để thiết kế kiến trúc
2. Dùng scaffold-* phù hợp để dựng khung
3. Dùng verify-agent-output để kiểm tra
4. Dùng evolve-agent-skill để cập nhật từ thực tế
```

### Khi cần verify output
```
Dùng verify-agent-output với 4C framework:
- Correctness: Có đúng không?
- Completeness: Có đủ không?
- Context-fit: Có hợp ngữ cảnh không?
- Consequence: Dùng thật có ổn không?
```

## Quy ước đặt tên

- **Tên thư mục**: kebab-case, mô tả rõ chức năng
- **Tên file**: SKILL.md, TEMPLATE.md, CHECKLIST.md, EXAMPLES.md
- **Version**: v{MAJOR}.{MINOR} trong CHANGELOG.md

## Quy ước nội dung (dự án SKILLAI)

- **Không dùng icon / emoji** trong markdown và tài liệu của repo này (kể cả checklist). Dùng chữ: PASS, FAIL, PARTIAL, NEEDS REVISION, BAD pattern, v.v.
- Playbook vận hành agent (plan mode, subagent, verify trước khi xong, file system = context): xem [docs/agent-playbook.md](docs/agent-playbook.md).
- Tổng quan cấu trúc skill: xem [docs/overview.md](docs/overview.md).

## Thư mục hỗ trợ

- `references/`: Tài liệu tham chiếu dài, spec (context engine — đọc khi cần)
- `scripts/`: Script / lệnh chạy được
- `templates/`: File template dùng chung
- `docs/`: Tài liệu kiến trúc và hướng dẫn chi tiết
- `outputs/`: Nơi lưu kết quả thực thi
- `logs/`: Theo dõi quá trình
- `lessons/`: Bài học rút ra từ thực tế
