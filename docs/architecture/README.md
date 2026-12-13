# Kiến trúc — pilot điều chuyển hàng

<!-- [2026-12-13 02:47 AM Johnny Chu - Chu Hoàng Anh] BAS-11 — theo mẫu bizcity_app_skeleton@1 §2b -->

> Chỉ phần riêng của app. Luật chung: [APP-SKELETON](https://github.com/hoanganh8389/bizcity-platform/blob/main/docs/standard/BIZCITY-APP-SKELETON-v1.md) · [Lean Dual Trust](https://github.com/hoanganh8389/bizcity-platform/blob/main/docs/canon/LEAN-DUAL-TRUST-CANON.md).

## 1. Một runtime, một module

| Lớp | Ở đâu | Giữ gì |
|---|---|---|
| Lõi OpenSilk | `package.json`, bản 0.8.0-beta.22 | máy chủ, đăng nhập, quyền, RLS, chống lặp, hợp đồng chứng từ |
| Module | `modules/dieu-chuyen/` | `nghiep-vu.mjs` luật thuần, không CSDL · `module.mjs` action, ghi phiếu và hàng chờ |
| App | `main.mjs`, `modules.mjs`, `ops.mjs` | khung tarball-app, không có luật nghiệp vụ |
| Open-Kế toán | ngoài repo | nhận chứng từ `transfer`, ghi thẻ kho và sổ |

## 2. Không được làm

Dựng máy chủ HTTP thứ hai · chép hoặc import ruột gói lõi · module đi vòng `@bizcity/module-sdk` · ghi thẳng bảng sổ kế toán hay tồn kho.

## 3. Ranh giới tin cậy và dữ liệu

| Câu hỏi | Trả lời |
|---|---|
| Phạm vi dữ liệu | đơn vị (tenant), RLS của lõi. **Chi nhánh trong cùng đơn vị chưa tách được** ở bản lõi đang ghim (obs-0005) |
| Ai được ghi | quyền `documents:write` do action của lõi kiểm, rồi RLS; thiếu quyền ⇒ 403, không đổi gì |
| Dữ liệu vào | chỉ qua action, kiểm bằng zod |
| Gửi lặp | `Idempotency-Key` bắt buộc; `docKey` theo phiếu, bước và lần |
| Migration | `ops.mjs migrate`, một chiều; app thử, chưa có dữ liệu thật cần lùi |

## 4. Khuôn tài liệu

<!-- bizcity:skeleton@1 — bảng ánh xạ khuôn; giữ hai dấu, sửa đường dẫn -->
| Ô khuôn | Tệp thật | Ghi chú |
|---|---|---|
| CANON | `docs/00-CANON.md` | |
| ARCHITECTURE | `docs/architecture/README.md` | |
| DOMAIN-MODEL | `docs/architecture/DOMAIN-MODEL.md` | |
| BUSINESS-SPEC | `docs/BUSINESS-SPEC.md` | |
| CAPABILITY-MAP | `docs/CAPABILITY-MAP.md` | |
| ACCEPTANCE | `docs/ACCEPTANCE.md` | |
| CONTRIBUTING | `CONTRIBUTING.md` | |
<!-- /bizcity:skeleton -->
