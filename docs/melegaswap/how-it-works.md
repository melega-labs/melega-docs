---
description: AMM basics, liquidity, LP tokens, farms, pools and the MARCO bridge on Melega DEX.
---

# How MelegaSwap works

Melega DEX is an **automated market maker (AMM)**. Instead of an order book, trades execute against **liquidity pools** that hold two tokens. Prices move with the ratio of the two tokens in each pool.

```mermaid
flowchart LR
    LP[Liquidity provider] -->|deposits Token A + Token B| P[(Liquidity pool)]
    P -->|LP tokens| LP
    T[Trader] -->|swap Token A| R[Router]
    R --> P
    P -->|Token B| T
    LP -->|stakes LP tokens| F[Farm]
    F -->|MARCO rewards| LP
```

## Core concepts

| Concept | What it means |
|---|---|
| **Pair / pool** | A smart contract holding two tokens, for example BNB / MARCO |
| **Router** | The contract that routes your swap or liquidity action to the right pool |
| **Factory** | The contract that creates pairs |
| **LP tokens** | Tokens that represent your share of a pool. You receive them when you add liquidity and return them when you remove it |
| **Slippage tolerance** | The maximum price movement you accept between quote and execution. The default shown in the app is 0.50% |
| **Minimum received** | The least you'll get after slippage. If the market moves further, the transaction reverts |
| **Price impact** | How much your trade itself moves the pool price. Large trades in small pools have high impact |
| **Transaction deadline** | How long a liquidity transaction remains valid. The default shown is 20 minutes |

## Swaps

You choose an input and an output token. The swap screen shows the **available routes** (for example *MelegaSwap V2*), the expected output, minimum received, price impact and estimated gas. You confirm in your wallet; the router executes against the pool.

{% hint style="info" %}
The swap screen also shows a **protocol fee** preview, calculated as 25% of the estimated gas and marked "preview only · Not collected".
{% endhint %}

{% hint style="warning" %}
**Ask the team:** What is the liquidity-provider trading fee per swap on MelegaSwap V2 pairs, and is there any protocol fee that is actually collected?
{% endhint %}

## Liquidity

Liquidity providers deposit two tokens in the pool ratio and receive LP tokens. They earn a share of the trading fees for as long as they stay in the pool. Removing liquidity returns both tokens. You can choose to receive the native asset in wrapped form (**Receive as Wrapped Native**).

**AI Liquidity Builder (beta)** runs a liquidity program in five steps: select a pair, deposit a reserve, choose a strategy (*Conservative*, *Balanced*, *AI Optimized* or *Aggressive*), choose a frequency, and start.

{% hint style="warning" %}
**Ask the team:** How does the AI Liquidity Builder decide its actions, who holds the deposited reserve, and can it be stopped and withdrawn at any time?
{% endhint %}

## Farms

Farms let you **stake LP tokens to earn MARCO**. Each farm card shows the pair, APR, TVL, multiplier, participants, duration and rewards per day when those values can be measured. Examples listed on the Farms page include MARCO / WBNB LP and MARCO / BUSD LP.

## Pools

Pools let you **stake MARCO and earn a partner token** (shown as *MARCO → TOKEN*). Each pool card shows APR, TVL, remaining rewards, participants and emission when available.

## MARCO Bridge

The bridge moves **MELEGA (MARCO)** across certified networks: BNB Smart Chain, Base, Solana, Robinhood Chain, Polygon and Arc. It uses **LayerZero** messaging, and every transfer is tracked in five stages:

```mermaid
flowchart LR
    S1[Transaction submitted] --> S2[Source confirmed] --> S3[Cross-chain verification] --> S4[Destination execution] --> S5[MARCO delivered]
```

The **Advanced details** panel shows the source transaction, the transfer GUID, the destination transaction and the canonical MARCO address for each route.

## Data honesty

Melega DEX shows "—", "Partial", "Data syncing" or "Coming soon" when a metric (TVL, APR, volume, history) cannot be verified, instead of estimating it. The **DEX Intelligence** console at [/info](https://www.melega.finance/info) is marked *Coming soon* until indexed data is available.
