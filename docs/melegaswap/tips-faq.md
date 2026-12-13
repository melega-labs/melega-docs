---
description: Practical tips and answers to common Melega DEX questions.
---

# MelegaSwap tips & FAQ

## Tips

- **Mind the price impact.** In small pools, split large trades or accept a higher impact knowingly.
- **Keep slippage tight.** 0.5% is the default; raise it only for volatile or taxed tokens, and understand the trade-off.
- **Revoke approvals you no longer need** with a reputable approval-management tool.
- **Verify token contracts** before trading. Anyone can create a token with a familiar name; check the address on [Contract addresses](../contracts.md) or the project's official channels.
- **Check "Partial" labels** on farms and pools before staking.
- **Keep some native gas** (BNB, ETH, POL or AVAX) on the network you use.

## FAQ

<details>
<summary>Is Melega DEX custodial?</summary>

No. You trade from your own wallet and confirm every transaction yourself.
</details>

<details>
<summary>Why did my swap fail?</summary>

Common causes are price movement beyond your slippage tolerance, insufficient native gas, a missing token approval, or a token with transfer taxes. Check the minimum received and your slippage, then try again.
</details>

<details>
<summary>Why do some metrics show "—" or "Partial"?</summary>

Melega DEX shows values only when they can be verified from indexed data. Missing or partial data is labelled rather than estimated.
</details>

<details>
<summary>What do I earn as a liquidity provider?</summary>

A share of the swap fee, plus MARCO rewards if you stake your LP tokens in an eligible farm. The swap fee is **0.25% of the input amount per swap**; see [Fees](reference.md#fees).
</details>

<details>
<summary>Which MARCO contract is the real one?</summary>

The contracts listed on marco.melega.ai, CoinMarketCap and CoinGecko. Earlier deployments were test deployments and are legacy. See the [canonical MARCO contracts](reference.md#marco-token-contracts).
</details>

<details>
<summary>What is the status of the AI Liquidity Builder?</summary>

Release in progress. The earlier version is not being offered while it is redeveloped. See [AI Liquidity Builder](ai-liquidity-builder.md).
</details>

<details>
<summary>What is impermanent loss?</summary>

When the price ratio of the two tokens in a pool changes, the value of your position can end up lower than if you had simply held the tokens. See [Security & risks](security-and-risks.md).
</details>

<details>
<summary>Which networks are supported?</summary>

Liquidity positions are shown for BNB Smart Chain, Base, Polygon, Ethereum, Arbitrum and Avalanche. The MARCO bridge supports BNB Smart Chain, Base, Solana, Robinhood Chain, Polygon and Arc. See [Reference](reference.md).
</details>

<details>
<summary>Where can I check the official contract addresses?</summary>

On [Contract addresses](../contracts.md), maintained in [melega-labs/melega-contracts](https://github.com/melega-labs/melega-contracts) with a verification status for every entry.
</details>
