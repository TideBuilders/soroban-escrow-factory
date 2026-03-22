# soroban-escrow-factory

> A HorizonForge primitive — a Soroban factory contract pattern for deploying
> isolated, configurable escrow instances per trade, with a pluggable dispute
> resolution contract and full indexer support.

## Overview

`soroban-escrow-factory` implements the **factory pattern** on Soroban: one
master `factory` contract can spin up unlimited isolated `escrow_instance`
contracts — each scoped to a single trade pair, with its own state, timeouts,
and release conditions. A separate `dispute` contract provides a pluggable
arbitration hook for resolving contested trades.

---

## 🏗️ Technical Architecture

### Smart Contracts (`/contracts`)
- **`factory`**: Rust/Soroban — deploys new `escrow_instance` contracts on demand,
  maintains a registry of all deployed escrows by trade ID
- **`escrow_instance`**: Rust/Soroban — isolated per-trade escrow with:
  - `state.rs` — escrow status machine (Funded → Released / Refunded / Disputed)
  - `release.rs` — seller-triggered release after buyer confirmation
  - `refund.rs` — timeout-based or dispute-triggered refund
  - `events.rs` — on-chain event log per escrow
- **`dispute`**: Rust/Soroban — pluggable arbitration with configurable arbiters
  and resolution logic (`arbitration.rs`, `resolution.rs`)

### Indexer (`/indexer`)
- **Node.js** listener watching the factory contract for `EscrowDeployed` events
- `escrowProcessor.ts` — tracks per-escrow state transitions in **PostgreSQL** via **Prisma**
- REST API: `GET /escrows`, `GET /escrows/:id`, `GET /disputes`

### Frontend (`/frontend`)
- **Next.js 14** + **Tailwind CSS** + **Freighter Wallet**
- `EscrowCard` — real-time status per trade escrow
- `NewEscrowForm` — deploy a fresh escrow instance via factory
- `DisputePanel` — raise, track, and resolve disputes

---

## 🌊 Drips Wave Program

This repository participates in the **[Drips Wave Program](https://www.drips.network/)**
under **HorizonForge** — rewarding contributors who resolve labeled GitHub issues
with streamed on-chain token compensation.

### How to Earn Rewards

1. **Register** at [drips.network](https://www.drips.network/) and connect your wallet
2. **Find this project**: search `HorizonForge / soroban-escrow-factory`
3. **Pick a labeled issue** from the [Issues tab](../../issues):
   - 🟢 `drips:trivial` — Doc improvements, error messages, minor test additions (~$25–$50)
   - 🟡 `drips:medium` — Indexer handler, frontend component, REST endpoint (~$100–$250)
   - 🔴 `drips:high` — Factory pattern security, dispute arbitration logic, upgrade path (~$300–$800)
4. **Comment `/claim`** — do not start work before maintainer approval
5. **PR merged = reward streamed** automatically to your Drips wallet

---

## 📁 Project Structure
```
soroban-escrow-factory/
├── contracts/
│   ├── factory/src/
│   │   ├── lib.rs          # Factory entry points
│   │   ├── deploy.rs       # Escrow instance deployment
│   │   └── registry.rs     # Deployed escrow registry
│   ├── escrow_instance/src/
│   │   ├── lib.rs
│   │   ├── state.rs        # Status state machine
│   │   ├── release.rs      # Funds release logic
│   │   ├── refund.rs       # Refund logic
│   │   └── events.rs       # Per-escrow events
│   └── dispute/src/
│       ├── lib.rs
│       ├── arbitration.rs  # Arbiter management
│       └── resolution.rs   # Dispute resolution
├── frontend/
│   ├── components/
│   │   ├── EscrowCard/
│   │   ├── NewEscrowForm/
│   │   └── DisputePanel/
│   ├── hooks/
│   └── lib/
├── indexer/src/
│   ├── index.ts
│   ├── listeners/factoryListener.ts
│   ├── processors/escrowProcessor.ts
│   ├── db/prisma.ts
│   └── api/routes.ts
├── tests/
├── scripts/
│   ├── deploy_factory.ts
│   ├── create_escrow.ts
│   └── simulate_dispute.ts
├── docs/
│   ├── ARCHITECTURE.md
│   └── DISPUTE_FLOW.md
└── README.md
```

## Getting Started
```bash
# Build all contracts
cargo build --manifest-path contracts/factory/Cargo.toml \
  --target wasm32-unknown-unknown --release
cargo build --manifest-path contracts/escrow_instance/Cargo.toml \
  --target wasm32-unknown-unknown --release
cargo build --manifest-path contracts/dispute/Cargo.toml \
  --target wasm32-unknown-unknown --release

# Deploy factory
npx ts-node scripts/deploy_factory.ts --network testnet

# Create a new escrow instance via factory
npx ts-node scripts/create_escrow.ts --buyer GAAA --seller GBBB --amount 1000 --asset USDC

# Start indexer
npx ts-node indexer/src/index.ts

# Launch frontend
cd frontend && npm run dev
```

## License
Tidebuilders
