# OpenSilk pilot — điều chuyển hàng giữa hai cửa hàng

> [Read in English](README.md)

<!-- opensilk:campaign:start -->
<p align="center"><a href="https://github.com/hoanganh8389/open-silk"><img src="https://raw.githubusercontent.com/hoanganh8389/opensilk-growth/main/brand/kill-saas-now.vi.svg" alt="BỎ SAAS NGAY. 10 phút. 90% đã làm sẵn. Nếu bạn muốn. Xây để sở hữu. Nhanh nhờ dùng lại. Tin nhờ bằng chứng." width="720"></a></p>

**BỎ SAAS NGAY. 10 phút. 90% đã làm sẵn. Nếu bạn muốn.** Xây để sở hữu. Nhanh nhờ dùng lại. Tin nhờ bằng chứng.

**Bỏ một SaaS. Làm chủ doanh nghiệp của bạn.**

- **Sở hữu khách hàng** — [Open Cake](https://github.com/hoanganh8389/open-cake).
- **Sở hữu bán hàng** — [Open-Kiot](https://github.com/hoanganh8389/open-kiot) & [Open POS](https://github.com/hoanganh8389/open-pos).
- **Sở hữu số liệu** — [Open-Kế toán](https://github.com/hoanganh8389/open-ketoan).
- **Sở hữu công nghệ** — [OpenSilk](https://github.com/hoanganh8389/open-silk).

<sub>Bỏ nghĩa là tự chọn dừng thuê bao, sau khi đã chuyển dữ liệu, sao lưu và nghiệm thu. Thấy SaaS vẫn hợp thì cứ giữ.</sub>
<!-- opensilk:campaign:end -->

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

## [BỎ SAAS NGAY](https://github.com/hoanganh8389/open-silk)

**10 phút. 90% đã làm sẵn. Nếu bạn muốn.**

Bỏ một SaaS. Làm chủ doanh nghiệp của bạn.

- **Sở hữu khách hàng** — [Open Cake](https://github.com/hoanganh8389/open-cake).
- **Sở hữu bán hàng** — [Open-Kiot](https://github.com/hoanganh8389/open-kiot) & [Open POS](https://github.com/hoanganh8389/open-pos).
- **Sở hữu số liệu** — [Open-Kế toán](https://github.com/hoanganh8389/open-ketoan).
- **Sở hữu công nghệ** — [OpenSilk](https://github.com/hoanganh8389/open-silk).

Bắt đầu với 90% đã làm sẵn. Hướng tới giảm đến 90% token AI.

Công cụ của chiến dịch: [Clone Everything](https://github.com/hoanganh8389/clone-everything) · [Excel to Anything](https://github.com/hoanganh8389/excel-to-anything) · [Screenshot to Anything](https://github.com/hoanganh8389/screenshot-to-anything) · [HTML to Anything](https://github.com/hoanganh8389/html-to-anything) · [AgentLess](https://github.com/hoanganh8389/agentless-skill).

**[Powered by OpenSilk](https://github.com/hoanganh8389/open-silk).**

⭐ [Star OpenSilk trên GitHub](https://github.com/hoanganh8389/open-silk) · [Báo lỗi](https://github.com/hoanganh8389/opensilk-pilot/issues) — Được xây dựng công khai bởi nhóm OpenSilk.

<sub>Xây để sở hữu. Nhanh nhờ dùng lại. Tin nhờ bằng chứng.</sub>
<!-- opensilk:footer:end -->

<!-- opensilk:contact:start -->
**Liên hệ:** Johnny Chu (Chu Hoàng Anh)

📞 0931576886 · ✉️ [hoanganh.itm@gmail.com](mailto:hoanganh.itm@gmail.com) · [x.com/hlvchu](https://x.com/hlvchu) · [x.com/johnnychubiz](https://x.com/johnnychubiz) · [bizcity.vn](https://bizcity.vn)
<!-- opensilk:contact:end -->
