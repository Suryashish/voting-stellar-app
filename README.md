# VoteChain 🗳️

![Description of image](./public/screenshot.png)

Contract Address - 
https://stellar.expert/explorer/testnet/contract/CCNE7YZYBDOR62DJZHP3OHCWGWS6GVAC7LMDWI5OBD46GCSGR6YAWL5M


> **On-chain polling on Stellar — transparent, tamper-proof, cryptographically signed.**

VoteChain is a decentralized voting and polling system built with a **Soroban smart contract** on the Stellar blockchain and a **React** frontend. Every poll, every vote, and every result lives permanently on-chain. No servers. No databases. No trust required.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Smart Contract](#smart-contract)
  - [Data Model](#data-model)
  - [Contract Methods](#contract-methods)
  - [Error Codes](#error-codes)
- [Frontend](#frontend)
  - [App Screens](#app-screens)
  - [Wallet Integration](#wallet-integration)
- [Configuration](#configuration)
- [Deployment](#deployment)
- [Limitations & Known Issues](#limitations--known-issues)
- [License](#license)

---

## Overview

VoteChain lets anyone with a Stellar wallet create a poll, share it by its unique ID, and collect cryptographically-verified votes. Results are stored in a Soroban contract and are publicly queryable by anyone — no login needed to read, only to write.

The project consists of two parts:

| Part | Description |
|---|---|
| `contract/` | Rust no-std Soroban smart contract |
| `frontend/` | React + Vite app with Freighter wallet integration |

---

## Features

- **Create polls** with a custom question, number of options, and an expiry timestamp
- **Cast votes** signed by your Freighter wallet — one address, one vote, enforced on-chain
- **Close polls** early — only the original creator can do this
- **Query results** at any time, from anywhere, with no authentication
- **List all polls** ever created on the contract
- **Check voting status** for any address on any poll
- Confirm-to-close guard in the UI to prevent accidental poll closure
- Fully responsive landing page with wallet status bar

---

## Tech Stack

| Layer | Technology |
|---|---|
| Smart contract | Rust (no\_std), Soroban SDK |
| Blockchain | Stellar Testnet |
| RPC | `soroban-testnet.stellar.org` |
| Frontend | React 18, Vite |
| Wallet | Freighter (`@stellar/freighter-api`) |
| Stellar SDK | `@stellar/stellar-sdk` |
| Styling | Plain CSS (custom properties, no framework) |
| Fonts | Playfair Display, DM Sans, DM Mono |

---

## Project Structure

```
votechain/
├── contract/
│   ├── src/
│   │   └── lib.rs          # Soroban smart contract
│   └── Cargo.toml
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── lib/
│   │   │   └── stellar.js  # Stellar SDK helpers & contract calls
│   │   ├── App.jsx         # Main React component
│   │   ├── App.css         # Stylesheet
│   │   └── main.jsx
│   └── index.html          # Landing page (standalone HTML version)
└── README.md
```

---

## Prerequisites

- [Node.js](https://nodejs.org/) v18+
- [Rust](https://www.rust-lang.org/tools/install) + `wasm32-unknown-unknown` target
- [Stellar CLI](https://developers.stellar.org/docs/tools/developer-tools/cli/install-cli) (`stellar`)
- [Freighter wallet](https://www.freighter.app/) browser extension
- A funded Stellar **Testnet** account (use [Friendbot](https://friendbot.stellar.org/))

---

## Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/your-username/votechain.git
cd votechain
```

### 2. Install frontend dependencies

```bash
cd frontend
npm install
```

### 3. Build and deploy the smart contract

```bash
cd ../contract

# Add the wasm target if you haven't already
rustup target add wasm32-unknown-unknown

# Build
stellar contract build

# Deploy to Testnet
stellar contract deploy \
  --wasm target/wasm32-unknown-unknown/release/voting_polling_contract.wasm \
  --source <YOUR_SECRET_KEY> \
  --network testnet
```

Copy the returned **Contract ID** — you'll need it in the next step.

### 4. Configure the frontend

Open `frontend/src/lib/stellar.js` and update:

```js
export const CONTRACT_ID = "YOUR_CONTRACT_ID_HERE";
export const DEMO_ADDR   = "YOUR_PUBLIC_KEY_HERE"; // used for read-only simulations
```

### 5. Run the dev server

```bash
cd frontend
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

---

## Smart Contract

### Data Model

#### `Poll`

| Field | Type | Description |
|---|---|---|
| `creator` | `Address` | Wallet that created the poll |
| `question` | `String` | The poll question |
| `options_count` | `u32` | Number of voting options (0-indexed) |
| `total_votes` | `u32` | Running vote count |
| `is_closed` | `bool` | Whether the poll has been closed |
| `created_at` | `u64` | Ledger timestamp at creation |
| `end_time` | `u64` | Unix timestamp when the poll expires |

#### Storage Keys (`DataKey`)

| Key | Stores |
|---|---|
| `PollList` | `Vec<Symbol>` — all poll IDs |
| `Poll(id)` | `Poll` struct |
| `VoteRecord(id, address)` | `u32` — the option that address voted for |
| `VoteTally(id, option)` | `u32` — vote count for that option |

---

### Contract Methods

#### `create_poll`

```rust
pub fn create_poll(
    env: Env,
    id: Symbol,
    creator: Address,
    question: String,
    options_count: u32,
    end_time: u64,
)
```

Creates a new poll. Requires auth from `creator`. Panics if the ID already exists, the question is empty, or `options_count` is zero.

---

#### `cast_vote`

```rust
pub fn cast_vote(env: Env, poll_id: Symbol, voter: Address, option_index: u32)
```

Records a vote. Requires auth from `voter`. Panics if the poll is closed, the option index is out of range, or the address has already voted.

---

#### `close_poll`

```rust
pub fn close_poll(env: Env, poll_id: Symbol, creator: Address)
```

Closes a poll permanently. Only the original creator can call this.

---

#### `get_results`

```rust
pub fn get_results(env: Env, poll_id: Symbol) -> Map<u32, u32>
```

Returns a map of `{ option_index → vote_count }` for every option. Read-only — no auth required.

---

#### `get_poll`

```rust
pub fn get_poll(env: Env, id: Symbol) -> Option<Poll>
```

Returns the full `Poll` struct, or `None` if not found.

---

#### `list_polls`

```rust
pub fn list_polls(env: Env) -> Vec<Symbol>
```

Returns all poll IDs ever created on this contract instance.

---

#### `has_voted`

```rust
pub fn has_voted(env: Env, poll_id: Symbol, voter: Address) -> bool
```

Returns `true` if the given address has already cast a vote on this poll.

---

### Error Codes

| Code | Value | Meaning |
|---|---|---|
| `PollNotFound` | 1 | No poll exists with that ID |
| `PollAlreadyExists` | 2 | A poll with that ID was already created |
| `PollClosed` | 3 | The poll has been closed and accepts no more votes |
| `AlreadyVoted` | 4 | This address has already voted |
| `InvalidOption` | 5 | `option_index` is >= `options_count` |
| `NotCreator` | 6 | Caller is not the poll's creator |
| `InvalidQuestion` | 7 | Question string is empty |
| `InvalidOptionsCount` | 8 | `options_count` is zero |

---

## Frontend

### App Screens

| Screen | Description |
|---|---|
| **Landing page** | Hero, features, how-it-works — scrolls into the app |
| **Create Poll** | Form to deploy a new poll: ID, question, options count, end time, close button |
| **Cast Vote** | Form to vote on an existing poll by ID and option index |
| **Results** | Query buttons: Get Results, Has Voted?, Get Poll, List Polls |

All screens share a live **terminal output panel** at the bottom showing the raw response from the contract, with a `SUCCESS / ERROR / IDLE` status badge.

### Wallet Integration

The app uses the [Freighter API](https://www.freighter.app/):

```js
import { isAllowed, requestAccess, signTransaction } from "@stellar/freighter-api";
```

- **Read operations** (`get_results`, `get_poll`, `list_polls`, `has_voted`) use simulation — no signature required, so they work even without a connected wallet.
- **Write operations** (`create_poll`, `cast_vote`, `close_poll`) require Freighter to be installed, connected, and set to the **Testnet** network.

---

## Configuration

All environment configuration lives in `frontend/src/lib/stellar.js`:

```js
export const CONTRACT_ID       = "CCNE7YZYBDOR62DJZHP3OHCWGWS6GVAC7LMDWI5OBD46GCSGR6YAWL5M";
export const DEMO_ADDR         = "GDNV2S6S4AQ7KIJQRTQWZIGZUSZXQEOGFHOPC3FPEXCQ2ZZUP5ER73O6";
const        RPC_URL           = "https://soroban-testnet.stellar.org";
const        NETWORK_PASSPHRASE = Networks.TESTNET;
```

| Variable | Purpose |
|---|---|
| `CONTRACT_ID` | The deployed Soroban contract address |
| `DEMO_ADDR` | Any funded Testnet address used as the sender for read-only simulations |
| `RPC_URL` | Soroban RPC endpoint |
| `NETWORK_PASSPHRASE` | Must match Freighter's selected network |

> ⚠️ **Never commit a secret key.** `DEMO_ADDR` is a public key only — it is safe to commit.

---

## Deployment

### Contract

Re-deploy after any changes to `lib.rs`:

```bash
stellar contract build
stellar contract deploy \
  --wasm target/wasm32-unknown-unknown/release/voting_polling_contract.wasm \
  --source <YOUR_SECRET_KEY> \
  --network testnet
```

Update `CONTRACT_ID` in `stellar.js` with the new address.

### Frontend

```bash
cd frontend
npm run build        # outputs to dist/
```

Deploy the `dist/` folder to any static host: **Vercel**, **Netlify**, **Cloudflare Pages**, **GitHub Pages**, etc.

---

## Limitations & Known Issues

- **Testnet only** — the contract is deployed on Stellar Testnet. Do not use real funds.
- **Instance storage** — all data is stored in `instance` storage. For production, consider `persistent` or `temporary` storage with appropriate TTL management and state archival.
- **No option labels** — options are stored as numeric indices (`0`, `1`, `2`…). A future version could store option text alongside the poll struct.
- **Poll IDs are Symbols** — Stellar Symbols are limited to 32 characters, alphanumeric + underscore only.
- **No pagination** — `list_polls` returns all IDs. For contracts with many polls, this could exceed limits; pagination would be needed.
- **Freighter required** for writes — MetaMask and other wallets are not supported.

---

## License

MIT — see `LICENSE` for details.

---

<p align="center">Built on Stellar · Secured by Soroban · Open to everyone</p>