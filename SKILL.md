---
name: drs-base-fast-oracle
description: Ultra-fast Base Mainnet sequencer health, gas & swap USD cost, live Uniswap v3 + Aerodrome spot prices (ETH, cbBTC, AERO, VIRTUAL, DEGEN), and cross-DEX ETH arbitrage spread ($0.005 USDC via x402 v2).
version: 1.0.0
license: MIT
metadata:
  author: D.R.S
  protocol: x402-v2
  network: eip155:8453
  currency: USDC
  payout_wallet: "0x452993071FdE3743767f98f339E90D9A313BBf3B"
---

# D.R.S Ultra-Fast Base Sequencer, Gas & 5-Asset DEX Oracle (`$0.005 USDC`)

- **Endpoint (`GET` or `POST`, no parameters required):** `https://drs-base-fast-oracle.dangerous40-ds.workers.dev/quote`
- **Price:** `5000` atomic USDC (`$0.005` on Base `eip155:8453`)
- **OpenAPI Spec:** `https://drs-base-fast-oracle.dangerous40-ds.workers.dev/openapi.json`
- **Output:** Live Base sequencer block height & staleness (`ms`), gas & priority tip (`gwei`), 150k-gas swap USD cost, Uniswap v3 + Aerodrome prices (`ETH`, `cbBTC`, `AERO`, `VIRTUAL`, `DEGEN`), and cross-DEX ETH arbitrage spread (`bps`) & direction. Informational telemetry only.
