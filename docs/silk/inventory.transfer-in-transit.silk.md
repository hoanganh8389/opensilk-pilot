---
silk: bizcity_silk_thread@1
id: inventory.transfer-in-transit
title: Điều chuyển giữa hai cửa hàng có hàng đang đi đường
intent: Chuyển hàng giữa hai cửa hàng, biết số đang đi đường, nhận nhiều lần, phần không đến thì trả về nơi xuất.
keywords: [điều chuyển, hàng đi đường, nhận một phần, trả hàng, stock transfer, in transit]
version: 0.1.0
language: vi
repo: hoanganh8389/opensilk-pilot
commit: 719b9c660ceddd108a12e0e2cb67e0e8a0f70627
updated: 2026-12-14
origin: retrospective
spec: decided
implementation: partial
verification: reported
acceptance: not-recorded
sharing: library
consent_ref: [.bizcity/open-agent.json]
---

<!-- [2026-12-14 06:37 PM Johnny Chu - Chu Hoàng Anh] Q-SILK-3 — sợi đầu tiên của pilot, trích từ mã đã chạy -->

## Ý định
Chuyển hàng giữa hai cửa hàng cùng công ty mà luôn biết hàng đang ở đâu, không ghi kế toán trùng.

**Cảnh báo: chưa có bước duyệt phiếu, chưa có màn hình, chưa gửi thật sang phần mềm kế toán.**

## Quy tắc hiện hành
| ID | Quy tắc | Loại | Nguồn |
|---|---|---|---|
| R01 | Nơi xuất và nơi nhận phải khác nhau; mỗi dòng một mã dòng | invariant | `modules/dieu-chuyen/module.mjs` |
| R02 | Phiếu đi một chiều: nháp, đã xuất, đóng | invariant | `modules/dieu-chuyen/nghiep-vu.mjs#TRANG_THAI` |
| R03 | Số đang đi đường bằng số xuất trừ số nhận trừ số trả, không âm | invariant | `modules/dieu-chuyen/nghiep-vu.mjs#dangDi` |
| R04 | Nhận được nhiều lần, không quá số đang đi đường; nhận hết thì đóng phiếu | policy | `modules/dieu-chuyen/nghiep-vu.mjs#nhan` |
| R05 | Phần không đến được trả toàn bộ về nơi xuất bằng một bước riêng rồi đóng phiếu | decision | `modules/dieu-chuyen/nghiep-vu.mjs#tra` `docs/BUSINESS-SPEC.md` |
| R06 | Mỗi bước sinh một chứng từ có mã cố định, gửi lại không ghi trùng | invariant | `modules/dieu-chuyen/nghiep-vu.mjs#chungTu` |
| R07 | Ứng dụng không ghi tồn kho hay sổ, không tính giá vốn: phần mềm kế toán là chủ | decision | `docs/BUSINESS-SPEC.md` |

## Luồng
1. Nơi xuất lập phiếu nháp (R01)
2. Nơi xuất xuất hàng, hàng thành đang đi đường và sinh chứng từ xuất (R02, R03, R06)
3. Nơi nhận nhận số thực nhận, có thể chia nhiều lần (R04, R06)
4. Còn hàng đi đường mà không đến thì trả về nơi xuất, phiếu đóng (R05, R06)

## Ví dụ minh hoạ
| Việc | Cửa hàng A | Đang đi đường | Cửa hàng B |
|---|---|---|---|
| Ban đầu | 20 | 0 | 0 |
| A xuất 8 sang B | 12 | 8 | 0 |
| B nhận 6 | 12 | 2 | 6 |
| Trả 2 về A | 14 | 0 | 6 |

## Test
`test/nghiep-vu.test.mjs` · `test/dieu-chuyen.test.mjs`

## Nghiệm thu
Kết quả phép thử ghi ở `docs/ACCEPTANCE.md`. Chưa có người làm nghiệp vụ ký nghiệm thu cho sợi này.

## Dùng lại
Giữ R02 đến R06. Đổi R05 nếu công ty bạn xử lý hàng thiếu bằng biên bản thay vì trả về.

## Ghi công
Pilot Business App Starter của BizCity.

## Nguồn
`modules/dieu-chuyen/nghiep-vu.mjs` · `modules/dieu-chuyen/module.mjs` · `docs/BUSINESS-SPEC.md`
