# 4C Verification Checklist

## Verification Report

**Date**: YYYY-MM-DD
**Skill/Output**: [Tên skill/output được verify]
**Verifier**: [Agent/User]
**Purpose**: [Mục đích verify: post-creation / pre-delivery / periodic review]

---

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
□ Naming conventions đúng?
□ Paths đúng format (không dùng \)?
□ Version numbers nhất quán?
□ Dependencies documented?
```

**Status**: PASS / PARTIAL / FAIL

**Notes**: [Ghi chú nếu có vấn đề]

---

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
□ Examples đầy đủ?
□ Metadata (date, author) đầy đủ?
```

**Status**: PASS / PARTIAL / FAIL

**Notes**: [Ghi chú nếu có vấn đề]

---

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
□ Có alignment với skill khác trong hệ thống?
```

**Status**: PASS / PARTIAL / FAIL

**Notes**: [Ghi chú nếu có vấn đề]

---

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
□ Irreversible actions có được confirm không?
```

**Status**: PASS / PARTIAL / FAIL

**Notes**: [Ghi chú nếu có vấn đề]

---

### Overall

**Result**: PASS / NEEDS REVISION / FAIL

**Summary**: [Tóm tắt 1-2 câu về kết quả]

**Action Required**: [Nếu cần sửa, ghi rõ cần sửa gì và ưu tiên]

**Next Steps**:
- [ ] Fix [issue 1]
- [ ] Fix [issue 2]
- [ ] Re-verify after fixes

---

> **"Nếu kết quả này được dùng ngay trong thực tế, rủi ro lớn nhất là gì?"**

_Rủi ro lớn nhất_: [Điền vào đây]
