# TON Agent SDK 🤖⛓️

> **Agent Infrastructure toolkit for building AI agents on The Open Network (TON)**
> Submitted to: TON AI Agents Hackathon · Agent Infrastructure Track · $10,000

[![Version](https://img.shields.io/badge/version-1.0.0-0098EA)](.) [![TON](https://img.shields.io/badge/network-mainnet-00e5a0)](https://ton.org) [![License](https://img.shields.io/badge/license-MIT-green)](LICENSE) [![Live Demo](https://img.shields.io/badge/demo-live-f5c518)](https://ton-agent-sdk.github.io)

---

## 🎯 What problem does it solve?

Building AI agents on TON today requires deep knowledge of:
- TON Connect for wallet integration
- TON Payment Channels for micro-payments
- Agent-to-agent communication protocols
- TON Storage for decentralized state

**TON Agent SDK unifies all of this into a single, ergonomic API** — so developers can focus on building intelligent agents, not blockchain plumbing.

---

## ✨ Modules

| Module | Description | TON Integration |
|--------|-------------|-----------------|
| **WalletAdapter** | Connect wallets, query balances, sign messages | TON Connect |
| **PaymentChannel** | Instant off-chain micro-payments between agents | TON Payment Channels |
| **AgentCoordinator** | Register, discover, message, trust agents | TON DNS + on-chain registry |
| **TONStorage** | Decentralized agent state & data persistence | TON Storage |

---

## 🚀 Quick Start

```javascript
import { TonAgentSDK } from 'ton-agent-sdk';

const sdk = new TonAgentSDK({ network: 'mainnet' });

// Connect wallet + register agent
const { wallet, agent } = await sdk.init({
  name: 'MyAgent',
  capabilities: ['trading', 'payment'],
});

// Open a Payment Channel (TON Payment Channels)
const { channelId } = await sdk.payment.openChannel(agentAddress, 10);
await sdk.payment.sendPayment(channelId, 0.001, 'API fee'); // ~200ms

// Discover peer agents and send messages
const peers = await sdk.coordinator.discover('trading');
await sdk.coordinator.sendMessage(peers[0].agentId, { type: 'REQUEST_QUOTE' });

// Persist state to TON Storage
await sdk.storage.put('portfolio', { TON: 150, USDT: 800 });
```

---

## 🌐 Live Demo

**→ [Live on GitHub Pages](https://ton-agent-sdk.github.io)**

Includes 4 working agent demos:
- 📈 **Trading Agent** — Live TON/USDT price monitoring with SMA + RSI signals
- ⚡ **Payment Agent** — Real TON payments via Tonkeeper deeplink + batch/split demos
- 🗄️ **Storage Agent** — TON Storage read/write with CID verification
- 🌐 **Multi-Agent Orchestrator** — All agents coordinating together on TON

---

## 🏗️ Architecture

```
ton-agent-sdk/
├── index.html          # Live demo app (connect wallet & run agents)
└── README.md           # This file
```

---

## 🔌 TON Ecosystem Used

- ✅ **TON MCP** — Model Context Protocol for AI x TON
- ✅ **Agentic Wallet** — Wallet integration for autonomous agents
- ✅ **TON Payment Channels** — Off-chain micro-payment infrastructure
- ✅ **TON Storage** — Decentralized data persistence
- ✅ **TON DNS** — Human-readable agent addresses
- ✅ **TON Sites** — Hosted on TON infrastructure
- ✅ **TON Connect** — Wallet connection standard

---

## 📄 License

MIT © 2025 TON Agent SDK
