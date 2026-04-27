# AGENTS.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

Stellar Sentinel is a decentralized harassment reporting protocol on Stellar/Soroban with three main components:
- **contracts/**: Three Soroban smart contracts (Rust)
- **frontend/**: React + TypeScript web app with Freighter wallet integration
- **event-monitor/**: Node.js service that listens to Soroban events

## Build & Run Commands

### Smart Contracts (Rust/Soroban)
```bash
# Build all contracts
cd contracts && stellar contract build

# Run all contract tests
cd contracts && cargo test

# Run tests for a specific contract
cd contracts/complaint-registry && cargo test

# Run a single test
cd contracts/complaint-registry && cargo test test_submit_complaint

# Deploy to testnet (Windows)
.\scripts\deploy.ps1

# Deploy to testnet (Unix)
./scripts/deploy.sh
```

### Frontend (React)
```bash
cd frontend
npm install
npm run dev      # Start dev server (http://localhost:5173)
npm run build    # Production build
npm run lint     # ESLint check
```

### Event Monitor (Node.js)
```bash
cd event-monitor
npm install
npm start        # Run monitor
npm run dev      # Run with watch mode
```

## Architecture

### Contract Interaction Flow
```
Reporter → ComplaintRegistry.submit_complaint() 
    → emits ComplaintSubmitted event
    → Event Monitor detects event
    → calls SignalAggregator.aggregate_signal()
    → if threshold crossed, emits AlertThresholdCrossed
    → calls AuthorityManager.create_deadline()
```

### Smart Contract Patterns
- All contracts use `#![no_std]` and Soroban SDK 21.0.0
- Storage: `instance()` for config, `persistent()` for data
- All state-changing functions emit events via `env.events().publish()`
- Error handling uses custom `ContractError` enums with `#[contracttype]`
- Functions return `Result<T, ContractError>`

### Frontend Architecture
- **hooks/useWallet.ts**: Freighter wallet connection, signing, friendbot funding
- **hooks/useContracts.ts**: All Soroban contract interactions via stellar-sdk
- **hooks/useIPFS.ts**: Pinata IPFS uploads with local fallback
- **lib/contracts.ts**: Contract IDs, network config, utility functions

### Key Type Mappings (Contract ↔ Frontend)
- `BytesN<32>` → hex string (use `hexToBytes32()` to convert)
- `Address` → Stellar public key string
- `u64` timestamps → Unix seconds (multiply by 1000 for JS Date)
- Contract enums → numeric values (see `ComplaintStatus`, `ThresholdStatus`, `DeadlineStatus` in `lib/contracts.ts`)

## Environment Configuration

Contract IDs must be set in `.env` after deployment:
```
VITE_COMPLAINT_REGISTRY_CONTRACT_ID=C...
VITE_SIGNAL_AGGREGATOR_CONTRACT_ID=C...
VITE_AUTHORITY_MANAGER_CONTRACT_ID=C...
```

Frontend works with demo data when contracts aren't configured.

## Soroban-Specific Notes

- Use `stellar contract build` not `cargo build` for WASM output
- Contract WASM goes to `target/wasm32-unknown-unknown/release/`
- Use `stellar contract invoke` to call deployed contracts
- Testnet RPC: `https://soroban-testnet.stellar.org`
- Fund testnet accounts via Friendbot: `https://friendbot.stellar.org?addr=<ADDRESS>`

## Freighter Wallet API (v2)

The frontend uses `@stellar/freighter-api` v2.0.0:
- Check installation: `window.freighter !== undefined`
- Request access: `freighterApi.requestAccess()` (not `setAllowed()`)
- Sign transactions: `freighterApi.signTransaction(xdr, { networkPassphrase })`
