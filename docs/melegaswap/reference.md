---
description: Supported networks, contract addresses with verification status, fees and links for MelegaSwap.
---

# MelegaSwap reference

## Supported networks

| Network | Chain ID | Native asset | DEX contracts | MARCO bridge |
|---|---|---|---|---|
| BNB Smart Chain | 56 | BNB | Yes | Yes |
| Base | 8453 | ETH | Yes | Yes |
| Polygon | 137 | POL | Yes | Yes |
| Ethereum | 1 | ETH | Yes | – |
| Arbitrum One | 42161 | ETH | Yes | – |
| Avalanche C-Chain | 43114 | AVAX | Yes | – |
| Solana | – | SOL | – | Yes |
| Robinhood Chain | 4663 | ETH | – | Yes |
| Arc | 5042 | USDC | – | Yes |

## Contract addresses

Source: [melega-contracts](https://github.com/melega-labs/melega-contracts) ([addresses.json](https://github.com/melega-labs/melega-contracts/blob/main/addresses.json), [VERIFICATION.md](https://github.com/melega-labs/melega-contracts/blob/main/VERIFICATION.md)), last checked **13 December 2026**.

**Status legend:** ✅ explorer-verified · 🟦 Sourcify-verified (explorer page not readable by the automated check) · 🔎 on-chain confirmed (source not verified)

{% tabs %}
{% tab title="BNB Smart Chain" %}
| Contract | Address | Status |
|---|---|---|
| MelegaSwap V2 Router | [`0xc25033218D181b27D4a2944Fbb04FC055da4EAB3`](https://bscscan.com/address/0xc25033218D181b27D4a2944Fbb04FC055da4EAB3) | 🟦 |
| MelegaSwap V2 Factory | [`0xb7E5848e1d0CB457f2026670fCb9BbdB7e9E039C`](https://bscscan.com/address/0xb7E5848e1d0CB457f2026670fCb9BbdB7e9E039C) | 🟦 |
| Create Token Factory v1 | [`0x6DbB5d7162842dA94ef9172AedC8D148d203d311`](https://bscscan.com/address/0x6DbB5d7162842dA94ef9172AedC8D148d203d311) | 🔎 |
| Liquidity Building Factory | [`0xB9f3e3020141157C215902acC1fDF65e49bE4e82`](https://bscscan.com/address/0xB9f3e3020141157C215902acC1fDF65e49bE4e82) | 🔎 |
{% endtab %}

{% tab title="Base" %}
| Contract | Address | Status |
|---|---|---|
| MelegaSwap V2 Router | [`0x1B30D21354a082EeBC66c4C5E56320759f7994e5`](https://basescan.org/address/0x1B30D21354a082EeBC66c4C5E56320759f7994e5) | ✅ |
| MelegaSwap V2 Factory | [`0x78fA7Fa39CF6544DD9768A75d8Ad8C45854aE530`](https://basescan.org/address/0x78fA7Fa39CF6544DD9768A75d8Ad8C45854aE530) | ✅ |
{% endtab %}

{% tab title="Polygon" %}
| Contract | Address | Status |
|---|---|---|
| MelegaSwap V2 Router | [`0x64935e2A3d8F3840445fB2DdF37FBBfc3b292EFe`](https://polygonscan.com/address/0x64935e2A3d8F3840445fB2DdF37FBBfc3b292EFe) | ✅ |
| MelegaSwap V2 Factory | [`0x2541DBEa199a22501D75EA141627776Bd4EefC80`](https://polygonscan.com/address/0x2541DBEa199a22501D75EA141627776Bd4EefC80) | ✅ |
{% endtab %}

{% tab title="Ethereum" %}
| Contract | Address | Status |
|---|---|---|
| MelegaSwap V2 Router | [`0xFF8EBf8edf1C533A02d066f852788773BdCD631C`](https://etherscan.io/address/0xFF8EBf8edf1C533A02d066f852788773BdCD631C) | ✅ |
| MelegaSwap V2 Factory | [`0x149EE9245E5eD52a89Ea777d19AD3A5D87873680`](https://etherscan.io/address/0x149EE9245E5eD52a89Ea777d19AD3A5D87873680) | ✅ |
{% endtab %}

{% tab title="Arbitrum One" %}
| Contract | Address | Status |
|---|---|---|
| MelegaSwap V2 Router | [`0x149ee9245e5ed52a89ea777d19ad3a5d87873680`](https://arbiscan.io/address/0x149ee9245e5ed52a89ea777d19ad3a5d87873680) | 🟦 |
| MelegaSwap V2 Factory | [`0x816ddf4e751dfe6a5e65837f721c5fd971108ede`](https://arbiscan.io/address/0x816ddf4e751dfe6a5e65837f721c5fd971108ede) | 🟦 |
{% endtab %}

{% tab title="Avalanche" %}
| Contract | Address | Status |
|---|---|---|
| MelegaSwap V2 Router | [`0x5A38b0B75C2E199fD8098710594115A35ABb6c7F`](https://snowtrace.io/address/0x5A38b0B75C2E199fD8098710594115A35ABb6c7F) | 🔎 |
| MelegaSwap V2 Factory | [`0xFF8EBf8edf1C533A02d066f852788773BdCD631C`](https://snowtrace.io/address/0xFF8EBf8edf1C533A02d066f852788773BdCD631C) | ✅ |
{% endtab %}
{% endtabs %}

## MARCO token contracts

The definitive MARCO contracts are the ones listed on **[marco.melega.ai](https://marco.melega.ai/token)**, **[CoinMarketCap](https://coinmarketcap.com/currencies/melega/)** and **[CoinGecko](https://www.coingecko.com/en/coins/melega)**. They match the MARCO addresses shown in the bridge's **Advanced details**.

| Network | Canonical MARCO | Sources |
|---|---|---|
| BNB Smart Chain | [`0x963556de0eb8138E97A85F0A86eE0acD159D210b`](https://bscscan.com/token/0x963556de0eb8138E97A85F0A86eE0acD159D210b) | marco.melega.ai · CoinMarketCap · CoinGecko |
| Solana | [`6SWgjmuTyPAcYYU77Mzf1gE6QA7ZcZsbsfiThz2cW1VF`](https://solscan.io/token/6SWgjmuTyPAcYYU77Mzf1gE6QA7ZcZsbsfiThz2cW1VF) | marco.melega.ai · CoinMarketCap · CoinGecko |
| Polygon | [`0xF31A621A0e75d90fdA320EeE52956D718Fa34615`](https://polygonscan.com/token/0xF31A621A0e75d90fdA320EeE52956D718Fa34615) | marco.melega.ai · CoinMarketCap · CoinGecko |
| Robinhood Chain | [`0x803925DacEcCc32343cdac0C731dB07a1A384bFB`](https://robinhoodchain.blockscout.com/token/0x803925DacEcCc32343cdac0C731dB07a1A384bFB) | marco.melega.ai · CoinMarketCap · CoinGecko |
| Arc | [`0x30Eb6f2878f60Ba0eD6418BFE7CAdCd0F475A265`](https://arc-scan.org/token/0x30Eb6f2878f60Ba0eD6418BFE7CAdCd0F475A265) | marco.melega.ai · CoinMarketCap · CoinGecko |
| Base | [`0xa2c8b941542AE0599774D1661CB7B773BC0e79C7`](https://basescan.org/token/0xa2c8b941542AE0599774D1661CB7B773BC0e79C7) | **Official, pending a correct listing** on CoinMarketCap and CoinGecko (listed on marco.melega.ai) |

{% hint style="info" %}
**Base:** `0xa2c8…79C7` is the **official** MARCO contract on Base and is **pending a correct listing** on CoinMarketCap and CoinGecko. It is not a legacy contract.
{% endhint %}

{% hint style="danger" %}
**Legacy contracts.** Earlier MARCO deployments were **test deployments** and are now **legacy**. Do **not** use them as MARCO: Base `0x56e4…d8d7`, Polygon `0xD3e2…8AC2`, the Solana OFT mint `AtiJdv…nm2V`, and the LayerZero OFT / adapter `0xC92B…399E`. The full list, with statuses, is in [melega-contracts](https://github.com/melega-labs/melega-contracts).
{% endhint %}

{% hint style="info" %}
Always verify an address yourself on the block explorer before interacting. This list is informational and not financial advice.
{% endhint %}

## Fees

Only what is confirmed from verified source code, on-chain reads and the open-source frontend is listed here.

### Swap fee (liquidity providers)

- **0.25% of the input amount on every swap.** In the verified source of the MelegaSwap V2 pair (BNB Smart Chain factory, via [Sourcify](https://sourcify.dev)), the pair's constant-product check uses `amountIn × 25 / 10,000`, and the router quotes with `9,975 / 10,000`. The fee stays in the pool and accrues to liquidity providers.
- **Protocol share:** each factory has a `feeTo` switch. We read it on-chain on 13 December 2026: it is **not set** on BNB Smart Chain, Base, Ethereum, Arbitrum and Avalanche, so liquidity providers receive the whole 0.25% there. On **Polygon** it **is set**: the pair code then mints LP tokens to `feeTo` worth 8/25 of the fee growth, which is up to 0.08% of swap volume, leaving about 0.17% for liquidity providers. The fee setter can change `feeTo`.

### Other fees

| Item | What is confirmed | Source |
|---|---|---|
| Smart-router fee | Defined as 25% of the estimated DEX gas fee. The live site shows it as "preview only · Not collected" | Open-source frontend fee schedule · melega.finance swap page |
| Create token | 0.10 BNB | Fee schedule in the open-source frontend |
| Create pool | Free when the staking token is MARCO, otherwise 0.25 BNB | Fee schedule in the open-source frontend |
| Bridge fees | Shown in the bridge quote before you confirm | melega.finance bridge page |
| Network gas | Paid in the chain's native asset | |

{% hint style="info" %}
The fee schedule is the configuration published in the open-source frontend ([meleganza/MelegaSwapV2](https://github.com/meleganza/MelegaSwapV2)). Always check the amounts shown in the app before you confirm a transaction. Farm creation and promotion packages are not listed here.
{% endhint %}

## Developer resources

- [@melega-labs/sdk](../sdk.md): chain configs, addresses and minimal ABIs for MelegaSwap V2
- [melega-contracts](https://github.com/melega-labs/melega-contracts): machine-readable `addresses.json`, with canonical and legacy MARCO deployments
- [meleganza/MelegaSwapV2](https://github.com/meleganza/MelegaSwapV2): open-source frontend, derived from the open-source PancakeSwap frontend

## Links

| | |
|---|---|
| DEX | [melega.finance](https://www.melega.finance/) |
| Swap | [melega.finance/swap](https://www.melega.finance/swap) |
| Liquidity | [melega.finance/liquidity](https://www.melega.finance/liquidity) |
| Farms | [melega.finance/farms](https://www.melega.finance/farms) |
| Pools | [melega.finance/pools](https://www.melega.finance/pools) |
| MARCO Bridge | [melega.finance/bridge](https://www.melega.finance/bridge) |
| AI Liquidity Builder (release in progress) | [AI Liquidity Builder](ai-liquidity-builder.md) |
| Audits | [AUDITS.md](https://github.com/melega-labs/melega-contracts/blob/main/AUDITS.md) |
