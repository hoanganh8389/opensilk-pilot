# Nghiệm thu — Điều chuyển hàng giữa hai cửa hàng

<!-- [2026-12-11 09:35 PM Johnny Chu - Chu Hoàng Anh] BAS-02 — mẫu tài liệu Business App Starter cho repo nghiệp vụ -->
<!-- [2026-12-11 10:43 PM Johnny Chu - Chu Hoàng Anh] BAS-05 — kết quả pilot trên lõi 0.8.0-beta.20 -->

> Xong = mọi dòng dưới **ĐẠT có bằng chứng**. `SKIP` / `UNKNOWN` / `PARTIAL` / `BLOCKED` không phải ĐẠT. Không sửa số mong đợi cho khớp kết quả phần mềm.

<!-- [2026-12-13 02:47 AM Johnny Chu - Chu Hoàng Anh] BAS-11 — chạy lại trên lõi 0.8.0-beta.22 -->
**Lượt hiện tại:** `20261212T194535752Z-552da6d8eced039f` (`evidence/runs/20261212T194535752Z-552da6d8eced039f.json`): PASS 7/7, lõi 0.8.0-beta.22, cây sạch, Postgres 16 cục bộ. CI chưa chạy được (tài khoản Actions khoá vì billing) ⇒ LOCAL_ONLY. Mọi dòng ĐẠT dưới đây đã chạy lại ở lượt này; mã lượt cũ giữ làm lịch sử.

Lượt đầu: `20261211T154035615Z-0c31d447216c51dd` (`evidence/runs/20261211T154035615Z-0c31d447216c51dd.json`, `bizcity_verification_run@1`, PASS 6/6, commit d559251, cây sạch, Postgres cục bộ). Chạy lại: `TEST_DATABASE_URL=… npm run nghiem-thu`.
Lượt ghi bằng Evidence Ledger của lõi (`bizcity-evidence run`): `20261211T161720293Z-8f598d722db11896` PASS 6/6 — sổ cục bộ `.bizcity/evidence/`, bản sao `evidence/runs/` khi chốt.

## 1. Ví dụ có số (BUSINESS-SPEC §4)

| # | Ví dụ | Phép thử | Kết quả | Bằng chứng (run_id) |
|---|---|---|---|---|
| 1–3 | A 20 → chuyển 8 → B nhận 6 → trả 2 ⇒ A 14, B 6, đi đường 0, tổng 20, phiếu đóng | `test/dieu-chuyen.test.mjs` "ví dụ BUSINESS-SPEC §4" — gọi HTTP thật, áp 3 chứng từ (kiểm bằng `transferDocumentSchema`) lên kế toán giả | ✅ ĐẠT | 20261211T154035615Z-0c31d447216c51dd |
| 4 | nhận 4 rồi 2 ⇒ hai chứng từ nhận riêng | "nhận làm hai lần …" | ✅ ĐẠT | 20261211T154035615Z-0c31d447216c51dd |
| — | luật nghiệp vụ thuần (xuất / nhận / trả / đi đường) | `test/nghiep-vu.test.mjs` | ✅ ĐẠT | 20261211T154035615Z-0c31d447216c51dd |

## 2. Ca phải bị từ chối (BUSINESS-SPEC §5) và bất biến

| # | Ca | Phép thử | Kết quả |
|---|---|---|---|
| 1 | gửi lặp cùng khoá ⇒ ghi một lần | xuất hai lần cùng Idempotency-Key ⇒ cùng kết quả, hàng chờ vẫn 3 chứng từ | ✅ ĐẠT |
| 2 | khác đơn vị ⇒ không thấy, không tác dụng phụ | đơn vị B: phiếu 404, hàng chờ rỗng | ✅ ĐẠT |
| 3 | thử ghi sổ kế toán trực tiếp ⇒ bị chặn | Quét tĩnh: chèn `INSERT INTO ledger_entries` vào module ⇒ `standard-check` báo SC-STD-7 `ledger-write`. Là cảnh báo lúc rà mã, **chưa phải** chặn lúc chạy | ◐ phát hiện được |
| 4 | nhận quá số đi đường ⇒ 400, không đổi gì | "nhận quá số đi đường bị từ chối" | ✅ ĐẠT |
| 5 | ghi thiếu Idempotency-Key ⇒ 400 | "… ghi thiếu Idempotency-Key ⇒ 400" | ✅ ĐẠT |
| 6 | chưa đăng nhập ⇒ 401 | "thiếu đăng nhập ⇒ 401" | ✅ ĐẠT |
| 7 | cùng đơn vị, vai chỉ xem ⇒ đọc được, ghi 403, phiếu không đổi | "vai chỉ xem …" | ✅ ĐẠT |

