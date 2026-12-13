# Changelog

## Unreleased

<!-- [2026-12-13 07:48 PM Johnny Chu - Chu Hoàng Anh] MAT-11 -->
- Silk Thread (MAT-11): empty `docs/silk/` index, the Native Silk rule in `AGENTS.md`, a capability block in the README; the skeleton map marker is now `bizcity:skeleton@1`. No thread has been extracted yet.

- Core `0.8.0-beta.20` → `0.8.0-beta.22`. Two gaps this pilot reported are closed in the core, so the local workarounds are gone: `signIn` replaces `test/_phien.mjs`; `@bizcity/module-sdk` exports the document contracts, so the module validates each transfer document before queueing it and `ke-toan/` and `@bizcity/contracts` are removed. The sample module `hello` is removed. <!-- [2026-12-13 02:47 AM Johnny Chu - Chu Hoàng Anh] BAS-11 -->
- New refusal test: a read-only role in the same company gets 403 on every write. Run `20261212T194535752Z-552da6d8eced039f` PASS 7/7.
- Full document skeleton: architecture, domain model, `CONTRIBUTING.md`, `bizcity.app.json`. The capability map now lists two things the core has and this app wrote itself.

- Skeleton from open-silk `templates/tarball-app`, core `0.8.0-beta.20` (`@bizcity/server`, `@bizcity/module-sdk`, peers `fastify`, `kysely`, `pg`, `zod`): migrate, install and start run on an empty database.
- Business App Starter docs installed with `opensilk-erp-kit` (`opensilk.mjs starter --need inventory,accounting-integration`).
- Transfer module `dieu-chuyen` on the Runner: create / ship / receive (several times) / return, transfer documents queued for accounting (`@bizcity/contracts` transferDocumentSchema), idempotency required, tenant RLS. Acceptance run `20261211T154035615Z-0c31d447216c51dd` PASS 6/6; smoke READY with `APP_RUNTIME_ROLE` + `DB_SET_ROLE`.
- Three capability-learning observations (`docs/learning/obs-0001…0003`).
