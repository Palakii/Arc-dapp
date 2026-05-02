# Arc DApp — USDC / EURC Swap

DApp สำหรับ Swap USDC → EURC และแสดงยอดเหรียญ บน Arc Testnet
สร้างด้วย [Arc App Kit](https://docs.arc.network/app-kit) ตาม documentation เป๊ะๆ

## Stack

- **Next.js 15** (App Router)
- **Arc App Kit** (`@circle-fin/app-kit`) — Swap + Unified Balance
- **Viem v2 Adapter** (`@circle-fin/adapter-viem-v2`)
- **Wagmi v2** — MetaMask / browser wallet connection
- **TypeScript**

## Features

1. **Token Balance Panel** — แสดงยอด USDC และ EURC ของ wallet บน Arc Testnet
2. **Swap Panel** — Swap USDC → EURC บน Arc Testnet ผ่าน `kit.swap()`

## Setup

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment variables

```bash
cp .env.local.example .env.local
```

แก้ไข `.env.local`:

```env
NEXT_PUBLIC_KIT_KEY=your_kit_key_here
```

ขอ Kit Key (ฟรี) จาก [Circle Console](https://console.circle.com)

### 3. เตรียม wallet

- ติดตั้ง [MetaMask](https://metamask.io/)
- เพิ่ม Arc Testnet ใน MetaMask:
  - **Network Name**: Arc Testnet
  - **RPC URL**: `https://rpc.testnet.arc.network`
  - **Chain ID**: `1935`
  - **Symbol**: `ETH`
  - **Explorer**: `https://testnet.arcscan.app`
- ขอ testnet USDC จาก [Circle Faucet](https://faucet.circle.com)

### 4. Run

```bash
npm run dev
```

เปิด [http://localhost:3000](http://localhost:3000)

## How it works

### Swap (Arc App Kit)

ตาม [quickstart](https://docs.arc.network/app-kit/quickstarts/swap-tokens-same-chain):

```typescript
const result = await kit.swap({
  from: { adapter, chain: "Arc_Testnet" },
  tokenIn: "USDC",
  tokenOut: "EURC",
  amountIn: "1.00",
  config: {
    kitKey: process.env.NEXT_PUBLIC_KIT_KEY as string,
  },
});
```

### Balance (on-chain read)

อ่าน ERC-20 `balanceOf` โดยตรงบน Arc Testnet สำหรับทั้ง USDC และ EURC

## Token Addresses (Arc Testnet)

| Token | Address |
|-------|---------|
| USDC  | `0x1c7D4B196Cb0C7B01d743Fbc6116a902379C7238` |
| EURC  | `0x08210F9170F89Ab7658F0B5E3fF39b0E03C594D4` |

> **Note**: ตรวจสอบ address ล่าสุดที่ [Arc Supported Blockchains](https://docs.arc.network/app-kit/references/supported-blockchains)

## Project Structure

```
src/
├── app/
│   ├── layout.tsx        # Root layout + Providers
│   ├── page.tsx          # Main page
│   └── globals.css       # Design system
├── components/
│   ├── Providers.tsx     # Wagmi + React Query providers
│   ├── WalletButton.tsx  # MetaMask connect/disconnect
│   ├── TokenBalance.tsx  # USDC + EURC balance display
│   └── SwapPanel.tsx     # Swap UI using Arc App Kit
└── lib/
    ├── wagmi.ts          # Wagmi config + Arc Testnet chain
    └── arcKit.ts         # Arc App Kit helpers (swap)
```
