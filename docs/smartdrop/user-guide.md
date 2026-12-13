---
description: Step-by-step guides to connect, create One-Shot and Smart Growth campaigns, fund them and track results.
---

# SmartDrop user guide

{% hint style="info" %}
SmartDrop acts only after you connect and explicitly confirm. **Check the account and the network before every signature.**
{% endhint %}

## 1. Connect your wallet

{% hint style="warning" %}
🧪 **Beta networks.** Only **BNB Smart Chain** is publicly live. Base, Polygon, Solana, Robinhood Chain and Arc are in **beta**, so start with a small test campaign there.
{% endhint %}

{% stepper %}
{% step %}
### Open the app
Go to [smartdrop.melega.ai](https://smartdrop.melega.ai/) and open the dashboard.
{% endstep %}

{% step %}
### Choose your wallet type
Click **Connect Wallet** and choose **EVM wallet** or **Solana wallet** (Phantom or Solflare). Approve the connection request in your wallet.
{% endstep %}

{% step %}
### Check account and network
Make sure the connected account is the **owner wallet** you want to manage the campaign from, and that the wallet is on the network you plan to use.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
📸 **Screenshot:** Wallet connection prompt and the connected account and network indicator in the dashboard
{% endhint %}

### Supported wallets

| Network family | Wallets | Notes |
|---|---|---|
| **EVM** (BNB Smart Chain, Base, Polygon, Robinhood Chain, Arc) | **MetaMask** | SmartDrop uses the injected browser wallet and prefers MetaMask. |
| **Solana** | **Phantom** and **Solflare**, plus other Solana wallets that support the Wallet Standard | Phantom, Solflare or another compatible wallet. |

{% hint style="info" %}
**Phantom is a Solana wallet in SmartDrop.** Use it for Solana campaigns. It is not used as the signer on EVM networks, where you connect MetaMask.
{% endhint %}

## 2. Create a One-Shot campaign

Use One-Shot when the audience and the amount are fixed.

{% stepper %}
{% step %}
### Choose One-Shot
In **Find New Holders**, select **One-Shot**.
{% endstep %}

{% step %}
### Enter the token and network
Select the campaign network and enter the token you want to distribute. The campaign executes **only** on the network you select here. **BNB Smart Chain is live; Base, Polygon, Solana, Robinhood Chain and Arc are in beta.** See [supported networks](reference.md#supported-networks).
{% endstep %}

{% step %}
### Choose the audience
Pick a wallet quality preset, from **Elite** down to **Broad**, or set a manual quality floor in **Advanced**. Check the estimated reach.
{% endstep %}

{% step %}
### Review the quote
Read the **token budget**, the **estimated network gas**, the **SmartDrop fee** and the delivery estimate, plus the campaign wallet to fund.
{% endstep %}

{% step %}
### Fund and confirm
Send **only the amounts shown** to the campaign wallet (see [Fund a campaign](#4-fund-a-campaign)), then approve the launch explicitly.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
📸 **Screenshot:** Create campaign form in One-Shot mode: token, network, audience preset and estimated reach
{% endhint %}

{% hint style="info" %}
📸 **Screenshot:** One-Shot review screen with token budget, network gas, SmartDrop fee and campaign wallet
{% endhint %}

## 3. Create a Smart Growth campaign

Use Smart Growth for repeated delivery cycles with a budget and a cadence.

{% stepper %}
{% step %}
### Choose Smart Growth
In **Find New Holders**, select **Smart Growth**.
{% endstep %}

{% step %}
### Token, network and audience
Enter the token, select the network and choose a wallet quality preset.
{% endstep %}

{% step %}
### Budget and cadence
Set the total token budget and how often delivery cycles should run.
{% endstep %}

{% step %}
### Review costs
Check the token budget, network gas (including the one-time bootstrap reserve) and the SmartDrop fee.
{% endstep %}

{% step %}
### Fund, confirm and monitor
Fund the campaign wallet, confirm the launch, then follow each cycle in the Control Room.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
📸 **Screenshot:** Smart Growth setup: budget and cadence fields
{% endhint %}

{% hint style="info" %}
📸 **Screenshot:** Smart Growth activation and confirmation step
{% endhint %}

{% hint style="warning" %}
Smart Growth keeps running only while the campaign has usable tokens, gas and eligible wallets. If Automatic Fuel cannot refill gas safely, the campaign pauses and appears under **Needs attention**.
{% endhint %}

## 4. Fund a campaign

1. On the review screen, note the **campaign wallet** and the exact amounts for each lane: tokens and native gas.
2. Before sending, you can check that the address is an official SmartDrop distribution wallet at [smartdrop.melega.ai/verify](https://smartdrop.melega.ai/verify).
3. Send **only the amounts shown**, on the **same network** as the campaign.
4. Confirmed on-chain top-ups reconcile automatically; the Control Room shows what is funded and what is still needed. Provider delays can postpone the update.

{% hint style="danger" %}
Blockchain transactions are irreversible once confirmed. Double-check the address, the amount and the network before signing.
{% endhint %}

{% hint style="info" %}
📸 **Screenshot:** Funding step showing the campaign wallet and the separate token and gas amounts
{% endhint %}

{% hint style="info" %}
📸 **Screenshot:** Verify a SmartDrop wallet page with a verified result
{% endhint %}

## 5. Track results and deliveries

{% tabs %}
{% tab title="Control Room" %}
See every campaign under **Running**, **Needs attention** or **Finished**. Open a campaign for **Overview**, **Impact** or **Diagnostics**. Finished campaigns keep their receipts.
{% endtab %}

{% tab title="Campaign Impact" %}
Review Wallets Reached, Activated Wallets, Buyers, Sellers, Current Holders and Net Flow. Results may be partial while chain evidence is incomplete. Export a **Campaign Report**, **CSV** or **JSON** from the cached snapshot.
{% endtab %}

{% tab title="Pause, resume, cancel" %}
Running campaigns can be managed from the campaign view. Use **Needs attention** to see which owner action a paused campaign is waiting for: funding, gas, consent or another step.
{% endtab %}
{% endtabs %}

{% hint style="info" %}
📸 **Screenshot:** Control Room with Running, Needs attention and Finished groups
{% endhint %}

{% hint style="info" %}
📸 **Screenshot:** Campaign Impact view with the KPI cards and the export buttons
{% endhint %}

{% hint style="success" %}
**No claim step.** Tokens are sent **directly to the recipients' wallets**. Recipients don't need to claim anything. You can follow delivery receipts in the Control Room.
{% endhint %}
