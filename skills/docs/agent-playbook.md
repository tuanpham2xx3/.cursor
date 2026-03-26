# Agent playbook (vận hành agent / Claude Code style)

Tài liệu này căn chỉnh cách làm việc với agent theo hướng **skill-based execution**, bổ sung cho mô hình 5 lớp trong SKILLAI.

## Nguyên tắc vận hành (1–9)

### 1. Plan mode là mặc định cho việc không trivial

- Vào chế độ lập kế hoạch cho mọi tác vụ không đơn giản (từ 3 bước trở lên hoặc có kiến trúc).
- Kế hoạch phải có cả **bước thực thi** và **bước verification**.
- Nếu có lỗi hoặc lệch hướng: dừng, **re-plan** thay vì vá tạm.
- Viết spec đủ chi tiết để giảm ambiguity (đầu vào, đầu ra, giả định).

### 2. Chiến lược subagent

- Dùng subagent mạnh tay cho bài toán phức tạp.
- Tách tác vụ: nghiên cứu, thực thi, phân tích (mỗi agent một nhiệm vụ rõ).
- Song song hóa **tư duy**, không chỉ song song thao tác.

### 3. Vòng tự cải thiện

- Ghi lỗi / hiểu sai vào `gotchas.md` (hoặc `evolution/` trong từng skill).
- Chuyển lỗi lặp lại thành quy tắc hoặc checklist.
- Trước khi bắt đầu task mới: rà nhanh bài học cũ (lessons, changelog).

### 4. Verification trước khi coi là xong

- Không đánh dấu xong nếu chưa có **bằng chứng**: test chạy, log, hoặc mô phỏng cách dùng thật.
- So sánh **expected vs actual**.
- Hỏi: một senior engineer có chấp nhận mức độ này không?

### 5. Ưu tiên giải pháp gọn và tầng Skills

- Tìm cách đơn giản, sạch; tránh hack tạm nếu có lựa chọn bền hơn.
- Tối ưu cho **bảo trì lâu dài**.
- **Skills layer**: skill là tri thức tái sử dụng — verification, automation, phân tích dữ liệu, scaffolding.

### 6. Sửa lỗi tự chủ

- Khi phát hiện bug: truy vết, sửa gốc; hạn chế vá triệu chứng.
- Đọc log, tái hiện, rồi mới sửa.

### 7. Skill = tầng hệ thống, không chỉ một file markdown

- Skill có thể gồm: markdown, code, script, dữ liệu mẫu, workflow.
- Phần “chạy được” nên nằm rõ (ví dụ `scripts/`), phần tham chiếu dài nằm `references/`.

### 8. File system là context engine

- Dùng thư mục có chủ đích: `references/`, `scripts/`, `templates/`, `skills/`, `docs/`, `lessons/`.
- Cấu trúc rõ giúp agent load đúng ngữ cảnh, giảm hallucination và lan man.

### 9. Tránh over-constrain agent

- Không micro-manage từng câu từng bước nhỏ xíu.
- Cho mục tiêu, chuẩn verify, và công cụ; giữ không gian để agent thích nghi biến thể.

---

## Quản lý tác vụ (1–6)

1. Lập kế hoạch trước, kèm checklist.
2. Xác định cách verify **trước** khi thực thi nặng.
3. Theo dõi tiến độ liên tục (đã xong gì, còn gì).
4. Giải thích thay đổi theo từng bước đáng kể.
5. Ghi kết quả rõ ràng (đầu ra ở đâu, cách chạy lại).
6. Sau khi xong: chốt lesson vào `lessons/` hoặc `evolution/`.

---

## Nguyên tắc cốt lõi

- **Simplicity first**: tối thiểu, dễ đọc, dễ sửa.
- **Systems over prompts**: đầu tư vào skill, folder, script, checklist — không chỉ prompt dài.
- **Verification over generation**: kiểm tra quan trọng hơn chỉ sinh nội dung.
- **Iteration over perfection**: lặp qua các vòng SCOPE–EXECUTE–VERIFY–EVOLVE.
- **No lazy fixes**: luôn hướng tới root cause khi có thể.

---

## Liên kết với SKILLAI

| Playbook | Thành phần SKILLAI |
|----------|-------------------|
| Plan + verify | `agent-system-design`, `verify-agent-output` |
| Skills layer | `skills/*`, `templates/` |
| File system context | `references/`, `scripts/`, `docs/` |
| Self-improvement | `evolve-agent-skill`, `lessons/` |
