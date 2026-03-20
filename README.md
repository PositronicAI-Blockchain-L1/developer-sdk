<div align="center">

<img src="https://positronic-ai.network/favicon.png" width="80" alt="Positronic">

# Positronic Developer SDK

### Official SDKs for building on the Positronic (ASF) blockchain

[![JavaScript](https://img.shields.io/badge/JavaScript-SDK-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)]()
[![Python](https://img.shields.io/badge/Python-SDK-3776AB?style=for-the-badge&logo=python&logoColor=white)]()
[![Telegram](https://img.shields.io/badge/Telegram-Mini_App-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)]()
[![RPC](https://img.shields.io/badge/RPC_Methods-213-00E5FF?style=for-the-badge)]()

</div>

---

## Overview

Build decentralized applications on Positronic with our official SDKs. Full access to **213 RPC methods** covering blockchain operations, AI validation, DeFi, gaming, identity, and more.

## Available SDKs

### JavaScript / TypeScript SDK

Full-featured SDK for web and Node.js applications.

```javascript
import { PositronicClient } from '@positronic/sdk';

const client = new PositronicClient('https://testnet.positronic-ai.network');

// Create wallet
const wallet = await client.createWallet();

// Send transaction with AI validation
const tx = await client.sendTransaction({
  to: recipientAddress,
  value: '100',
  symbol: 'ASF'
});

// Check AI score
console.log('AI Score: ' + tx.aiScore);
console.log('Status: ' + tx.status);
```

### Python SDK

Backend-focused SDK for server applications and data analysis.

```python
from positronic_sdk import PositronicClient

client = PositronicClient("https://testnet.positronic-ai.network")

# Query blockchain state
block = client.get_block("latest")
balance = client.get_balance(address)

# Deploy PRC-20 token
token = client.deploy_prc20(
    name="MyToken",
    symbol="MTK",
    total_supply=1_000_000
)
```

### Telegram Mini App SDK

Build Telegram Mini Apps with native Positronic integration.

```javascript
import { PositronicTelegram } from '@positronic/telegram-sdk';

const app = new PositronicTelegram();

// In-chat wallet
const wallet = await app.getOrCreateWallet();

// Send tokens within Telegram
await app.sendTokens({
  to: chatMember,
  amount: '50',
  symbol: 'ASF'
});
```

## RPC Methods (213 Total)

| Category | Methods | Description |
|----------|---------|-------------|
| **Blockchain** | 42 | Blocks, transactions, state queries |
| **Wallet** | 18 | Account management, balances, history |
| **AI Validation** | 24 | Scoring, model status, quarantine |
| **DPoS** | 22 | Staking, delegation, elections, slashing |
| **Tokens (PRC-20)** | 16 | Deploy, transfer, approve, metadata |
| **NFTs (PRC-721)** | 14 | Mint, transfer, marketplace |
| **Bridge** | 12 | Cross-chain lock, confirm, relay |
| **Identity (DID)** | 11 | Create, resolve, verify, deactivate |
| **Gaming (FOCG)** | 15 | Sessions, scores, anti-cheat |
| **Governance** | 12 | Proposals, voting, treasury |
| **AI Agents** | 11 | Register, discover, execute, score |
| **RWA (PRC-3643)** | 10 | Tokenize, dividends, compliance |
| **Neural** | 13 | Preservation, recovery, diagnostics |
| **Ethereum Compat** | 13 | eth_* namespace compatibility |

## Quick Start

### 1. Install

```bash
# JavaScript
npm install @positronic/sdk

# Python
pip install positronic-sdk
```

### 2. Connect to Testnet

```bash
# Get test ASF tokens
curl https://faucet.positronic-ai.network/api/faucet \
  -d '{"address": "your_address"}'
```

### 3. Explore the API

Full API documentation with interactive examples: **[positronic-ai.network/docs](https://positronic-ai.network/docs/)**

## Chain Connection

| Network | RPC Endpoint | Chain ID |
|---------|-------------|----------|
| Mainnet | `https://rpc.positronic-ai.network` | 420420 |
| Testnet | `https://testnet.positronic-ai.network` | 420421 |

## Features Matrix

| Feature | JS SDK | Python SDK | Telegram SDK |
|---------|--------|------------|--------------|
| Wallet Management | Yes | Yes | Yes |
| Transaction Signing | Yes | Yes | Yes |
| PRC-20 Tokens | Yes | Yes | Yes |
| PRC-721 NFTs | Yes | Yes | No |
| AI Score Queries | Yes | Yes | Yes |
| WebSocket Events | Yes | Yes | No |
| DID Identity | Yes | Yes | No |
| Bridge Operations | Yes | Yes | No |
| Post-Quantum Sigs | Yes | Yes | Yes |
| Game SDK | Yes | No | Yes |

## Security

- All SDKs sign transactions **client-side** — private keys never leave the device
- Post-quantum signatures (ML-DSA-44) supported alongside Ed25519
- TLS enforced for all RPC connections
- No telemetry or analytics collected

## Links

| Resource | Link |
|----------|------|
| API Docs (213 methods) | [positronic-ai.network/docs](https://positronic-ai.network/docs/) |
| Faucet (Test ASF) | [positronic-ai.network/faucet](https://positronic-ai.network/faucet/) |
| Explorer | [positronic-ai.network/explorer](https://positronic-ai.network/explorer/) |
| Testnet Guide | [positronic-ai.network/testnet](https://positronic-ai.network/testnet/) |

---

<div align="center">

**Build the future. Ship with confidence.**

*213 RPC methods. 3 SDKs. Zero limits.*

</div>
