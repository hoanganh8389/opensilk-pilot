# OpenSilk pilot — điều chuyển hàng giữa hai cửa hàng

> [Read in English](README.md)

Pilot của **Business App Starter** (bizcity-platform PHASE-006, BAS-05): một app nghiệp vụ nhỏ làm đúng cách mọi app OpenSilk nên làm — mô tả nghiệp vụ bằng ví dụ có số, dùng lại cái lõi đã có, chỉ viết phần nghiệp vụ, chứng minh bằng phép thử.

**Bài toán:** cửa hàng A có 20 hộp, chuyển 8 sang B; B nhận 6, trả lại A 2. Giữ lô và hạn dùng; không ghi trùng; cửa hàng khác không sửa được phiếu.

| | |
|---|---|
| Chạy trên | [open-silk](https://github.com/hoanganh8389/open-silk) `0.8.0-beta.22`, Universal App Runner (`@bizcity/server`) |
| Dựng bằng | [opensilk-erp-kit](https://github.com/hoanganh8389/opensilk-erp-kit) `opensilk-init` + `starter` |
| Mô tả nghiệp vụ | [docs/BUSINESS-SPEC.md](docs/BUSINESS-SPEC.md) |
| Dùng lại gì, viết gì | [docs/CAPABILITY-MAP.md](docs/CAPABILITY-MAP.md) |
| Lớp và ranh giới | [docs/architecture/README.md](docs/architecture/README.md) |
| Khi nào xong | [docs/ACCEPTANCE.md](docs/ACCEPTANCE.md) |

**Trạng thái:** lát điều chuyển chạy trọn trên Postgres thật, 7/7 ca nghiệm thu đạt; mới kiểm trên máy vì CI chưa chạy được. Chưa làm: gửi chứng từ vào Open-Kế toán thật, quyền theo chi nhánh (chờ lõi), màn hình.

## Chạy

```bash
pnpm install
export DATABASE_URL=postgres://owner:pass@localhost:5432/pilot JWT_SECRET=<ít nhất 16 ký tự ngẫu nhiên>
node ops.mjs migrate && node ops.mjs install && node main.mjs
```

## Giấy phép

GPL-2.0-or-later, xem [LICENSE](LICENSE).

<!-- bizcity:silk-value:start -->
## Nghiệp vụ và Silk Thread

Chưa có Silk Thread nào và chưa kiểm kê nghiệp vụ: số nghiệp vụ là UNKNOWN, không phải 0.

**Hiệu quả:** chưa đo. Không suy ra tiết kiệm token hay chi phí từ số sợi.
<!-- bizcity:silk-value:end -->

<!-- opensilk:footer:start -->
---

## [Clone Everything](https://github.com/hoanganh8389/clone-everything)

**Bắt đầu với 90% đã hoàn tất** (mục tiêu).

Một tài liệu nghiệp vụ. Một ứng dụng. 10 phút (mục tiêu).

Không cần xây dựng mọi thứ từ đầu. Chỉ cần tập trung vào nghiệp vụ đặc thù của bạn.

Phát triển nhanh. Tin cậy. Kết nối xuyên suốt.

**[Powered by OpenSilk](https://github.com/hoanganh8389/open-silk).**

⭐ [Star OpenSilk trên GitHub](https://github.com/hoanganh8389/open-silk) · [Báo lỗi](https://github.com/hoanganh8389/opensilk-pilot/issues) — Được xây dựng công khai bởi nhóm OpenSilk.

<sub>90% là mục tiêu thiết kế cho phần nền móng dùng lại được.</sub>
<!-- opensilk:footer:end -->

<!-- opensilk:contact:start -->
**Liên hệ:** Johnny Chu (Chu Hoàng Anh)

📞 0931576886 · ✉️ [hoanganh.itm@gmail.com](mailto:hoanganh.itm@gmail.com) · [x.com/hlvchu](https://x.com/hlvchu) · [x.com/johnnychubiz](https://x.com/johnnychubiz) · [bizcity.vn](https://bizcity.vn)
<!-- opensilk:contact:end -->
