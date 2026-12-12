# Mô hình nghiệp vụ — điều chuyển hàng

<!-- [2026-12-13 02:47 AM Johnny Chu - Chu Hoàng Anh] BAS-11 — rút từ BUSINESS-SPEC và mã đang chạy -->

## 1. Thực thể

| Thực thể | Định danh | Chủ | Nguồn / bản chiếu |
|---|---|---|---|
| Phiếu điều chuyển (`phieu`) | (đơn vị, số phiếu); số phiếu không đổi sau khi lập | app này | nguồn |
| Dòng phiếu | `lineKey` trong phiếu | app này | nguồn |
| Chứng từ chờ gửi (`chung_tu`) | `docKey = dieu-chuyen:<số phiếu>:<bước>:<lần>` | app này | chỉ thêm, không sửa |
| Mặt hàng, chi nhánh | mã (`sku`, mã chi nhánh) | app giữ danh mục | tham chiếu |

Số phiếu đang kiêm định danh: đổi số phiếu là chưa hỗ trợ. App thật nên có ID bất biến riêng.

## 2. Trạng thái

| Từ | Sang | Ai làm | Điều kiện | Kèm theo |
|---|---|---|---|---|
| nháp | đã xuất | nơi xuất | — | chứng từ `out`, hàng thành đi đường |
| đã xuất | đã xuất | nơi nhận | nhận ít hơn số đi đường | chứng từ `in` ở nơi nhận |
| đã xuất | đóng | nơi nhận | nhận hết | chứng từ `in` ở nơi nhận |
| đã xuất | đóng | nơi xuất | trả hết phần còn đi đường | chứng từ `in` ở nơi xuất |

## 3. Bất biến

| Mã | Bất biến | Nơi chặn | Phép thử |
|---|---|---|---|
| INV-1 | tồn hai nơi + đang đi đường = tổng ban đầu | `nghiep-vu.mjs` | "ví dụ BUSINESS-SPEC §4" |
| INV-2 | đi đường = xuất − nhận − trả, không âm | `nhan`, `tra` | "ngoại lệ BUSINESS-SPEC §5" |
| INV-3 | mỗi bước một chứng từ, gửi lặp không thêm | chống lặp của lõi, khoá `(tenant_id, doc_key)` | "gửi lặp cùng khoá", "nhận làm hai lần" |
| INV-4 | đơn vị khác không thấy phiếu | RLS của lõi | "đơn vị khác không thấy phiếu" |

## 4. Giao dịch

Đổi phiếu và thêm chứng từ nằm trong cùng một giao dịch, khoá dòng phiếu (`FOR UPDATE`). Chứng từ sai hợp đồng ⇒ cả bước lùi lại.
