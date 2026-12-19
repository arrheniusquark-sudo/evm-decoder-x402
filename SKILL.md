---
name: evm-decoder-x402
description: Decode EVM calldata and event logs and read Base contract storage slots for AI agents. Pay per request via x402 (0.05 USDC on Base), no API key.
---

# evm-decoder-x402

- **Live URL:** https://evm-decoder-x402.arrheniusquark.workers.dev/
- **Price:** 0.05 USDC per request
- **Network:** Base (eip155:8453)
- **Asset:** USDC `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`
- **Payee:** `0xC52A58dd1b94c5d66347ab57760B493bE8598310`
- **Protocol:** x402 (HTTP 402 Payment Required)

## Routes

- `POST /decode-calldata` — `{to, data}` -> decoded function + args (4byte/ABI lookup).
- `POST /decode-log` — `{topics[], data}` -> decoded event + args.
- `POST /storage` — `{address, slots[]}` -> raw Base storage slot values via `eth_getStorageAt`.

## Usage

1. Send the request unpaid. The service replies `402 Payment Required` with x402 payment requirements (price, network, asset, payee).
2. Sign the USDC payment authorization for Base and retry the identical request with the `X-PAYMENT` header.
3. The paid retry returns the decoded result as JSON.

```bash
# 1) Unpaid -> 402 with payment requirements
curl -i -X POST https://evm-decoder-x402.arrheniusquark.workers.dev/decode-calldata \
  -H 'Content-Type: application/json' \
  -d '{"to":"0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913","data":"0xa9059cbb0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"}'

# 2) Paid retry (X-PAYMENT = signed x402 payment payload)
curl -X POST https://evm-decoder-x402.arrheniusquark.workers.dev/decode-calldata \
  -H 'Content-Type: application/json' \
  -H 'X-PAYMENT: <signed-payment-payload>' \
  -d '{"to":"0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913","data":"0xa9059cbb..."}'
```
