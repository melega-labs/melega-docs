---
description: Honest risk disclosures for trading, providing liquidity, farming, staking and bridging on Melega DEX.
---

# MelegaSwap security & risks

{% hint style="danger" %}
DeFi carries real risk of loss. Melega DEX is non-custodial software; nothing on this site is financial advice. Only use funds you can afford to lose.
{% endhint %}

## Audits: what exists and what doesn't

According to [AUDITS.md](https://github.com/melega-labs/melega-contracts/blob/main/AUDITS.md):

| Scope | Auditor | Date | Report |
|---|---|---|---|
| MARCO (MELEGA) token, BNB Smart Chain | StaySafu | 18 Aug 2022 | [PDF](https://cdn.prod.website-files.com/62028f8eb0fc0a29c5f31a98/6300e0d101baa431b496b504_StaySafu%20Audit%20-%20Melega.docx.pdf) |

{% hint style="warning" %}
The StaySafu audit covers the **MARCO token only**. It does **not** cover the MelegaSwap V2 router and factory, farms, pools, the bridge or the AI Liquidity Builder. No dedicated public audit report for the Melega DEX deployments has been published. CertiK Skynet's monitoring profile for MELEGA is **not** an audit.
{% endhint %}

The router and factory are Uniswap V2-style contracts. Their source verification status per chain is listed in [Reference](reference.md#contract-addresses).

## Risks to understand

| Risk | What it means |
|---|---|
| **Smart contract risk** | Bugs or exploits in the DEX, farm, pool or bridge contracts, or in the tokens you trade, can cause a loss of funds. |
| **Impermanent loss** | When the price ratio of a pool's tokens changes, a liquidity position can be worth less than simply holding the tokens. Fees and rewards may not offset it. |
| **Price impact and slippage** | Small pools move a lot on large trades; volatile tokens can execute at a worse price within your slippage tolerance. |
| **Token risk** | Anyone can create a token and a pair. Tokens can have transfer taxes, blacklists, mint functions or no real liquidity. Listing is not an endorsement. |
| **Reward risk** | Farm and pool rewards can end, change or be worth less over time. Cards marked "Partial" or "—" have no verified APR or TVL. |
| **Bridge risk** | Cross-chain transfers depend on LayerZero messaging and on the contracts at both ends. Transfers can be delayed, and a wrong destination is not reversible. |
| **Beta features** | Features labelled **BETA**, such as the [AI Liquidity Builder](ai-liquidity-builder.md), may change and carry additional risk. The Liquidity Builder contracts have no published source verification or audit. |
| **Wrong MARCO contract** | Older MARCO deployments were test deployments and are legacy. Use only the [canonical MARCO contracts](reference.md#marco-token-contracts). |
| **Phishing** | Fake sites, fake tokens and fake support accounts target DEX users. |

## Wallet safety checklist

- Use only [melega.finance](https://www.melega.finance/), and bookmark it.
- Read every wallet prompt: network, token, amount, spender.
- Prefer **exact approvals** over unlimited ones, and revoke approvals you no longer need.
- Verify token addresses against [Contract addresses](../contracts.md) or official project channels.
- Never share your seed phrase or private key. No one from Melega will ever ask for it.
- Consider a hardware wallet for significant amounts.

## Report a vulnerability

Please follow the [Security policy](../security.md). Do not open public issues for vulnerabilities.
