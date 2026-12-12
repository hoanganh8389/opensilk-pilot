# Bản đồ năng lực — pilot điều chuyển hàng

<!-- [2026-12-13 02:47 AM Johnny Chu - Chu Hoàng Anh] BAS-11 — tra lại ở beta.22, mỗi năng lực một hàng; bỏ năm hàng kit tự sinh không thuộc bài toán -->
<!-- [2026-12-11 09:35 PM Johnny Chu - Chu Hoàng Anh] BAS-02 — mẫu tài liệu Business App Starter cho repo nghiệp vụ -->

> Một dòng cho mỗi năng lực bài toán cần. Bảng tài liệu trong repo, **không** phải registry lúc chạy. Cập nhật dòng bị ảnh hưởng trong cùng PR. Học được gì thì ghi `docs/learning/obs-<NNNN>.json` theo `bizcity_capability_learning@1`; dòng này chỉ trỏ tới, không chép.

**Quyết định:** `REUSE` (dùng thẳng API công khai) · `ADAPT` (adapter tối thiểu qua extension point) · `A` (đề xuất lên lõi — Core Admission, không tự duyệt) · `B` (`src/core-candidate/`, dấu `@bizcity-core-candidate`) · `C` (nghiệp vụ riêng của app).
**Chỉ mục:** `OK` · `INDEX_STALE` (đã kiểm source tại tag) · `NOT_FOUND` (đã tra, không có — kèm câu tra). `BLOCKED` / `UNKNOWN` không tính là xong; `NOT_APPLICABLE` phải có lý do.

| Năng lực | Yêu cầu (BUSINESS-SPEC §) | Câu tra VI / EN | Bản ghim | Chỉ mục | Tìm thấy (symbol / hợp đồng / locator đã kiểm) | Quyết định | Lý do | PR | Bằng chứng (run_id) |
|---|---|---|---|---|---|---|---|---|---|
| Khởi động app (app-runner) | — | "create server" | 0.8.0-beta.22 | OK | `createServer`, `installModules` · `@bizcity/server` | REUSE | một runtime UAR, không viết máy chủ | | 20261212T194535752Z-552da6d8eced039f |
| Khai module, action (module-sdk) | — | "define module" | 0.8.0-beta.22 | OK | `defineModule`, `defineAction` · `@bizcity/module-sdk` | REUSE | module chỉ import gói này | | 20261212T194535752Z-552da6d8eced039f |
| Hợp đồng chứng từ điều chuyển, gồm lô / hạn (transfer-document) | §1, §3 | "chuyển kho" / "transfer document" | 0.8.0-beta.22 | OK | `transferDocumentSchema` · `@bizcity/module-sdk` | REUSE | beta.21 xuất lại ở module-sdk ⇒ bỏ lớp nối `ke-toan/` và phụ thuộc `@bizcity/contracts` (obs-0001) | | 20261212T194535752Z-552da6d8eced039f |
| Chống gửi lặp (idempotency) | §5 | "khoá gửi lặp" (trượt) / "idempotency" | 0.8.0-beta.22 | OK | action khai `idempotency: 'required'` | REUSE | lõi giữ khoá, trả lại kết quả cũ | | 20261212T194535752Z-552da6d8eced039f |
| Tách dữ liệu theo đơn vị (tenant-isolation) | §5 | "RLS tenant" | 0.8.0-beta.22 | OK | `ctx.data.module` | REUSE | RLS của lõi; ca đơn vị B | | 20261212T194535752Z-552da6d8eced039f |
| Đăng nhập và quyền ở action (auth-permission) | §2, §5 | "permission" | 0.8.0-beta.22 | OK | `permission` của `defineAction` | REUSE | ca 401, ca vai chỉ xem 403 | | 20261212T194535752Z-552da6d8eced039f |
| CSDL thử và phiên đăng nhập cho test (app-testing) | — | "phiên đăng nhập test" (trượt: ra `signSession`) / "signIn" | 0.8.0-beta.22 | OK | `freshDb`, `addTenant`, `signIn`, `testServer` · `@bizcity/testing` | REUSE | beta.22 có `signIn` ⇒ xoá bản tạm `test/_phien.mjs` (obs-0002) | | 20261212T194535752Z-552da6d8eced039f |
| Ghi lượt nghiệm thu (evidence-ledger) | — | "ghi lượt nghiệm thu" (trượt) / "evidence" | 0.8.0-beta.22 | OK | `bizcity-evidence run` · `@bizcity/testing` | REUSE | Evidence Ledger của lõi (obs-0004) | | 20261212T194535752Z-552da6d8eced039f |
| Nhận chứng từ vào sổ (ledger-intake) | §1, §8 | "ledger intake" | 0.8.0-beta.22 | OK | hợp đồng LEDGER-INTAKE của Open-Kế toán, `POST /api/v1/documents` | REUSE | mới tới hàng chờ, chưa gửi vào Open-Kế toán thật nên chưa có bằng chứng | |  |
| Máy trạng thái chứng từ (document-workflow) | §3 | "Workflow" | 0.8.0-beta.22 | OK | `loadWorkflow`, `Workflow` · `@bizcity/module-sdk` | C | tự viết ba câu kiểm trạng thái trong `nghiep-vu.mjs`; lần tra đầu bỏ sót. Đổi sang lõi khi phiếu có thêm bước duyệt | |  |
| Hàng chờ gửi đi (event-outbox) | §1 | "outbox sự kiện" | 0.8.0-beta.22 | OK | `emitEvent` · `@bizcity/platform/core/events`; `defineSubscriber` · `@bizcity/module-sdk` | C | tự giữ bảng `chung_tu`; xét lại khi làm phần gửi thật sang Open-Kế toán | |  |
| Phạm vi chi nhánh trong một đơn vị (branch-scope) | §2 | "phân quyền theo chi nhánh" | 0.8.0-beta.22 | NOT_FOUND | action khai được `branchOf`, nhưng lõi beta.22 chưa đặt `ctx.branchScope` từ lần gán người dùng (`core/actions.ts:660` là chỗ đọc duy nhất) | A | đề xuất lên lõi: obs-0005, chưa có ca duyệt | |  |
| Danh mục hàng (item-master) | §1 | "item master" | 0.8.0-beta.22 | OK | hợp đồng ITEM-MASTER | NOT_APPLICABLE | app không giữ danh mục, chỉ nhắc `sku` trên chứng từ | |  |
| Luật phiếu điều chuyển: đi đường, nhận nhiều lần, trả (stock-transfer-rules) | §3–§6 | | | — | `modules/dieu-chuyen/nghiep-vu.mjs` | C | nghiệp vụ của app | | |
