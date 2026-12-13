---
description: Melega DEX (MelegaSwap) — discover, trade and earn in one multichain decentralized exchange.
---

# MelegaSwap overview

**Melega DEX**, built on **MelegaSwap V2**, is the decentralized exchange of the Melega ecosystem: *Discover. Trade. Earn. All in One DEX.* It brings swaps, liquidity, farms, pools and the MARCO bridge together in one interface.

- **App:** [melega.finance](https://www.melega.finance/)
- **Open-source frontend:** [meleganza/MelegaSwapV2](https://github.com/meleganza/MelegaSwapV2)
- **Contracts:** [Contract addresses](../contracts.md) · **SDK:** [@melega-labs/sdk](../sdk.md)

{% hint style="info" %}
📸 **Screenshot:** melega.finance homepage hero ("Discover. Trade. Earn. All in One DEX.") with the swap widget
{% endhint %}

## The problem

On-chain traders and token projects often need several tools: one to swap, another to provide liquidity, another to farm or stake, and yet another to move tokens between chains. That fragmentation adds friction, cost and risk.

## The solution

Melega DEX puts the core DeFi flows in one place:

- **Swap** through the best available route, with slippage, minimum received, price impact and estimated gas shown before you confirm.
- **Liquidity:** add and remove liquidity and manage positions across networks.
- **AI Liquidity Builder:** release in progress. See [AI Liquidity Builder](ai-liquidity-builder.md).
- **Farms:** stake LP tokens to earn MARCO rewards.
- **Pools:** stake MARCO to earn partner-token rewards.
- **MARCO Bridge:** move MARCO across supported networks with tracked delivery.

## Who it is for

- **Traders** who want to swap tokens listed on Melega DEX, including featured markets.
- **Liquidity providers** who want to earn trading fees and farm rewards.
- **MARCO holders** who want to stake, farm or bridge MARCO.
- **Token projects** that want a listed market and liquidity for their community.

## What makes it different

| | Melega DEX |
|---|---|
| **All-in-one** | Swap, liquidity, farms, pools and bridge in one interface |
| **Multichain** | Liquidity positions across BNB Smart Chain, Base, Polygon, Ethereum, Arbitrum and Avalanche; bridge routes for MARCO |
| **Honest data** | Metrics that cannot be verified are shown as unavailable ("—", "Partial", "Data syncing") rather than estimated |
| **Non-custodial** | You confirm every transaction in your own wallet |
| **Open source** | The frontend is public on GitHub, and the contract addresses are published with their verification status |

## Key facts

- **Contracts:** Uniswap V2-style router and factory contracts (`DEXRouter` / `DEXFactory`), deployed on BNB Smart Chain, Base, Polygon, Ethereum, Arbitrum One and Avalanche C-Chain. See [Reference](reference.md).
- **Swap fee:** 0.25% of the input amount per swap, accruing to liquidity providers. See [Fees](reference.md#fees).
- **Ecosystem token:** MARCO (MELEGA). Farms reward MARCO, and pools let you stake MARCO. See the [canonical MARCO contracts](reference.md#marco-token-contracts).
- **Audits:** no dedicated public audit of the MelegaSwap router and factory has been published. See [Security & risks](security-and-risks.md).

{% hint style="success" %}
**Next:** read [How it works](how-it-works.md), then follow the [User guide](user-guide.md).
{% endhint %}
