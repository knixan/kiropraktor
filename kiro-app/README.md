# Kiro-app

Bokningsplattform för kiropraktor — patientbokning, journal och uppföljning. Byggt som ett monorepo med delad backend för webb och mobil.

## Struktur

```
apps/
  api/       Backend — Hono (Bun), Drizzle ORM mot Postgres
  web/       Patientportal — React + Vite
  mobile/    Mobilapp — Expo / React Native
packages/
  shared/    Delade typer/scheman (Zod) mellan api, web och mobile
```

## Förutsättningar

- [Bun](https://bun.sh)
- Node.js (behövs av Expo CLI)
- En Postgres-databas (t.ex. [Neon](https://neon.tech) för snabb setup)

## Installation

Kör från root — installerar beroenden för alla workspaces (`api`, `web`, `mobile`, `shared`) i ett svep:

```bash
bun install
```

## Utveckling

**Backend (`apps/api`)**
```bash
cd apps/api
bun run index.ts
```
*(Kommer bytas mot en riktig `dev`-script när Hono-servern och Drizzle-schemat är på plats.)*

**Webb (`apps/web`)**
```bash
cd apps/web
bun run dev
```
Öppnas på http://localhost:5173

**Mobil (`apps/mobile`)**
```bash
cd apps/mobile
npx expo start
```

## Miljövariabler

Varje app som behöver hemligheter (databas-URL, Stripe-nycklar m.m.) får en egen `.env`-fil när det blir aktuellt.

## Status

🚧 Under uppbyggnad 
