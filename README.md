# Stellar Sentinel Protocol

> Decentralized Harassment Reporting and Authority Accountability System

![Stellar](https://img.shields.io/badge/Stellar-Testnet-blue)
![Soroban](https://img.shields.io/badge/Soroban-Smart%20Contracts-orange)
![License](https://img.shields.io/badge/license-MIT-green)

## Overview

Stellar Sentinel is a decentralized protocol built on the Stellar blockchain that enables anonymous harassment reporting with on-chain signal aggregation and authority accountability tracking. The system ensures that authorities respond to complaints within committed timeframes, with all actions recorded immutably on-chain.

### Key Features

- **Anonymous Complaint Submission** - Submit reports without revealing your identity, with evidence hashes stored on-chain
- **Signal Aggregation** - Complaints are aggregated by context (organization) with threshold monitoring
- **Authority Accountability** - Authorities commit to response windows and are held accountable for missed deadlines
- **Automatic Escalation** - When signal thresholds are crossed, deadlines are created and escalation is triggered
- **Public Audit Trail** - All events are emitted as Soroban events for transparency
- **Anti-Spam Protection** - XLM bond requirement and rate limiting prevent abuse

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Frontend (React)                          │
│  - Freighter Wallet Integration                                  │
│  - Complaint Submission Form                                     │
│  - Signal Dashboard                                              │
│  - Authority Panel                                               │
│  - Audit Log Viewer                                              │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Stellar Testnet                               │
│  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐   │
│  │  Complaint      │ │  Signal         │ │  Authority      │   │
│  │  Registry       │ │  Aggregator     │ │  Manager        │   │
│  │                 │ │                 │ │                 │   │
│  │ - Submit        │ │ - Aggregate     │ │ - Register      │   │
│  │ - Acknowledge   │ │ - Thresholds    │ │ - Deadlines     │   │
│  │ - Resolve       │ │ - Events        │ │ - Performance   │   │
│  └─────────────────┘ └─────────────────┘ └─────────────────┘   │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Event Monitor (Node.js)                       │
│  - Listens to Soroban Events via Horizon API                    │
│  - Triggers automated workflows                                  │
│  - Logs events for audit purposes                               │
└─────────────────────────────────────────────────────────────────┘
```

## Smart Contracts

### 1. ComplaintRegistry
Manages the lifecycle of complaints from submission to resolution.

**Functions:**
- `initialize(admin, bond_amount, max_complaints_per_window)`
- `submit_complaint(reporter, context_hash, evidence_hash)` → `complaint_id`
- `acknowledge_complaint(complaint_id, authority)`
- `resolve_complaint(complaint_id, resolution_hash, authority)`
- `get_complaint(complaint_id)` → `Complaint`
- `get_complaints_by_context(context_hash)` → `Vec<complaint_id>`

### 2. SignalAggregator
Aggregates complaint signals and monitors thresholds.

**Functions:**
- `initialize(admin, alert_threshold, escalation_threshold)`
- `aggregate_signal(complaint_id, context_hash, weight, caller)` → `ThresholdStatus`
- `get_context_signals(context_hash)` → `ContextSignals`
- `check_threshold(context_hash)` → `ThresholdStatus`
- `update_thresholds(admin, alert, escalation)`

### 3. AuthorityManager
Tracks authority deadlines and performance metrics.

**Functions:**
- `initialize(admin, default_response_window)`
- `register_authority(authority, context_hash, response_window_seconds)`
- `create_deadline(complaint_id, authority, context_hash, caller)`
- `check_deadline(complaint_id)` → `DeadlineStatus`
- `acknowledge_deadline(complaint_id, authority)`
- `get_authority_performance(authority)` → `PerformanceMetrics`

## Prerequisites

- [Rust](https://rustup.rs/) (latest stable)
- [Stellar CLI](https://github.com/stellar/stellar-cli) (`cargo install --locked stellar-cli`)
- [Node.js](https://nodejs.org/) (v18+)
- [Freighter Wallet](https://www.freighter.app/) browser extension

## Quick Start

### 1. Clone and Setup

```bash
cd stellar-sentinel
```

### 2. Deploy Contracts (Unix/Mac)

```bash
chmod +x scripts/deploy.sh
./scripts/deploy.sh
```

### 2. Deploy Contracts (Windows PowerShell)

```powershell
.\scripts\deploy.ps1
```

### 3. Start Frontend

```bash
cd frontend
cp ../.env .env
npm install
npm run dev
```

### 4. Start Event Monitor

```bash
cd event-monitor
cp ../.env .env
npm install
npm start
```

## Manual Deployment

### Build Contracts

```bash
cd contracts
stellar contract build
```

### Deploy to Testnet

```bash
# Generate deployer identity
stellar keys generate deployer --network testnet

# Fund with Friendbot
curl "https://friendbot.stellar.org?addr=$(stellar keys address deployer)"

# Deploy each contract
stellar contract deploy \
  --wasm complaint-registry/target/wasm32-unknown-unknown/release/complaint_registry.wasm \
  --source deployer \
  --network testnet
```

### Initialize Contracts

```bash
stellar contract invoke \
  --id <CONTRACT_ID> \
  --source deployer \
  --network testnet \
  -- \
  initialize \
  --admin <ADMIN_ADDRESS> \
  --bond_amount 50000000 \
  --max_complaints_per_window 3
```

## Configuration

### Environment Variables

Create a `.env` file in the project root:

```env
# Contract IDs (set after deployment)
VITE_COMPLAINT_REGISTRY_CONTRACT_ID=C...
VITE_SIGNAL_AGGREGATOR_CONTRACT_ID=C...
VITE_AUTHORITY_MANAGER_CONTRACT_ID=C...

# Pinata IPFS (optional)
VITE_PINATA_API_KEY=your_api_key
VITE_PINATA_SECRET_KEY=your_secret_key

# Event Monitor
SOROBAN_RPC_URL=https://soroban-testnet.stellar.org
POLL_INTERVAL=5000
```

## Demo Workflow

1. **Connect Wallet** - Use Freighter on Stellar Testnet
2. **Fund Account** - Click "Fund with Friendbot" in sidebar
3. **Submit Complaint** - Navigate to Submit Report, select organization, add evidence
4. **View Dashboard** - See signal counts and threshold status
5. **Authority Actions** - Register as authority, acknowledge deadlines
6. **Audit Trail** - View all events in the Audit Log

### Demo Scenario

1. Reporter submits 3 complaints to "TechCorp" context
2. Third complaint crosses alert threshold (set to 3)
3. System creates deadline for registered authority
4. Authority acknowledges within deadline → resolved path
5. Submit 2 more complaints
6. Fifth complaint crosses escalation threshold (set to 5)
7. Public accountability broadcast triggered
8. All events visible in immutable audit log

## Testing

### Run Contract Tests

```bash
cd contracts
cargo test
```

### Run Specific Contract Tests

```bash
cd contracts/complaint-registry
cargo test
```

## Project Structure

```
stellar-sentinel/
├── contracts/
│   ├── complaint-registry/
│   │   ├── src/lib.rs          # Contract implementation
│   │   └── Cargo.toml
│   ├── signal-aggregator/
│   │   ├── src/lib.rs
│   │   └── Cargo.toml
│   └── authority-manager/
│       ├── src/lib.rs
│       └── Cargo.toml
├── frontend/
│   ├── src/
│   │   ├── components/         # React components
│   │   ├── hooks/              # Custom hooks
│   │   ├── lib/                # Utilities
│   │   └── App.tsx
│   └── package.json
├── event-monitor/
│   ├── src/
│   │   └── index.ts            # Event monitoring service
│   └── package.json
├── scripts/
│   ├── deploy.sh               # Unix deployment script
│   └── deploy.ps1              # Windows deployment script
└── README.md
```

## API Reference

### Events Emitted

| Event | Contract | Data |
|-------|----------|------|
| `ComplaintSubmitted` | ComplaintRegistry | `complaint_id, context_hash, timestamp` |
| `ComplaintAcknowledged` | ComplaintRegistry | `complaint_id, authority, timestamp` |
| `ComplaintResolved` | ComplaintRegistry | `complaint_id, timestamp` |
| `SignalAggregated` | SignalAggregator | `context_hash, new_total, timestamp` |
| `AlertThresholdCrossed` | SignalAggregator | `context_hash, signal_count, timestamp` |
| `EscalationThresholdCrossed` | SignalAggregator | `context_hash, signal_count, timestamp` |
| `AuthorityRegistered` | AuthorityManager | `authority, context_hash` |
| `DeadlineCreated` | AuthorityManager | `complaint_id, authority, expires_at` |
| `DeadlineMissed` | AuthorityManager | `complaint_id, authority, timestamp` |
| `DeadlineAcknowledged` | AuthorityManager | `complaint_id, authority, timestamp` |

## Security Considerations

- **Anonymity**: Reporter addresses are stored on-chain but only hashed evidence is stored, not content
- **Anti-Spam**: 5 XLM bond required per complaint, returned on resolution
- **Rate Limiting**: Max 3 complaints per reporter per context per 30 days
- **Authority Verification**: Future versions should implement authority verification

## Roadmap

- [ ] Multi-sig authority approval
- [ ] Token-based reputation system
- [ ] Cross-contract calls for automated workflows
- [ ] Mobile app with push notifications
- [ ] Mainnet deployment

## License

MIT License - see LICENSE file for details

## Acknowledgments

- Built for the Stellar Hackathon
- Powered by Soroban Smart Contracts
- Frontend wallet integration via Freighter

---

**Built with ❤️ for accountability and transparency**

Co-Authored-By: Warp <agent@warp.dev>
