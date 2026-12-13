---
description: Step-by-step guides to connect, swap, add and remove liquidity, farm, stake in pools and bridge MARCO.
---

# MelegaSwap user guide

{% hint style="info" %}
Melega DEX is non-custodial: **you confirm every transaction in your wallet.** Always check the network, the token and the amounts before signing.
{% endhint %}

## 1. Connect your wallet

{% stepper %}
{% step %}
### Open the DEX
Go to [melega.finance](https://www.melega.finance/). Check the address bar before connecting.
{% endstep %}

{% step %}
### Connect Wallet
Click **Connect Wallet** and approve the request in your wallet.
{% endstep %}

{% step %}
### Select the network
Switch your wallet to the network you want to use, for example BNB Smart Chain.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
📸 **Screenshot:** Connect Wallet dialog on melega.finance
{% endhint %}

{% hint style="warning" %}
**Ask the team:** Which wallets are supported in the Connect Wallet dialog?
{% endhint %}

## 2. Swap tokens

{% stepper %}
{% step %}
### Open Swap
Go to [Swap](https://www.melega.finance/swap).
{% endstep %}

{% step %}
### Choose the tokens and amount
Select the token you pay with, the token you receive, and the amount.
{% endstep %}

{% step %}
### Check the quote
Review **expected output**, **minimum received**, **price impact**, **estimated gas** and the **available routes**. Adjust the slippage tolerance if needed (default 0.5%).
{% endstep %}

{% step %}
### Approve and swap
The first time you sell a token, your wallet may ask you to **approve** it. Then confirm the swap in your wallet.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
📸 **Screenshot:** Swap screen with a filled quote: minimum received, price impact, estimated gas and routes
{% endhint %}

## 3. Add liquidity

{% stepper %}
{% step %}
### Open Liquidity
Go to [Liquidity](https://www.melega.finance/liquidity) and open **Add / Remove Liquidity**.
{% endstep %}

{% step %}
### Choose the pair and amounts
Select **Token A** and **Token B** and enter an amount. The pool ratio is shown, for example 50% BNB · 50% MARCO.
{% endstep %}

{% step %}
### Preview your position
Check **Estimated LP received**, **Pool share** and the **Position Preview**.
{% endstep %}

{% step %}
### Approve and supply
Approve each token if asked, then confirm the deposit in your wallet. Your position appears under **My Positions**.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
📸 **Screenshot:** Add liquidity form with the pool ratio and the Position Preview
{% endhint %}

## 4. Remove liquidity

1. In **Liquidity → Remove Liquidity**, select your position.
2. Choose how much to withdraw: **25%**, **50%**, **75%**, **MAX** or a custom percentage.
3. Check **Expected receive** and **Minimum received**. Optionally pick **Receive as Wrapped Native**, and adjust slippage and the deadline (defaults 0.50% and 20 minutes).
4. Confirm. The withdrawal review opens; sign it in your wallet.

{% hint style="info" %}
📸 **Screenshot:** Remove Liquidity panel with the percentage buttons and Expected receive
{% endhint %}

## 5. Farms and pools

{% tabs %}
{% tab title="Farms (stake LP, earn MARCO)" %}
1. Add liquidity to the pair of the farm you want, for example MARCO / WBNB, to receive LP tokens.
2. Go to [Farms](https://www.melega.finance/farms) and find the farm.
3. Click **Connect Wallet** if needed, then stake your LP tokens and confirm.
4. Harvest your MARCO rewards or unstake from the same card.
{% endtab %}

{% tab title="Pools (stake MARCO, earn tokens)" %}
1. Make sure you hold MARCO on the right network.
2. Go to [Pools](https://www.melega.finance/pools) and pick a pool, for example *MARCO → AARON*.
3. Stake MARCO and confirm in your wallet.
4. Claim rewards or unstake from the pool card. Check **Remaining** rewards before staking.
{% endtab %}
{% endtabs %}

{% hint style="warning" %}
Cards marked **Partial** or showing "—" for APR or TVL do not have verified metrics. Do not rely on a reward rate that is not shown.
{% endhint %}

{% hint style="info" %}
📸 **Screenshot:** Farms page with a farm card (APR, TVL, Multiplier, Participants)
{% endhint %}

{% hint style="info" %}
📸 **Screenshot:** Pools page with a pool card (MARCO → token)
{% endhint %}

## 6. Bridge MARCO

{% stepper %}
{% step %}
### Open the bridge
Go to [MARCO Bridge](https://www.melega.finance/bridge).
{% endstep %}

{% step %}
### Choose the route
Select the source and destination networks among BNB Smart Chain, Base, Solana, Robinhood Chain, Polygon and Arc.
{% endstep %}

{% step %}
### Wallets and amount
Connect the **source wallet**, enter the **destination wallet** and the MARCO amount. Review **You receive**, **Fees** and the quote state.
{% endstep %}

{% step %}
### Submit and track
Confirm in your wallet, then follow the five delivery stages until **MARCO delivered**. Keep the transfer GUID from **Advanced details** for support.
{% endstep %}

{% step %}
### Verify the token address
The **Advanced details** panel lists the canonical MARCO address for each network. Compare it with the [canonical MARCO contracts](reference.md#marco-token-contracts) before you add MARCO to your wallet. Older test deployments are legacy and must not be used.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
📸 **Screenshot:** MARCO Bridge form with the route selector and the delivery status tracker
{% endhint %}

{% hint style="danger" %}
Double-check the **destination wallet** and network. Bridged transfers cannot be reversed. For Solana you need a Solana address as the destination.
{% endhint %}
