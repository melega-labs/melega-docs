---
description: "AI Liquidity Builder (beta) on Melega DEX - what it does, how it decides, who holds the funds, and what is not yet confirmed."
---

# AI Liquidity Builder (beta)

{% hint style="danger" %}
**BETA, HIGH RISK.** The AI Liquidity Builder is a beta feature. It deposits your project tokens into an automated program and can sell some of them on the market. It does **not** guarantee liquidity, price or returns, the underlying contracts have **no published source verification or audit**, and some behaviour (custody and withdrawal) cannot be confirmed from public code. Use only an amount you can afford to lose.
{% endhint %}

The AI Liquidity Builder is a liquidity-growth program for **project tokens** on BNB Smart Chain. You allocate a **Token Reserve**, choose a goal and a strategy, and the program grows liquidity on a pair over time. It is available from the Liquidity page ([melega.finance/liquidity](https://www.melega.finance/liquidity)).

{% hint style="info" %}
📸 **Screenshot:** AI Liquidity Builder wizard on the Liquidity page (pair, reserve, strategy, frequency, start)
{% endhint %}

## Set-up flow

{% stepper %}
{% step %}
### Select the token and market
Choose the project token and the quote asset (for example WBNB). Each pair is its own program.
{% endstep %}

{% step %}
### Deposit the Token Reserve
Enter how much of your project token the program may use. This is a reserve of the project token, not a WBNB budget.
{% endstep %}

{% step %}
### Choose goal and strategy
Goals: *Steady Growth*, *Deeper Market* or *Launch Support*. Strategies: *Conservative*, *Balanced*, *AI Optimized* or *Aggressive*. A frequency setting controls how often the program can act.
{% endstep %}

{% step %}
### Confirm each wallet step
Create the program, approve the token, deposit the reserve and activate. You approve every step in your wallet.
{% endstep %}
{% endstepper %}

## How it decides what to do

From the open-source code in [meleganza/MelegaSwapV2](https://github.com/meleganza/MelegaSwapV2):

- The program works in **epochs**. In each epoch it looks at the **eligible net buy flow** on the market and selects a **rate**: a share of that flow to act on.
- The rate is always **bounded**: by a protocol ceiling and, in range mode, by the minimum and maximum you set. The engine never exceeds either bound.
- It **skips** an execution when a safety check fails, for example: the epoch was already executed, the reserve is exhausted, the pool reserves are zero, the amount is below a minimum floor, the **price impact would exceed a hard cap** (1% by default), or **gas would be uneconomic** (more than 10% of the net amount by default).
- When it does execute, the program's on-chain record shows that it **sells part of the project-token reserve for the quote asset**, pays the fee, **pairs the remaining tokens with the quote asset and adds liquidity**, and mints LP tokens to the program's configured LP recipient.
- The strategies set how assertively this happens: *Conservative* is slower and stability-focused, *Aggressive* deploys faster with higher impact tolerance, and *AI Optimized* adapts to volume, volatility and liquidity conditions.

{% hint style="warning" %}
Selling project tokens into the market to build liquidity can **push your token's price down**. The program optimizes liquidity growth under your settings; it does not control or guarantee price.
{% endhint %}

## Fee

A **10% protocol fee** applies to each automated execution (on the quote amount acquired in the execution's swap). It is documented in the in-app Liquidity Builder docs and set in the project's fee configuration.

## Who holds the funds?

What the code and the public docs show:

- Each program is its **own on-chain contract**, created for your wallet, a token and a pair. Your Token Reserve is **deposited into that program contract**, not kept in your wallet.
- The in-app text says only the deposited budget can be used, and that unused reserve "remains yours according to program state".
- Executions need an **authorization signed by the program's authorizer**. The code comments say the production authorization path stays blocked until the production authority is provisioned.

{% hint style="warning" %}
**Not confirmed:** the source code of the Liquidity Building contracts is **not verified** on explorers (they are listed as "on-chain confirmed" only in [melega-contracts](https://github.com/melega-labs/melega-contracts)), so custody and withdrawal rules **cannot be independently checked**. We do not claim more than the above.
{% endhint %}

## Can I stop or withdraw?

- The management screen has **Pause**, **Resume** and **Stop** controls. The app's copy also lists changing the strategy or frequency and managing the LP position. Management actions show "Not available until production activation" when the program cannot be changed on-chain.
- **Pause** halts new executions until you resume. **Stop** prevents future executions; the app says that "existing LP ownership and completed accounting remain unchanged".
- The app notes that funds currently assigned to an **in-flight execution cannot be withdrawn**.
- The program record has a field for **withdrawn unused budget**, which suggests a withdrawal path exists on-chain, but we found **no "withdraw" action** in the app screens we reviewed.

{% hint style="warning" %}
**Do not assume you can withdraw unused reserve at any moment.** Whether, when and how an owner can withdraw it is **not confirmed** from the public code. Test with a very small reserve first.
{% endhint %}

{% hint style="warning" %}
**Ask the team:** Is the AI Liquidity Builder's automated execution live in production today, how exactly can an owner withdraw unused reserve, and will the Liquidity Building contracts be source-verified and audited?
{% endhint %}

## Checklist before you start

- Size the Token Reserve carefully; start small.
- Match the goal and strategy to your stage (launch vs deepen the market).
- Monitor the program after activation, and pause if something looks wrong.
- Re-read [Security & risks](security-and-risks.md).
