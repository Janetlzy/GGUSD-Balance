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

---

# GGUSD 余额监控器 - 公开版

一个独立的网页应用，用于监控 GGUSD 代币在多条区块链（Polygon、BSC、Solana）上的余额，支持分类分组、实时余额查询和交互式管理功能。

## 功能特性

### 核心功能
- **多链余额追踪** — 实时获取 Polygon、BSC 和 Solana 上的 GGUSD 代币余额
- **Uniswap V4 池支持** — 直接从 Polygon 和 BSC 上的 Uniswap V4 PoolManager 合约查询 LP 储备量
- **总供应量显示** — 展示 Polygon 上 GGUSD 的总市场供应量
- **合约地址智能识别** — 通过 `eth_getCode` 检测智能合约地址，并尝试多种余额获取策略（ERC-20 balanceOf、自定义合约读取方法、Transfer 事件聚合）

### 分类分组
- 地址按可配置的类别分组：Active LP、GGBox Income、GGBox Distribution、Stepn Marathon、Withdrawn LP、GGUSD、Others
- 每个类别显示一行**汇总数据**，包含总余额和占总供应量的百分比
- 类别顺序和类别内地址顺序均可通过编辑弹窗自由调整

### 汇总行
- **"Amount belongs to FSL"** — 顶部汇总，显示所有标记为属于 FSL 的地址的总余额和百分比
- **类别小计** — 每个类别标题行显示该类别的余额总和及占总供应量的百分比
- **总计（Grand Total）** — 底部行显示所有地址的总余额和百分比

### 隐私与安全
- **钱包地址默认隐藏** — 显示为 `*********`，直到手动揭示
- **密码保护的地址显示** — 点击"Show Addresses"按钮并输入正确密码后，才会显示完整钱包地址
- **一键重新隐藏** — 点击"Hide Addresses"即可立即遮蔽地址（无需再次输入密码）

### 交互式管理
- **添加（Add）** — 通过弹窗表单添加新的钱包地址
- **编辑（Edit）** — 在编辑弹窗中管理所有地址：
  - 双层拖拽排序：可拖动整个类别调整顺序，也可在类别内拖动单个地址排序
  - 行内编辑区块链、项目名称、描述和 FSL 状态
  - 逐行删除 / 撤销
- **刷新（Refresh）** — 并行获取所有余额，带加载动画
- **本地存储（localStorage）** — 所有地址数据和排序保存在浏览器本地

## 文件结构

```
.
├── GGUSD Balance Monitor - Public version.html   # 主 HTML 页面
├── public-script.js                               # 所有 JavaScript 逻辑（独立文件）
├── public-styles.css                              # 所有 CSS 样式（独立文件）
└── README-Public.md                               # 本文件
```

以上文件与原始私有版本（`index.html`、`script.js`、`styles.css`）完全独立，互不影响。

## 外部依赖

- **[ethers.js v6.9.0](https://cdn.jsdelivr.net/npm/ethers@6.9.0/dist/ethers.umd.min.js)** — 通过 CDN 加载，用于 Uniswap V4 PoolManager 合约交互
- **[Google Fonts: Inter](https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap)** — UI 字体

无需任何构建工具、打包器或包管理器。

## 安装与运行

直接在浏览器中打开 `GGUSD Balance Monitor - Public version.html`，或通过本地 Web 服务器运行：

```bash
# Python 3
python3 -m http.server 8000

# Node.js
npx http-server

# PHP
php -S localhost:8000
```

然后在浏览器中访问该文件。页面加载时会自动获取所有余额。

## 配置说明

### RPC 节点

所有 RPC 节点在 `public-script.js` 顶部的 `CONFIG` 对象中配置：

| 链       | 提供商   | 配置位置 |
|----------|----------|----------|
| Solana   | Helius   | `CONFIG.rpcApiKey` |
| BSC      | Alchemy  | `CONFIG.uniswapV4Pools.BSC.alchemyUrl` |
| Polygon  | Alchemy  | `CONFIG.uniswapV4Pools.Polygon.alchemyUrl` |

### 代币合约地址

| 代币  | 链      | 地址 |
|-------|---------|------|
| GGUSD | Solana  | `GGUSDyBUPFg5RrgWwqEqhXoha85iYGs6cL57SyK4G2Y7` |
| GGUSD | BSC     | `0xFFFFFF9936BD58a008855b0812B44D2c8dffE2aA` |
| GGUSD | Polygon | `0xFFFFFF9936BD58a008855b0812B44D2c8dffE2aA` |

### 类别配置

类别定义在 `public-script.js` 的 `CATEGORY_CONFIG` 数组中。每个类别包含 `name`（名称）和 `keys`（小写地址/池 ID 数组）。如需添加或修改类别，请直接编辑该数组。

### 密码

地址揭示密码存储在 `public-script.js` 顶部的 `REVEAL_PASSWORD` 常量中。可随时更改为任意字符串。

## 余额获取原理

| 链              | 方法 |
|-----------------|------|
| Solana          | 通过 `getTokenAccountsByOwner` RPC 调用查找 GGUSD mint 对应的 SPL 代币账户 |
| BSC             | 通过 `eth_call` 调用 GGUSD 代币合约的 ERC-20 `balanceOf(address)` |
| Polygon         | 通过 `eth_call` 调用 GGUSD 代币合约的 ERC-20 `balanceOf(address)` |
| Uniswap V4 池  | 通过 ethers.js 调用 PoolManager 合约的 `getReserves(poolId, tokenAddress)` |

### 合约地址智能处理（EVM 链）

对于被检测为智能合约的地址（`eth_getCode` 返回字节码）：

1. **步骤 A** — 标准 ERC-20 `balanceOf`（适用于合约直接持有代币的情况）
2. **步骤 B** — 自定义合约读取方法（如果地址条目设置了 `contractReadConfig`）
3. **步骤 C** — Transfer 事件聚合（扫描近期 `Transfer` 事件，计算代币净流入）
4. **兜底处理** — 如果以上方法均无法获取余额，显示 "N/A (contract)" 并附带提示信息

## 数据持久化

地址数据存储在浏览器的 `localStorage` 中，键名为 `ggusd_public_addresses`。此数据与私有版本的数据相互独立。清除浏览器数据或更换浏览器会重置为默认地址列表。

## 浏览器支持

需要支持以下特性的现代浏览器：
- ES6+（async/await、BigInt、模板字符串）
- Fetch API
- HTML5 拖放 API
- CSS Grid / Flexbox
- localStorage
