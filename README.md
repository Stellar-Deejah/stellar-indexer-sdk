# 🔍 Stellar Indexer SDK

A modular, developer-first TypeScript SDK for indexing Stellar ledger data and
Soroban contract events. Point it at any contract address, define your event
schema, and get a fully queryable database of on-chain activity — with zero
infrastructure boilerplate.

Designed as a primitive: use it as a library in your backend, or extend the
adapter layer to push data into any datastore you choose.

---

## 🏗️ Technical Architecture

- **Data Sources:** Stellar Horizon API (ledgers, transactions, effects) +
  Soroban RPC (`getEvents`, `getLedgerEntries`)
- **Parser Pipeline:** Composable parsers transform raw XDR and JSON responses
  into strongly-typed TypeScript objects
- **Storage Adapters:** Abstract `StorageAdapter` interface with included
  SQLite (dev) and PostgreSQL (prod) implementations — bring your own adapter
  for Redis, DynamoDB, etc.
- **Subscriptions:** Long-poll and cursor-based streaming for real-time indexing
  with automatic retry and checkpoint recovery
- **Types:** Full TypeScript types for Stellar primitives, Soroban events,
  and contract invocations

---

## 🌊 Drips Wave Program

This repository participates in the **Drips Wave Program**. Each week, scoped
issues are opened and funded — contributors earn Points redeemable for real
monetary rewards.

### How to Participate

**Step 1 — Register**
Visit [drips.network/wave/stellar](https://www.drips.network/wave/stellar)
and connect your GitHub account.

**Step 2 — Find an Issue**
Issues are tagged by complexity:
| Label | Base Points | Examples |
|---|---|---|
| `wave:trivial` | 100 pts | Add JSDoc comments, fix type errors |
| `wave:medium` | 300 pts | Build a new storage adapter, add parser |
| `wave:high` | 600 pts | Implement RPC subscriber, cursor checkpointing |

**Step 3 — Apply on Drips**
Click **Apply** on the issue inside the Drips dashboard. Do not open a PR
before your application is approved.

**Step 4 — Open a Pull Request**
Reference the issue, ensure all tests pass (`npm test`), and follow the
code style guide.

**Step 5 — Earn Rewards**
Merged PRs earn Points. After each Wave, your rewards are distributed
proportionally. Complete KYC on Drips to withdraw.

---

## 📁 Project Structure
```
stellar-indexer-sdk/
├── src/
│   ├── indexer/              # Core Indexer class and config
│   ├── parsers/              # Event, Ledger, and Transaction parsers
│   ├── storage/
│   │   └── adapters/         # SQLite, PostgreSQL, (extensible)
│   ├── subscribers/          # Horizon + Soroban RPC data streams
│   └── types/                # Shared TypeScript types
├── scripts/                  # DB bootstrap and migration scripts
├── tests/
│   ├── unit/
│   └── integration/
├── examples/
│   ├── basic-indexer/        # Index XLM transfers
│   └── soroban-events/       # Index custom contract events
└── README.md
```

## ⚡ Quick Start
```typescript
import { Indexer, HorizonSubscriber, SQLiteAdapter } from 'stellar-indexer-sdk';

const indexer = new Indexer({
  subscriber: new HorizonSubscriber({ network: 'testnet' }),
  storage: new SQLiteAdapter({ path: './stellar.db' }),
  startLedger: 1000000,
});

await indexer.start();
```

## 🤝 Contributing

Claim issues via the Drips Wave dashboard before opening a PR.
Run `npm test` to verify all tests pass locally.