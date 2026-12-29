# cardano-backend

A Node.js and Postgres REST server that reads from and writes to the Cardano
blockchain. It was the first backend behind [AdaSouls](https://github.com/AdaSouls):
user accounts linked to Cardano wallets, soulbound collections and assets,
stake-pool (SPO) data, and Blockfrost webhooks.

> **Status: legacy, not maintained.** This code is kept for reference. It is
> not deployed by AdaSouls, its dependencies have known vulnerabilities, and
> it should not be run in production as it stands. Current work lives in
> [alma](https://github.com/AdaSouls/alma),
> [adasouls-engine](https://github.com/AdaSouls/adasouls-engine) and
> [cardano-soulbound](https://github.com/AdaSouls/cardano-soulbound).

## What is in it

| Path | What it is |
|---|---|
| `src/route/v1` | REST routes under `/api/v1`: `admin`, `asset`, `collections`, `users`, `wallet`, `spo`, `webhook`, `healthCheck` |
| `src/controller`, `src/service` | Request handlers and the logic behind them |
| `src/model`, `src/database` | Sequelize models, the Postgres connection and the migrator |
| `src/middleware`, `src/validation` | Request validation (Joi) and middleware |
| `dist` | Swagger UI and the API description, served at `/swagger/v1` |
| `tests` | Jest tests |

Built with Express, Sequelize (Postgres), Redis, Blockfrost, the Emurgo
Cardano serialization library and Pinata (IPFS).

## Running it locally

Requires Node.js, a Postgres database and Redis.

```bash
npm install
cp .env.example .env   # then fill in your own values
npm run dev            # http://localhost:5000
```

Other commands:

```bash
npm test               # Jest tests
npm run migrator       # database migrations
npm run lint           # ESLint
npm start              # pm2, as used in production
```

## Configuration

All settings come from environment variables; `.env.example` lists them.
Never commit a filled-in `.env`, and never put real values in scripts.

| Group | Variables |
|---|---|
| Server | `NODE_ENV` (required), `PORT` (default 5000), `FRONTEND_URL`, `FRONTEND_URL2`, `APP_STATE`, `APP_DOWN_MESSAGE` |
| Postgres | `POSTGRESQL_URL`, or `POSTGRESQL_HOST`, `POSTGRESQL_PORT`, `POSTGRESQL_USER`, `POSTGRESQL_PASSWORD`, `POSTGRESQL_DB_NAME`, `POSTGRESQL_SCHEMA`; `DB_MIGRATION`, `DB_SYNC` |
| Redis | `REDIS_URL` or `REDIS_TLS_URL`, `REDIS_SOURCE`, `REDIS_TTL` |
| Cardano | `BLOCKFROST_API_KEY` |
| IPFS | `PINATA_JWT`, `PINATA_GATEWAY_DOMAIN`, `PINATA_GATEWAY_KEY` |
| Secrets | `COOKIE_SESSION_SECRET`, `CODE_MASTER` |

## Known limitations

Read these before reusing any of this code:

- Admin routes are protected only by a shared code (`CODE_MASTER`). A JWT
  middleware exists in `src/middleware` but is not attached to any route.
- TLS certificate verification is turned off for the Postgres and Redis
  connections.
- Dependencies are out of date and carry known advisories.

## History

This repository was re-published in December 2026 as a single commit.
Earlier history was removed because it contained deployment credentials.

## Security

Please report vulnerabilities privately — see [SECURITY.md](SECURITY.md).
