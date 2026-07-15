# NoLoop Admin

**Operator dashboard for [NoLoop](https://github.com/simplysandeepp/Noloop) — the AI that doesn't assist claim adjudicators, it *is* one.**

This is the platform-admin surface: manage organizations (hospitals & insurers), employees, and the append-only audit log — god-mode over the whole multi-tenant platform.

**🌐 Live:** https://noloop-admin.sandeepp.in (also https://noloop-admin.vercel.app)

> ⚠️ The live UI can't log in until the backend is deployed — it needs
> `NEXT_PUBLIC_API_URL` pointing at the NoLoop API (tracked in
> [Noloop#16](https://github.com/simplysandeepp/Noloop/issues/16)). For now run it
> locally against the backend on `:4000`.

## What's inside

- **Login** — platform-admin JWT auth against the NoLoop API
- **Dashboard** — orgs / hospitals / insurers / users / claims / logs at a glance
- **Organizations** — create orgs (credentials issued once), drill into employees, revoke/restore/reset accounts, delete orgs
- **Users** — cross-platform roster with role management
- **Logs** — the audit trail (who did what, in which tenant, when)

Theme: paper/ink + teal/navy, Geist font — same design system as the main app.

## Stack

| | |
|---|---|
| Framework | Next.js 15 (App Router), React 19, TypeScript |
| Runtime / PM | Bun |
| Styling | Tailwind CSS |
| API | NoLoop backend over HTTP (`NEXT_PUBLIC_API_URL`, default `http://localhost:4000`) |
| Hosting | Vercel |

## Run locally

```bash
bun install
# backend must be running — see the Noloop repo
bun run dev          # http://localhost:3001
```

## Deploy

Deployed to Vercel (project `noloop-admin`) via CLI:

```bash
vercel deploy --prod
```

Set `NEXT_PUBLIC_API_URL` in Vercel project settings once the backend is live.

## Related

- [Noloop](https://github.com/simplysandeepp/Noloop) — main platform: hospital/insurer/patient portals, NestJS→FastAPI backend, AI adjudication engine

## License

[MIT](./LICENSE) © 2026 Sandeep Prajapati (NoLoop)
