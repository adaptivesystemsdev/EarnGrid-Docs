```
╔══════════════════════════════════════════════════════════════════════════════╗
║                                                                              ║
║   ______                  _____      _     _                                 ║
║   |  ____|                / ____|    (_)   | |                               ║
║   | |__   __ _ _ __ _ __ | |  __ _ __ _  __| |                               ║
║   |  __| / _` | '__| '_ \| | |_ | '__| |/ _` |                               ║
║   | |___| (_| | |  | | | | |__| | |  | | (_| |                               ║
║   |______\__,_|_|  |_| |_|\_____|_|  |_|\__,_|                               ║
║                                                                              ║
║            ⚡ Autonomous USDC Yield Vault — Outperform the banks             ║
║                                                                              ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

<div align="center">

![Live APY](https://img.shields.io/endpoint?url=https%3A%2F%2Fearngrid.site%2Fapi%2Fbadges%2Fapy)
![TVL](https://img.shields.io/endpoint?url=https%3A%2F%2Fearngrid.site%2Fapi%2Fbadges%2Ftvl)
[![Base Mainnet](https://img.shields.io/badge/Base_Mainnet-0052FF?style=flat-square&logo=base&logoColor=white)](https://basescan.org/address/0xd3f4b7044ee61F38541668d5FBcdCbd6cb90D745)
[![v3.0.0](https://img.shields.io/badge/vault-v3.0.0-5eead4?style=flat-square)](https://github.com/adaptivesystemsdev/EarnGrid-Docs/releases)
[![Sourcify](https://img.shields.io/badge/Sourcify_exact_match-2ea44f?style=flat-square)](https://sourcify.dev/server/v2/contract/8453/0xd3f4b7044ee61F38541668d5FBcdCbd6cb90D745)

**Deposit USDC. The bot does the rest. Withdraw anytime.**

[🌐 earngrid.site](https://earngrid.site) · [❤️ Status](https://earngrid.site/status) · [🛟 Emergency Withdrawal](https://adaptivesystemsdev.github.io/EarnGrid-Emergency/) · [📊 DeFiLlama](https://defillama.com/protocol/earngrid) · [💬 Telegram](https://t.me/EarnGridSite)

</div>

> The APY and TVL badges above are **live**, served by the production indexer from onchain
> state. Realized APY needs 7 days of history, so a fresh vault shows `n/a` until then.

---

## 🎯 What is EarnGrid?

EarnGrid is a **permissionless ERC-4626 yield vault** on Base that rotates USDC across
**MetaMorpho lending strategies** to capture the best risk-adjusted APY.

- 💰 **Deposit USDC** → receive `bvUSDC` shares → earn from Morpho Blue lending markets
- 🔄 **Swap & Earn**: deposit ETH or any Aerodrome-routable token: swap → USDC → vault, one transaction
- 🤝 **P2P**: escrowed USDC trades against any fiat rail; the escrow fee is deposited into the vault
- 🤖 **Autonomous**: a keeper bot rebalances on drift and guards capital around the clock
- 🛡️ **Safety-first**: timelocked governance, tier caps, a TVL cap, slippage floors enforced onchain
- 📊 **Live onchain data**: every number on the site is read from the chain, never mocked

---

## 🏗️ How it works

```
                    ┌──────────────────────────────────────────────┐
                    │                   EARNGRID                   │
                    │                                              │
  ETH / any token ─►│  SwapAndEarn ── Aerodrome ──► USDC           │
                    │  (0.30% spread)               │              │
                    │                               ▼              │
  USDC ────────────►│          BlendedVault v3 (ERC-4626)          │
                    │             │    ▲         ▲                 │
                    │     deposit │    │ bvUSDC  │ 3% escrow fee   │
                    │             ▼    │         │                 │
                    │   ┌────────────┐ │   ┌───────────┐           │
                    │   │  Keeper    │ │   │ EscrowGrid│ ◄── P2P   │
                    │   │ allocator  │ │   │  (USDC)   │           │
                    │   └─────┬──────┘ │   └───────────┘           │
                    │         │ rebalance                          │
                    │         ▼                                    │
                    │   MetaMorpho vaults (5 strategies, 3 tiers)  │
                    └──────────────────────────────────────────────┘
```

**The vault** (`BlendedVault` v3.0.0, Solidity 0.8.33, Sourcify `exact_match`) holds the USDC
and issues 12-decimal `bvUSDC` shares (asset 6 + 6 virtual offset: an inflation-attack
defense). Every deposit is pushed into the strategy queue **in the same transaction**, so money
never waits for the bot. v3 values only what it tracks: tokens sent straight to the contract
cannot move the share price or the fee.

**The keeper** (TypeScript allocator) runs every 2 hours:

1. Pulls live APYs for every registered strategy from the Morpho Blue API
2. Ranks them by **risk-adjusted** yield: a per-tier haircut, so raw APY alone cannot pile into
   the riskiest tier
3. Moves money only when a challenger beats the incumbent by **≥ 0.80 pp APY** and the drift is
   **≥ 0.50 % of TVL**, so every move pays for itself
4. Grows any one strategy by at most **5 % of TVL per run**
5. A **strategy guard** freezes a strategy that trips an anomaly rule (deposits closed, no borrow
   demand, extreme APY spike). It blocks new capital, never forces a withdrawal, and lifts
   itself once the data normalises

The keeper key can only rebalance and pause; it cannot change parameters, move funds out or
unpause. That stays with the admin, behind the timelock.

---

## 📡 Live deployment: v3.0.0 (Base mainnet, chainId 8453)

| | |
|---|---|
| **BlendedVault** | [`0xd3f4b7044ee61F38541668d5FBcdCbd6cb90D745`](https://basescan.org/address/0xd3f4b7044ee61F38541668d5FBcdCbd6cb90D745) |
| **SwapAndEarn** | [`0x604133B76c85dDcd1C50936F60c913C7332A7CaF`](https://basescan.org/address/0x604133B76c85dDcd1C50936F60c913C7332A7CaF) |
| **EscrowGrid** (P2P) | [`0x73A32eEDd2E7274B077054e7fDdF82E37f0f8f18`](https://basescan.org/address/0x73A32eEDd2E7274B077054e7fDdF82E37f0f8f18) |
| **Asset** | [USDC](https://basescan.org/address/0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913) (6 decimals) |
| **Share token** | bvUSDC (12 decimals) |
| **Performance fee** | 4 % of profit above the high-water mark, never on principal. No management fee. Settled on every deposit and withdrawal, so it is the same whether you stay a day or a year |
| **Referrals** | 20 % of the fee a referred depositor pays goes to their referrer |
| **Swap spread** | 0.30 % (hard cap 1 %, not governable) |
| **P2P escrow fee** | 3 %, deposited into the vault on release |
| **TVL cap** | 1,000,000 USDC (raised from 1,000 on 2026-12-20). Raising it is timelocked; withdrawals are never capped |
| **Governance** | One admin behind a timelock, plus a keeper limited to rebalance and pause |
| **Verification** | Sourcify `exact_match` on creation *and* runtime, all three contracts |

Fee rates are read live from the contracts by the site; it never prints a hardcoded number.

**Yield sources**: all lending goes through MetaMorpho vaults on Morpho Blue:

| Strategy | Tier | Tier ceiling |
|---|---|---|
| [Gauntlet USDC Prime](https://basescan.org/address/0xeE8F4eC5672F09119b96Ab6fB59C27E1b7e44b61) | 0 | 80 % |
| [Steakhouse Prime USDC](https://basescan.org/address/0xBEEFE94c8aD530842bfE7d8B397938fFc1cb83b2) | 0 | 80 % |
| [Moonwell Flagship USDC](https://basescan.org/address/0xc1256Ae5FF1cf2719D4937adb3bbCCab2E00A2Ca) | 1 | 50 % |
| [Steakhouse High Yield USDC v1.1](https://basescan.org/address/0xBEEFA7B88064FeEF0cEe02AAeBBd95D30df3878F) | 1 | 50 % |
| [Gauntlet USDC Frontier](https://basescan.org/address/0x236919F11ff9eA9550A4287696C2FC9e18E6e890) | 2 | 20 % |

Tier ceilings cap the share of TVL each tier can hold; lowering one applies immediately,
raising one is timelocked.

### Earlier vaults

The **v2** vault (`0xbDacA8B7…20D3`) has been **permanently paused** since 2026-10-25. It was
not exploited. Its remaining position belongs to an outside wallet that was compromised by an
EIP-7702 drainer *after* it deposited; the operator's own funds were withdrawn before the pause.
Earlier v1 vaults were migrated and are empty. Nothing here points at them.

---

## 🔍 Trust & transparency

- **[Status](https://earngrid.site/status)**: live service health, indexer lag, onchain state.
  Measured, never mocked.
- **[Emergency Withdrawal](https://adaptivesystemsdev.github.io/EarnGrid-Emergency/)**: you never
  need the website to exit. A single self-contained page (also at
  [earngrid.site/emergency.html](https://earngrid.site/emergency.html)) redeems your whole
  position with your wallet and a public RPC; save it and it works from disk. Or skip the browser:
  `redeem` with `cast` or on BaseScan, as shown in the
  [emergency repo](https://github.com/adaptivesystemsdev/EarnGrid-Emergency#no-browser-use-cast).
- **[Releases](https://github.com/adaptivesystemsdev/EarnGrid-Docs/releases)**: the public
  changelog, one release per version.
- **[DeFiLlama](https://defillama.com/protocol/earngrid)**: independent TVL tracking.
- **Onchain first**: every contract is Sourcify-verified, and strategies, caps and parameters
  are readable on BaseScan.
- **Audit**: the v3 audit report will be published here. The earlier report covered the
  retired v2 contracts and has been withdrawn.

---

## 🧩 Also on Base, by the same builder

- **[Unveil](https://unveilmarket.xyz)**: sell anything digital with a link (a URL, a key, a file or Telegram access) and get
  paid in USDC, EURC or ETH. The seller is paid inside the buyer's transaction; optional onchain escrow.
  Contracts: [`UnveilMarket`](https://basescan.org/address/0xE4c9b580e474eA2bcDEbc5207A58D40088B7dBA8#code) ·
  [`UnveilEscrow`](https://basescan.org/address/0x1694E9E99e8Fa762918Ad20884D0CE173a4BfAA5#code)
- **[EarnGrid emergency exit](https://adaptivesystemsdev.github.io/EarnGrid-Emergency/)**: withdraw with only a wallet and a public RPC.

---

## 🗂️ Why this repo has no code

The EarnGrid source code lives in a **private** repository. This public repo is the
documentation, transparency and links hub: everything a user, auditor or grant reviewer
needs to evaluate the project without exposing the codebase.

**Want to contribute, audit or integrate?** Open an issue here or reach out on
[Telegram](https://t.me/EarnGridSite).

---

<div align="center">

**Outperform the banks.** ⚡

[earngrid.site](https://earngrid.site) · [DeFiLlama](https://defillama.com/protocol/earngrid) · [Telegram](https://t.me/EarnGridSite)

</div>
