# GGUSD Balance Monitor - Public Version

A standalone web application for monitoring GGUSD token balances across multiple blockchains (Polygon, BSC, Solana), with category grouping, real-time balance fetching, and interactive management features.

## Features

### Core Functionality
- **Multi-chain balance tracking** — Fetches real-time GGUSD token balances from Polygon, BSC, and Solana
- **Uniswap V4 pool support** — Queries LP reserves directly from Uniswap V4 PoolManager contracts on Polygon and BSC
- **Total supply display** — Shows the GGUSD total market supply from Polygon
- **Contract-aware fetching** — Detects smart contract addresses via `eth_getCode` and attempts multiple balance retrieval strategies (ERC-20 balanceOf, custom read methods, Transfer event aggregation)

### Category Grouping
- Addresses are organized into configurable categories: Active LP, GGBox Income, GGBox Distribution, Stepn Marathon, Withdrawn LP, GGUSD, Others
- Each category shows a **summary row** with the total balance and percentage of total supply
- Category order and address order within categories are fully customizable via the Edit modal

### Summary Rows
- **"Amount belongs to FSL"** — Top-level summary showing the total balance and % for all addresses marked as belonging to FSL
- **Category subtotals** — Each category header shows summed balance and % of total supply
- **Grand Total** — Bottom row with the overall total balance and percentage

### Privacy & Security
- **Wallet addresses are hidden by default** — Displayed as `*********` until revealed
- **Password-protected reveal** — Click "Show Addresses" and enter the correct password to display full wallet addresses
- **One-click re-hide** — Click "Hide Addresses" to mask them again instantly (no password needed)

### Interactive Management
- **Add** — Add new wallet addresses via a modal form
- **Edit** — Edit all addresses in a modal with:
  - Two-level drag-and-drop: reorder entire categories or individual addresses within a category
  - Inline editing of blockchain, project, description, and FSL status
  - Delete/Undo per row
- **Refresh** — Fetch all balances in parallel with loading indicators
- **localStorage persistence** — All address data and ordering is saved locally in the browser

## File Structure

```
.
├── GGUSD Balance Monitor - Public version.html   # Main HTML page
├── public-script.js                               # All JavaScript logic (standalone)
├── public-styles.css                              # All CSS styles (standalone)
└── README-Public.md                               # This file
```

These files are fully independent from the original private version (`index.html`, `script.js`, `styles.css`).

## External Dependencies

- **[ethers.js v6.9.0](https://cdn.jsdelivr.net/npm/ethers@6.9.0/dist/ethers.umd.min.js)** — Loaded from CDN; used for Uniswap V4 PoolManager contract interactions
- **[Google Fonts: Inter](https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap)** — UI font

No build tools, bundlers, or package managers required.

## Setup

Open `GGUSD Balance Monitor - Public version.html` directly in a browser, or serve via a local web server:

```bash
# Python 3
python3 -m http.server 8000

# Node.js
npx http-server

# PHP
php -S localhost:8000
```

Then navigate to the file in your browser. Balances are fetched automatically on page load.

## Configuration

### RPC Endpoints

All RPC endpoints are configured in the `CONFIG` object at the top of `public-script.js`:

| Chain    | Provider | Key Location |
|----------|----------|--------------|
| Solana   | Helius   | `CONFIG.rpcApiKey` |
| BSC      | Alchemy  | `CONFIG.uniswapV4Pools.BSC.alchemyUrl` |
| Polygon  | Alchemy  | `CONFIG.uniswapV4Pools.Polygon.alchemyUrl` |

### Token Addresses

| Token | Chain   | Address |
|-------|---------|---------|
| GGUSD | Solana  | `GGUSDyBUPFg5RrgWwqEqhXoha85iYGs6cL57SyK4G2Y7` |
| GGUSD | BSC     | `0xFFFFFF9936BD58a008855b0812B44D2c8dffE2aA` |
| GGUSD | Polygon | `0xFFFFFF9936BD58a008855b0812B44D2c8dffE2aA` |

### Categories

Categories are defined in the `CATEGORY_CONFIG` array in `public-script.js`. Each category has a `name` and a `keys` array of lowercase addresses/pool IDs. To add or modify categories, edit this array directly.

### Password

The reveal password is stored in the `REVEAL_PASSWORD` constant at the top of `public-script.js`. Change it to any string you prefer.

## How Balance Fetching Works

| Chain   | Method |
|---------|--------|
| Solana  | `getTokenAccountsByOwner` RPC call to find SPL token accounts for the GGUSD mint |
| BSC     | ERC-20 `balanceOf(address)` via `eth_call` to the GGUSD token contract |
| Polygon | ERC-20 `balanceOf(address)` via `eth_call` to the GGUSD token contract |
| Uniswap V4 Pools | `getReserves(poolId, tokenAddress)` on the PoolManager contract via ethers.js |

### Contract-Aware Handling (EVM chains)

For addresses detected as smart contracts (`eth_getCode` returns bytecode):

1. **Step A** — Standard ERC-20 `balanceOf` (works if the contract holds tokens directly)
2. **Step B** — Custom contract read method (if `contractReadConfig` is set on the address entry)
3. **Step C** — Transfer event aggregation (scans recent `Transfer` events to compute net token inflow)
4. **Fallback** — Displays "N/A (contract)" with a tooltip if no approach yields a result

## Data Persistence

Address data is stored in the browser's `localStorage` under the key `ggusd_public_addresses`. This is separate from the private version's data. Clearing browser data or switching browsers will reset to the default address list.

## Browser Support

Requires a modern browser with support for:
- ES6+ (async/await, BigInt, template literals)
- Fetch API
- HTML5 Drag and Drop API
- CSS Grid / Flexbox
- localStorage
