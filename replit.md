# SMM Bot

Telegram SMM bot — Stars, Premium va Nakrutka xizmatlarini sotuvchi bot.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — botni ishga tushirish (port 8080)
- `pnpm run typecheck` — to'liq typecheck
- `pnpm run build` — typecheck + build
- `pnpm --filter @workspace/db run push` — DB schema o'zgarishlarini qo'llash (faqat dev)
- Required env: `DATABASE_URL`, `BOT_TOKEN`, `ADMIN_ID`

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Bot: Telegraf 4
- SMM: smmmain.com API
- Build: esbuild (CJS bundle)

## Where things live

- Bot kodi: `artifacts/api-server/src/bot/`
- DB schema: `lib/db/src/schema/` — users, orders, cards, settings
- API routes: `artifacts/api-server/src/routes/`

## Architecture decisions

- Multi-admin: ADMIN_ID (env) = bosh admin. Qo'shimcha adminlar `settings` jadvalida `admin_ids` kalitida JSON sifatida saqlanadi.
- Bot holati (yoqilgan/o'chirilgan), kanal ID, Stars narxi, SMM xizmat ID — hammasi `settings` jadvalida.
- To'lovlar: Unikal summa generatsiyasi orqali aniqlanadi.

## Product

- Telegram Stars sotib olish
- Telegram Premium aktivlashtirish
- Nakrutka xizmatlari (obunachilar, ko'rishlar, reaktsiyalar)
- Balans to'ldirish (karta orqali)
- Admin panel: statistika, xabar yuborish, foydalanuvchi boshqaruvi, multi-admin

## Muhim env o'zgaruvchilar

| O'zgaruvchi | Tavsif |
|---|---|
| `BOT_TOKEN` | Telegram bot tokeni (@BotFather dan) |
| `ADMIN_ID` | Bosh admin Telegram ID |
| `DATABASE_URL` | PostgreSQL connection string |
| `SMM_API_KEY` | smmmain.com API kaliti |
| `SMM_API_URL` | SMM API URL (default: https://smmmain.com/api/v2) |
| `PORT` | Server porti |

## Render.com'ga deploy qilish

1. [render.com](https://render.com) ga kiring
2. "New > Web Service" → GitHub/GitLab repo ulang
3. `render.yaml` fayli avtomatik o'qiladi
4. Environment Variables bo'limiga quyidagilarni kiriting:
   - `BOT_TOKEN` — Telegram bot tokeningiz
   - `ADMIN_ID` — Sizning Telegram ID ingiz
   - `DATABASE_URL` — PostgreSQL URL (Render'ning bepul DB sidan foydalanish mumkin)
   - `SMM_API_KEY` — smmmain.com API kaliti
5. Deploy bosing

## User preferences

- Admin username: @isroillovich (ikkita 'l' bilan)
- Bot: o'zbek tilidagi SMM xizmatlari boti

## Gotchas

- `pnpm --filter @workspace/db run push` — har safar schema o'zgartirganda ishlatish kerak
- Multi-admin: faqat bosh admin (ADMIN_ID) qo'shimcha admin qo'sha/o'chira oladi
- Admin qo'shish uchun: Admin panel → "➕ Admin qo'shish" → Telegram ID yuboring

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
