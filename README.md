# OpenSilk pilot — stock transfer between two stores

<!-- opensilk:campaign:start -->
<p align="center"><a href="https://github.com/hoanganh8389/open-silk"><img src="https://raw.githubusercontent.com/hoanganh8389/opensilk-growth/main/brand/kill-saas-now.svg" alt="KILL SAAS NOW. 10 minutes. 90% already done. If you want. Built for ownership. Powered by reuse. Verified by evidence." width="720"></a></p>

**KILL SAAS NOW. 10 minutes. 90% already done. If you want.** Built for ownership. Powered by reuse. Verified by evidence.

**Kill one SaaS. Own your business.**

- **Own your customers** — [Open Cake](https://github.com/hoanganh8389/open-cake).
- **Own your sales** — [Open-Kiot](https://github.com/hoanganh8389/open-kiot) & [Open POS](https://github.com/hoanganh8389/open-pos).
- **Own your numbers** — [Open-Kế toán](https://github.com/hoanganh8389/open-ketoan).
- **Own your technology** — [OpenSilk](https://github.com/hoanganh8389/open-silk).

<sub>Kill means ending a subscription by choice, after you migrate, back up and accept the result. Keep your SaaS if it is the right choice.</sub>
<!-- opensilk:campaign:end -->

> [Đọc bằng tiếng Việt](README.vi.md)

Pilot of the **Business App Starter** (bizcity-platform PHASE-006, BAS-05): a small business app built the way every OpenSilk app should be built — describe the business with numbers, reuse what the core already has, write only the business part, prove it with tests.

**The business case:** store A has 20 boxes and sends 8 to store B; B receives 6 and returns 2 to A. Lots and expiry dates are kept; nothing is posted twice; another store cannot touch the transfer.

| | |
|---|---|
| Runs on | [open-silk](https://github.com/hoanganh8389/open-silk) `0.8.0-beta.22`, Universal App Runner (`@bizcity/server`) |
| Set up with | [opensilk-erp-kit](https://github.com/hoanganh8389/opensilk-erp-kit) `opensilk-init` + `starter` |
| Business description | [docs/BUSINESS-SPEC.md](docs/BUSINESS-SPEC.md) |
| What is reused, what is written | [docs/CAPABILITY-MAP.md](docs/CAPABILITY-MAP.md) |
| Layers and boundaries | [docs/architecture/README.md](docs/architecture/README.md) |
| When it is done | [docs/ACCEPTANCE.md](docs/ACCEPTANCE.md) |

**Status:** the transfer slice works end to end on a real Postgres: 7 of 7 acceptance tests pass, checked locally only because CI is not running. Not done: sending documents to a live Open-Kế toán, branch-level permissions (waiting on the core), screens.

## Run

```bash
pnpm install
export DATABASE_URL=postgres://owner:pass@localhost:5432/pilot JWT_SECRET=<at least 16 random characters>
node ops.mjs migrate && node ops.mjs install && node main.mjs
```

## License

GPL-2.0-or-later, see [LICENSE](LICENSE).

<!-- bizcity:silk-value:start -->
## Business capabilities and Silk Threads

No Silk Thread yet and no capability inventory: the number of capabilities is UNKNOWN, not zero.

**Efficiency:** not measured. Thread counts say nothing about token or cost savings.
<!-- bizcity:silk-value:end -->

<!-- opensilk:footer:start -->
---

## [KILL SAAS NOW](https://github.com/hoanganh8389/open-silk)

**10 minutes. 90% already done. If you want.**

Kill one SaaS. Own your business.

- **Own your customers** — [Open Cake](https://github.com/hoanganh8389/open-cake).
- **Own your sales** — [Open-Kiot](https://github.com/hoanganh8389/open-kiot) & [Open POS](https://github.com/hoanganh8389/open-pos).
- **Own your numbers** — [Open-Kế toán](https://github.com/hoanganh8389/open-ketoan).
- **Own your technology** — [OpenSilk](https://github.com/hoanganh8389/open-silk).

Start with 90% done. Aim for up to 90% fewer AI tokens.

Tools of the campaign: [Clone Everything](https://github.com/hoanganh8389/clone-everything) · [Excel to Anything](https://github.com/hoanganh8389/excel-to-anything) · [Screenshot to Anything](https://github.com/hoanganh8389/screenshot-to-anything) · [HTML to Anything](https://github.com/hoanganh8389/html-to-anything) · [AgentLess](https://github.com/hoanganh8389/agentless-skill).

**[Powered by OpenSilk](https://github.com/hoanganh8389/open-silk).**

⭐ [Star OpenSilk on GitHub](https://github.com/hoanganh8389/open-silk) · [Report an issue](https://github.com/hoanganh8389/opensilk-pilot/issues) — Built in the open by the OpenSilk maintainers.

<sub>Built for ownership. Powered by reuse. Verified by evidence.</sub>
<!-- opensilk:footer:end -->

<!-- opensilk:contact:start -->
**Contact:** Johnny Chu (Chu Hoàng Anh)

📞 0931576886 · ✉️ [hoanganh.itm@gmail.com](mailto:hoanganh.itm@gmail.com) · [x.com/hlvchu](https://x.com/hlvchu) · [x.com/johnnychubiz](https://x.com/johnnychubiz) · [bizcity.vn](https://bizcity.vn)
<!-- opensilk:contact:end -->