**Đột biến đã thử** (sửa mã rồi chạy lại, rồi trả về):

| Đột biến | Kết quả |
|---|---|
| `tra` trong nghiệp vụ thuần sai số | đỏ (nghiep-vu.test) |
| lần nhận không tăng (`lanNhan`) ⇒ trùng docKey | đỏ — sau khi thêm ca 4 (trước đó sống sót) |
| action ghi đổi `idempotency: 'natural'` | đỏ — sau khi thêm ca §2.5 (trước đó sống sót) |
| `create` chỉ đòi quyền đọc | đỏ (ca vai chỉ xem) |
| bỏ kiểm hợp đồng trước khi vào hàng chờ | đỏ (nghiep-vu.test) |
| hàng chờ bỏ lọc `tenant_id` | **sống sót — đúng**: RLS của lõi vẫn chặn đơn vị B (lớp bảo vệ thứ hai, có chứng cứ) |

## 3. Chạy thật

- Smoke (cục bộ, 2026-12-11): CSDL trống → `APP_RUNTIME_ROLE=pilot_app node ops.mjs migrate` → `node ops.mjs install` → `DB_SET_ROLE=pilot_app node main.mjs` ⇒ `READY READY`; `/api/v1/system/health/ready` database / role / schema / modules = pass. Chưa đặt `APP_RUNTIME_ROLE` lúc migrate ⇒ DEGRADED (role warn) — xem obs-0003.
- Bằng chứng: `20261211T154035615Z-0c31d447216c51dd` (cục bộ; CI chưa có CSDL).

## 4. Chất lượng mã

- LCQ: 0 phát hiện, 0 nợ, nhưng **cổng BỊ CHẶN** (R-STD-LCQ-7): lần đổi tên repo 2026-12-12 sửa trường `repo` của chính sách mà sổ nợ vẫn giữ mã băm cũ. Ngưỡng và luật không đổi. Chờ chủ duyệt lập lại sổ nợ rỗng; không tự duyệt.
- LOC so với `main` trước đó: bỏ `ke-toan/` 25, `test/_phien.mjs` 21, module mẫu `hello` 15 dòng. Nghiệp vụ `modules/dieu-chuyen` 210 dòng (module 131, luật thuần 79), test 180.
- Khai thác lõi: `capability-check --utilization --repos .` ⇒ 8 / 11 năng lực phù hợp, có sẵn. Ba mục còn lại: chưa gửi thật sang Open-Kế toán, và hai thứ lõi có mà app tự viết (Workflow, outbox). Người viết tự khai, chưa có người thứ hai rà.

## 5. Không áp dụng / đang chặn

| Mục | NOT_APPLICABLE / BLOCKED | Lý do / chờ ai |
|---|---|---|
| Tách chi nhánh trong cùng đơn vị (`branchOf`) | BLOCKED (lõi) | action khai `branchOf`, nhưng lõi (kiểm lại ở beta.22) không đặt `ctx.branchScope` từ lần gán theo chi nhánh (lớp `core/authz/scope` chưa nối vào action — AUTHZ-16) ⇒ không tạo được phiên bị giới hạn để thử; obs-0005 (CAP-3, đề xuất A) |
| Gửi thật sang Open-Kế toán | NOT_APPLICABLE lần này | BUSINESS-SPEC §8 — dùng kế toán giả kiểm hợp đồng |
