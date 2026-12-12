# 00-CANON — Điều chuyển hàng giữa hai cửa hàng

<!-- [2026-12-11 09:35 PM Johnny Chu - Chu Hoàng Anh] BAS-02 — mẫu tài liệu Business App Starter cho repo nghiệp vụ -->
<!-- [2026-12-11 10:43 PM Johnny Chu - Chu Hoàng Anh] BAS-05 — điền cho pilot -->

> Riêng của app. Đứng dưới [canon chung](https://github.com/hoanganh8389/bizcity-platform/blob/main/docs/canon/README.md) và [bản đồ chuẩn nền](https://github.com/hoanganh8389/bizcity-platform/blob/main/docs/standard/README.md). <!-- [2026-12-13 02:47 AM Johnny Chu - Chu Hoàng Anh] BAS-11 — liên kết canon, luật riêng, bản ghim mới -->

## 1. Mục đích

Chuyển hàng giữa hai cửa hàng cùng công ty, theo dõi hàng đi đường, nhận thiếu thì trả về, phát chứng từ điều chuyển cho Open-Kế toán ghi sổ — app không ghi sổ (BUSINESS-SPEC §1).

## 2. Năm câu trục / sổ (BIZCITY-APP-SKELETON-v1 §1)

| # | Câu hỏi | Trả lời |
|---|---|---|
| 1 | Sổ chỉ thêm của app | `mod_dieu_chuyen.chung_tu` — mỗi bước một dòng, không sửa; phiếu (`phieu`) là trạng thái hiện tại |
| 2 | ID trục, ai mint, dạng gì | số phiếu `so` (người lập đặt, duy nhất trong đơn vị); dòng theo `lineKey` |
| 3 | Trục của app khác đang dùng | mã hàng `sku`, mã chi nhánh — tham chiếu theo mã, không giữ bản sao danh mục |
| 4 | Chứng từ phát hành | `transfer` (`transferDocumentSchema` của `@bizcity/module-sdk`), `docKey = dieu-chuyen:<so>:<buoc>:<lan>` |
| 5 | Cửa nạp duy nhất vào sổ | Open-Kế toán nhận chứng từ `transfer` (ledger-intake); app chỉ đưa vào hàng chờ |

## 3. Chủ dữ liệu và ranh giới

| Dữ liệu | Chủ | App này làm gì với nó |
|---|---|---|
| Sổ kế toán, thẻ kho, giá vốn | Open-Kế toán | gửi chứng từ `transfer`; không ghi trực tiếp |
| Danh mục hàng (item master) | app danh mục (Open-Kế toán / kiot) | dùng `sku`, lô, hạn theo hợp đồng |
| Phiếu điều chuyển, hàng chờ chứng từ | app này | ghi qua action của Runner, RLS theo đơn vị |

## 4. Luật riêng của app

| Mã | Luật | Người duyệt, ngày | Phép thử |
|---|---|---|---|
| R-DC-1 | Không nhận nhiều hơn số đang đi đường | chủ dự án, 2026-12-11 (BUSINESS-SPEC §5) | "ngoại lệ BUSINESS-SPEC §5" |
| R-DC-2 | Nhận thiếu thì trả hết phần còn lại bằng một bước riêng, rồi đóng phiếu | như trên (§6) | "ví dụ BUSINESS-SPEC §4" |
| R-DC-3 | Chứng từ sai hợp đồng `transfer` không được vào hàng chờ | như trên (§6) | "chứng từ sai hợp đồng bị chặn" |

## 5. Đang ghim

| Thứ | Bản / SHA |
|---|---|
| Lõi open-silk (`@bizcity/*`) | 0.8.0-beta.22 (tarball GitHub Release) |
| `bizcity.lock.json` | chưa có (khung tarball-app chưa sinh) |
| bizcity-platform (chuẩn, khối chung) | `79e2ae8111ea9f0af4b41833528fca486b745e6c` |
