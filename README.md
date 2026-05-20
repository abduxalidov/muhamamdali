# TG Stars Shop

Telegram Stars va Premium sotish uchun to'liq veb-ilova.

## Stack

- **Frontend**: React + Vite + TypeScript + TailwindCSS + Framer Motion
- **Backend**: Node.js + Express 5 + TypeScript
- **Database**: PostgreSQL + Drizzle ORM
- **i18n**: UZ / RU (zustand persist store)
- **State**: Zustand + React Query

## Ishga tushirish

```bash
# Dependency-larni o'rnatish
pnpm install

# DB schema push
pnpm --filter @workspace/db run push

# API serverni ishga tushirish
pnpm --filter @workspace/api-server run dev

# Frontendni ishga tushirish
pnpm --filter @workspace/tg-stars run dev
```

## Environment Variables

`.env.example` faylidan nusxa oling:

```
DATABASE_URL=postgresql://...
ADMIN_PASSWORD=your_password
```

## Sahifalar

| Sahifa | URL | Tavsif |
|--------|-----|--------|
| Bosh sahifa | `/` | Hero, Stars, Premium, Contact |
| Admin panel | `/admin` | Buyurtmalar, Narxlar, Statistika |

## Admin panel

`/admin` sahifasiga kiring. Parol: `ADMIN_PASSWORD` env variable (default: `admin123`).

### Imkoniyatlar:
- 📊 Statistika: jami buyurtmalar, daromad
- 📦 Buyurtmalar: holat o'zgartirish
- 💰 Narxlar: UZS va RUB narxlarini tahrirlash

## Kontaktlar

- Telegram: [@muhammadali_dasturchi](https://t.me/muhammadali_dasturchi)
- Tel: +7 996 522-56-56 / +7 996 522-57-57
- WhatsApp: +7 996 522-56-56 / +7 996 522-57-57

## Narxlar

### Stars
| Miqdor | UZS | RUB |
|--------|-----|-----|
| 50 | 13,000 | 100 |
| 100 | 26,000 | 200 |
| 200 | 52,000 | 400 |
| 500 | 130,000 | 800 |
| 1000 | 260,000 | 1,600 |

### Premium
| Muddat | UZS | RUB |
|--------|-----|-----|
| 1 oy | 45,000 | 300 |
| 3 oy | 165,000 | 1,100 |
| 6 oy | 220,000 | 1,500 |
| 12 oy | 400,000 | 2,700 |
| 24 oy | 700,000 | 4,700 |
