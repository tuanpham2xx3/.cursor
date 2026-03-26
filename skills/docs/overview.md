# SKILLAI - Hệ thống Skill hoàn chỉnh

## Tổng quan

SKILLAI là hệ thống skill hoàn chỉnh theo mô hình **5-Layer Architecture**, được thiết kế để xây dựng, vận hành và mở rộng các AI agent và skill system.

## Cấu trúc

```
SKILLAI/
├── README.md                    # Tổng quan hệ thống
├── skills/                      # Thư viện skill
│   ├── master/                  # Skill hướng dẫn xây skill
│   │   └── agent-system-design/
│   ├── scaffolding/             # Dựng khung ban đầu
│   │   ├── scaffold-cursor-agent-project/
│   │   ├── scaffold-standalone-agent/
│   │   └── scaffold-rag-system/
│   ├── verification/            # Kiểm tra đầu ra
│   │   └── verify-agent-output/
│   ├── evolution/               # Học từ lỗi & nâng cấp
│   │   └── evolve-agent-skill/
│   └── knowledge/               # Tri thức nền
│       └── skill-framework-guide/
├── references/                  # Tham chiếu dài (context engine)
├── scripts/                     # Script chạy được
├── templates/                   # Template dùng chung
│   ├── skill-template.md
│   ├── verification-checklist.md
│   └── changelog-template.md
├── docs/                        # Tài liệu (kèm agent-playbook.md)
├── outputs/                     # Kết quả thực thi
├── logs/                        # Theo dõi quá trình
└── lessons/                     # Bài học rút ra
```

## 5 Lớp của mỗi Skill

| Lớp | Chức năng | Câu hỏi |
|-----|-----------|---------|
| **Intent** | Mục tiêu cần đạt | Ta đang muốn hoàn thành điều gì? |
| **Knowledge** | Tri thức để hành động | Muốn làm đúng thì cần biết gì? |
| **Execution** | Cách thực thi | Làm bằng cách nào, theo từng bước? |
| **Verification** | Kiểm chứng | Làm sao biết thứ vừa tạo ra là đúng? |
| **Evolution** | Học từ lỗi | Sau mỗi lần dùng, hệ thông minh hơn ở đâu? |

## Danh sách Skill

### 1. Master - agent-system-design
**Thiết kế kiến trúc hệ thống agent và skill**

Dùng khi cần xây dựng agent mới, thiết kế skill system, hoặc cải tổ hệ thống năng lực hiện có.

### 2. Scaffolding - scaffold-cursor-agent-project
**Dựng khung Cursor Agent Skills**

Dùng khi cần tạo skill mới cho Cursor IDE, xây dựng cấu trúc thư mục skill hoàn chỉnh.

### 3. Scaffolding - scaffold-standalone-agent
**Dựng khung standalone AI agent**

Dùng khi cần tạo agent độc lập (Claude Desktop, n8n, custom bot).

### 4. Scaffolding - scaffold-rag-system
**Dựng khung hệ thống RAG**

Dùng khi cần xây dựng AI Q&A system, document search, hoặc knowledge retrieval.

### 5. Verification - verify-agent-output
**Kiểm chứng bằng 4C Framework**

Dùng sau khi agent tạo output, sau khi xây skill mới, hoặc khi cần đánh giá chất lượng.

### 6. Evolution - evolve-agent-skill
**Học từ lỗi và nâng cấp skill**

Dùng khi agent thất bại, output không đạt, gặp edge case, hoặc muốn cải thiện skill.

### 7. Knowledge - skill-framework-guide
**Hướng dẫn chi tiết về framework**

Dùng khi cần hiểu sâu về cách thiết kế skill system, nguyên tắc vàng, và lộ trình triển khai.

## Luồng vận hành

```
SCOPE → SKILL → EXECUTE → VERIFY → EVOLVE
```

1. **SCOPE**: Xác định bài toán, mục tiêu, đầu ra
2. **SKILL**: Chọn hoặc tạo module phù hợp
3. **EXECUTE**: Cho agent thực thi với tri thức + công cụ + workflow
4. **VERIFY**: Kiểm tra bằng checklist (4C Framework), test, đối chiếu
5. **EVOLVE**: Cập nhật skill từ lỗi và edge case

## 4C Framework

| Ký hiệu | Tên | Nội dung |
|---------|-----|----------|
| **C1** | Correctness | Có đúng không? (logic, dữ kiện, format) |
| **C2** | Completeness | Có đủ không? (phần, bước, inputs) |
| **C3** | Context-fit | Có hợp ngữ cảnh không? (ngành, đối tượng) |
| **C4** | Consequence | Dùng thật có ổn không? (rủi ro, tác động) |

## Nguyên tắc Vàng

1. **Một skill = một nhiệm vụ duy nhất**
2. **Skill là folder, không phải 1 file**
3. **Luôn có verification đi kèm**
4. **Cấu trúc tốt hơn kiểm soát cứng**

## Playbook vận hành agent

Nội dung song song với playbook kiểu Claude Code (plan mode, subagent, verify trước khi xong, filesystem = context, tránh over-constrain): xem [agent-playbook.md](agent-playbook.md).

## Quy ước dự án

- **Không dùng icon / emoji** trong tài liệu và skill markdown của repo SKILLAI. Dùng nhãn chữ (PASS, FAIL, PARTIAL, NEEDS REVISION, BAD pattern).

## Cách bắt đầu

### Bước 1: Đọc skill-framework-guide
Hiểu sâu về mô hình 5 lớp và nguyên tắc thiết kế.

### Bước 2: Chọn scaffold phù hợp
- Cần skill cho Cursor → `scaffold-cursor-agent-project`
- Cần standalone agent → `scaffold-standalone-agent`
- Cần RAG system → `scaffold-rag-system`

### Bước 3: Tạo skill mới
Theo hướng dẫn trong scaffold skill đã chọn.

### Bước 4: Verify bằng 4C
Dùng `verify-agent-output` để kiểm tra skill vừa tạo.

### Bước 5: Sử dụng và cải thiện
Dùng skill trong thực tế, ghi nhận lỗi vào `evolve-agent-skill`.

## Lộ trình 30 ngày

| Giai đoạn | Nội dung |
|-----------|----------|
| **Tuần 1** | Gom 10 tác vụ lặp lại, chuẩn hóa 5 skill đầu tiên |
| **Tuần 2** | Gắn template + examples + checklist |
| **Tuần 3** | Dùng thật trên 5-10 bài toán, theo dõi |
| **Tuần 4** | Tạo gotchas, cập nhật version |

## Đóng góp

Hệ thống skill này được thiết kế để tự cải thiện. Mỗi lần gặp lỗi hoặc edge case:
1. Ghi nhận vào file `evolution/` của skill
2. Cập nhật `CHANGELOG.md`
3. Đề xuất improvement vào `lessons/`
