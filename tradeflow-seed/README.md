# TradeFlow – Database Seed Script

Populates the local development database with deterministic, realistic historical protocol data for frontend development and contributor onboarding.

## What it generates

| Entity | Count | Notes |
|--------|-------|-------|
| Users  | 20    | Realistic Stellar G-addresses, faker usernames/emails |
| Pools  | 3     | XLM/USDC · XLM/BTC · USDC/EURC |
| Swaps  | 5,000 | Spread across a 30-day window, GBM price walk, realistic fees |

## Quick start

```bash
# 1. Install dependencies (if not already in the project)
npm install @faker-js/faker

# 2. Make sure your local DB is running and .env has DATABASE_URL set

# 3. Run the seed
npm run seed
```

## Integration into existing project

**1. Add the seed script to your existing `package.json`:**
```json
{
  "scripts": {
    "seed": "ts-node --esm scripts/seed.ts"
  }
}
```

**2. Copy `scripts/seed.ts` into the project root's `scripts/` folder.**

**3. If your schema already has `User`, `Pool`, and `Swap` models**, the seed script will use them as-is — just make sure the field names match. If not, refer to `prisma/schema.prisma` in this PR for the expected shape and merge accordingly.

## Behaviour

- **Idempotent** — runs `deleteMany()` on Swap → Pool → User (respecting FK order) before every seed, so re-running never causes primary key collisions.
- **Single transaction** — all 5,000 swap inserts are batched in chunks of 500 inside one `prisma.$transaction()` call for maximum performance.
- **Realistic prices** — uses Geometric Brownian Motion to simulate natural price drift per pool over the 30-day window.
- **Valid swap math** — every swap has: `amountOut = amountIn × rate × (1 − 0.003 fee) × (1 ± slippage)`
- **Weighted statuses** — 92% COMPLETED / 5% FAILED / 3% PENDING to mirror production distributions.

## Stellar Address Format

Generated addresses follow the real Stellar format:
- Start with `G`
- 56 characters total
- Base32 character set (`A–Z`, `2–7`)

Example: `GAFK3RZQWBSTNEQL7TMOPQKN4YPVM5UETWDHCDM2AQISVBZPLA6NXER`
