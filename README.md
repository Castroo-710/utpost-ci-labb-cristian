# Utpost

Plattform för friluftsdestinationer. Redaktionella guider, användarnas egna turer och bilder.

## Kom igång

```bash
npm install
docker compose -f docker-compose.dev.yml up -d
npm run seed
npm run dev          # API:et och React-klienten (web/)
npm run dev:client   # Vue-klienten, i en annan terminal
```

React-klienten ligger sen på http://localhost:3000, Vue-klienten på http://localhost:3001 och API:et på http://localhost:4000.

## Struktur

- `api/` – Express + Postgres (Drizzle)
- `web/` – React + Vite
- `client/` – **ny klient i Vue 3 + Vue Router** (port 3001). Guidevyn är portad (vecka 1). Har lint (ESLint + Prettier), ett röktest (Vitest) och ett bygge, som körs av CI på varje PR (se nedan).
- `.github/workflows/ci.yml` – CI: jobben **Kvalitet** och **Bygg**. Se [`docs/pipeline.md`](docs/pipeline.md).

`npm start` finns inte. Starta API:et och klienten var för sig: `npm run dev:api` och `npm run dev:client`.

## Kommandon (kör från roten)

    npm run dev:client        # Vue-klienten på :3001 (API:et måste köra: npm run dev:api)
    npm run lint              # ESLint på client/
    npm run format:check      # Prettier – bara kontroll, ändrar inget
    npm test                  # Vitest, en gång, avslutar
    npm run build             # vite build av client/

## Deploy

Fråga Marcus.
