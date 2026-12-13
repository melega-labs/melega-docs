---
description: Campaign modes, wallet intelligence, funding lanes, Automatic Fuel and Campaign Impact.
---

# How SmartDrop works

SmartDrop follows one simple path: **connect, choose, review, fund, confirm**. Everything after launch is visible in the **Control Room**.

```mermaid
flowchart LR
    A[Connect owner wallet] --> B{Choose mode}
    B -->|One-Shot| C[Token, audience, amount]
    B -->|Smart Growth| D[Token, budget, cadence]
    C --> E[Review budget, gas and fee]
    D --> E
    E --> F[Fund the campaign wallet]
    F --> G[Confirm launch]
    G --> H[Delivery and receipts]
    H --> I[Control Room and Campaign Impact]
```

## Campaign modes

{% tabs %}
{% tab title="One-Shot" %}
**A single delivery.** Use One-Shot when the audience and the amount are fixed: choose recipients, review the quote, fund once, then confirm launch.
{% endtab %}

{% tab title="Smart Growth" %}
**Continuous distribution.** Smart Growth repeats delivery cycles while the campaign has usable tokens, gas and eligible wallets. You set a budget and a cadence, fund the campaign wallet, then monitor each cycle.

In every cycle SmartDrop selects ready wallets for the campaign's chain, sends a safely sized batch, confirms the receipts, records the rewards, waits for the campaign cadence and repeats.
{% endtab %}
{% endtabs %}

Switching mode keeps compatible token information, but each mode has its own funding and confirmation step.

## Wallet intelligence and audience

Recipients are drawn from **chain-scoped ready inventory** prepared by Wallet Intelligence:

- Public wallet datasets are validated, duplicates are merged, provenance is stored and the data is processed in bounded chunks.
- Each wallet receives one primary category based **only on stored evidence**.
- Cross-chain presence is recorded only after a chain-specific observation. The same EVM address can have separate evidence on different EVM networks; Solana identities remain separate.
- Smart Growth excludes existing token holders, previously rewarded wallets, active reservations, blocked infrastructure and unsafe records.

**Wallet quality presets** filter recipients by activity and reliability signals before you commit spend. Higher presets focus on stronger wallets; broader presets increase reach. Estimated reach comes from the prepared inventory for the selected chain.

{% hint style="info" %}
"Audience unavailable" means Wallet Intelligence has not yet prepared enough eligible wallets for the selected chain and filters. Increasing the token budget changes distribution capacity, not the evidence required for a wallet to be eligible.
{% endhint %}

## Three separate funding lanes

| Lane | What it pays for |
|---|---|
| **Token budget** | The tokens delivered to recipients |
| **Network gas** | The chain's native asset that pays for blockchain transactions |
| **SmartDrop fee** | The campaign cost, calculated on tokens actually distributed and shown before launch |

Fees are **not** taken from the tokens meant for holders: audience tokens, network gas and campaign cost stay in separate lanes. Quotes can change before confirmation as gas or market conditions change.

## Automatic Fuel (Smart Growth)

Every distribution needs the selected chain's native gas asset. The first transaction needs a small **bootstrap reserve**. After that, Automatic Fuel is designed to convert a controlled amount of campaign tokens into native gas so Smart Growth can keep broadcasting.

{% hint style="warning" %}
Automatic Fuel is **not guaranteed**. It depends on token balance, usable liquidity, network conditions and a successful on-chain confirmation. If a refill cannot complete safely, the campaign **pauses** instead of pretending to have gas, and the Control Room tells you what to do next.
{% endhint %}

## Control Room

Your campaign workspace, grouped by state:

- **Running:** active delivery.
- **Needs attention:** campaigns waiting for funding, gas, consent or another owner action.
- **Finished:** completed campaigns and their receipts.

Open any campaign for **Overview** (current state), **Impact** (outcomes) or **Diagnostics** (technical detail). Confirmed top-ups and receipts reconcile automatically; temporary provider delays can still occur.

## Campaign Impact

Campaign Impact answers one question per campaign: *did this campaign generate value?*

- **Primary KPIs:** Wallets Reached, Activated Wallets, Buyers, Sellers, Current Holders and Net Flow.
- Impact is generated on demand, cached, and **may be partial** when chain evidence is incomplete.
- Exports (Campaign Report, CSV, JSON) always use the cached snapshot.

## Referrals

Partners earn **MARCO** when projects they invite grow campaigns. Rewards settle in MARCO across three levels. An optional referral code can be pasted at launch and **does not change** your campaign cost.
