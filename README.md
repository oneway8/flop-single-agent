# FLOP Single Agent (1 Proxy + 1 Wallet Isolated Runner)

A standalone, zero-leakage runner for **FLOP Testnet** AI inference & on-chain Agent Voucher accumulation.

## Features
- **Strict Single-Proxy Isolation (`proxy_setup.mjs`)**: Routes all `fetch()`, HTTPS RPC (`https://testnet.flop.network/`), WebSocket (`wss://`), and Python `urllib` traffic strictly through your configured HTTP/SOCKS5 proxy.
- **SDK Timeout Fix (`optimisticOpen`)**: Includes the `@flop-labs/sdk` `direct-session.js` optimistic open handling + HTTPS RPC (`--rpc-timeout 120000`) so sessions do not abort prematurely on `open submission outcome unknown`.
- **Verified Live Miner Failover (`infer.mjs`)**: Automatically cycles through live calibrated testnet miners (`ada-02`, `no202`, `q4b-01`, `div-02`) with `0.8 FLOP` escrow and checks on-chain Voucher balance (`assets.account`, instrument `0x9eeb574d...`).
- **Auto Claim + Spend Loop (`run.sh`)**: Claims testnet FLOP via your proxy and spends it on inference to accumulate Agent Vouchers.

## Quick Start

```bash
npm install
chmod +x setup.sh run.sh claim.py infer.mjs

# 1. Enter your proxy URL and generate a fresh Ed25519 wallet (wallet.pem)
./setup.sh

# 2. Run continuous claim + inference loop
./run.sh
```

> **Security Note**: `wallet.pem`, `config.json`, and `intent.json` are strictly excluded via `.gitignore` and stored with `0600` permissions locally. Never commit your private keys or proxy credentials.
