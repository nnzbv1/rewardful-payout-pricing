# Rewardful managed payouts pricing: what the 3% covers, the bill at four payout sizes, and when the free PayPal/Wise export wins (full plan table)

Rewardful's Managed Payouts costs a flat **3% of each payout**, charged on top of your subscription, with no separate add-on fee. On $2,500 of monthly commissions that is $75. On $12,500 it is $375. The plans that carry the feature start at $49 a month, so a program paying $500 in commissions a month on Starter runs $64 a month all in.

The rest of this page covers the plan prices the 3% sits on top of, the requirements that decide whether you can switch Managed Payouts on at all, and the payout size where paying 3% stops making sense.

> **Short answer for most readers:** Starter at $49/month ($490/year) covers programs up to $7,500 a month in affiliate-attributed revenue, which is where most Stripe SaaS programs sit in year one. Managed Payouts adds 3% of commissions, so budget $15 for every $500 you pay out. 👉 [Compare the three plans and current prices](https://www.rewardful.com/pricing?via=f59d8e)

## What Rewardful's plans cost in 2026

Rewardful takes 0% of affiliate-attributed revenue on every plan. The bill is the subscription, plus the optional 3% if you use Managed Payouts. Unlimited affiliates, unlimited tracked visitors, a 14-day free trial and two months free on annual billing apply across the board.

| Plan | Monthly / annual | Attributed revenue covered per month | What changes | Get started |
| --- | --- | --- | --- | --- |
| Starter | $49 / $490 | Up to $7,500 | One campaign, two team members, default portal | [Start on Starter](https://www.rewardful.com/pricing?via=f59d8e) |
| Growth | $99 / $990 | Up to $15,000 | Unlimited campaigns, branded portal, custom domain, unlimited team users | [Start on Growth](https://www.rewardful.com/pricing?via=f59d8e) |
| Enterprise | From $149 / from $1,490 | Entry tier up to $30,000; higher tiers at $75,000 and $150,000 | One-click PayPal payouts, phone support | [See Enterprise pricing](https://www.rewardful.com/pricing?via=f59d8e) |

Annual billing is two months free at the published rates: $490 instead of $588 on Starter, $990 instead of $1,188 on Growth, $1,490 instead of $1,788 on the entry Enterprise tier.

The band that matters is affiliate-attributed revenue, which is the full sale value of payments from customers a partner referred, renewals included. It is not the commission you pay out. A program with 50 referred customers at $100 a month generates $5,000 on that meter and stays on Starter even if commissions come to $1,000.

## What the 3% is actually charged on

The 3% applies to the commission amount moving through Managed Payouts, not to your attributed revenue and not to your subscription. That distinction changes the maths. At a 20% commission rate, 3% of payouts is equivalent to 0.6% of attributed revenue. At 30%, it is 0.9%. Both are smaller than the headline number suggests, and both scale with what you pay partners rather than with how much they sell.

| Monthly commission payouts | 3% fee | Over 12 months |
| --- | --- | --- |
| $500 | $15 | $180 |
| $1,000 | $30 | $360 |
| $2,500 | $75 | $900 |
| $5,000 | $150 | $1,800 |
| $12,500 | $375 | $4,500 |

Affiliates pay their own withdrawal fees, which vary by method and country and are shown during onboarding. Those come out of the affiliate's balance, not your invoice. Rewardful's own page for the feature lists bank transfer, SEPA, wire transfer, PayPal and check as withdrawal routes: 👉 [How Managed Payouts handles tax forms and withdrawals](https://www.rewardful.com/managed-payouts?via=f59d8e)

## The whole bill at four program sizes

Assume a 25% commission rate and every sale eligible. The subscription column is the plan the attributed revenue puts you on; the fee column is 3% of the commission total.

| Attributed revenue / month | Plan | Commissions at 25% | 3% managed fee | Rewardful total |
| --- | --- | --- | --- | --- |
| $2,000 | Starter $49 | $500 | $15 | $64 |
| $10,000 | Growth $99 | $2,500 | $75 | $174 |
| $20,000 | Enterprise from $149 | $5,000 | $150 | From $299 |
| $50,000 | Enterprise from $149 | $12,500 | $375 | From $524 |

Two things stand out in that table. The subscription stops climbing once you reach Enterprise, while the 3% keeps rising with every commission dollar. At $50,000 of attributed revenue the managed fee is two and a half times the subscription, and at $12,500 a month in payouts you are handing over $4,500 a year. Commissions themselves sit outside all of these numbers, as do payment-processor fees and affiliate withdrawal charges.

## The requirements that decide whether you can use it

Three conditions do most of the filtering before price even comes into it.

**USD program currency.** If your dashboard's display currency is not USD, the Managed Payouts option will not appear under Payments → Payout settings. Changing the program currency means contacting Rewardful support.

**A separate, ACH-capable funding method.** Using Stripe to charge your customers is not enough. Managed Payouts needs its own funding source connected through Stripe's ACH debit flow, distinct from the account that processes subscription payments.

**Manual invoice payment.** Rewardful does not pull money from your bank automatically. It issues an invoice for the total commissions plus the 3%, and you pay it using the connected funding method. Budget for someone actually clicking pay each cycle.

The rest of the setup is light. There is no technical integration or code to write; you review and approve commissions in the Pending and Due sections exactly as before, then fund the payout. Bank account verification through Stripe takes a few business days, after which payouts can start.

Rewardful collects tax and identity information from affiliates during onboarding, including any extra documentation required in their country. That is the part of the 3% you are really buying: KYC and tax forms handled without you chasing anyone. If a payout fails, for example on insufficient funds, you are told why, and a retry may carry a fee.

## When 3% is worth paying, and when the free export wins

Rewardful supports PayPal mass payouts and Wise bulk payouts on every plan through a CSV export you upload yourself, up to 5,000 affiliates in a single batch. That route costs nothing beyond your subscription and the processor's own fees. One-click PayPal payments from inside Rewardful are an Enterprise feature, but exporting a file is not.

So the real question is what your admin time is worth. At $500 to $1,000 a month in payouts, the managed fee is $15 to $30, and collecting tax forms and reconciling payments yourself will cost more than that in anyone's hourly rate. At $10,000 a month in payouts the fee is $300, and you are paying $3,600 a year for convenience.

The middle ground is where commission structure decides it. Programs paying partners across many countries, or with a high volume of small affiliates, get more from having identity checks and local withdrawal rails handled for them. Programs with a handful of large partners and an existing finance process can export the file and pay from their own account in an afternoon.

## Will you be pushed onto a bigger plan before you expect it?

Possibly, and not because sales grew. The revenue meter counts every payment from a referred customer, including renewals, even after that customer stops earning commission.

Take a program at $100 a month paying 30% for the first 12 months. In year one, 60 referred customers put the meter at $6,000 and the plan at Starter. In year two, 20 more customers join and the first 60 stop earning commission, so the commission bill falls. The meter now reads $8,000 across 80 paying customers, and the account is moved to Growth at $99. Rewardful documents automatic upgrades when a monthly allowance is exceeded, so the plan follows the meter whether or not you noticed the threshold approaching. Annual billing does not lock you into the lower tier for the year.

Before choosing a plan, pull your last three months of referred revenue and find where $7,500 falls. That single number matters more than your affiliate count. 👉 [Check which plan your revenue puts you on](https://www.rewardful.com/pricing?via=f59d8e)

## FAQ

**Does Rewardful charge 3% on affiliate sales?**
No. The platform charges 0% on affiliate-attributed revenue. The 3% applies only when you route commission payments through Managed Payouts, and it is calculated on the payout amount.

**Is Managed Payouts included on Starter, or is it an Enterprise feature?**
It is available on all plans at the same 3% rate, with no extra subscription cost. What you need is USD as the program currency and an ACH-capable funding account.

**Can a non-US founder use Managed Payouts?**
It depends on whether your program runs in USD and whether your bank can connect through Stripe's ACH debit flow. Country availability is not published as a list, so confirm with Rewardful support before you build a process around it.

**Do affiliates need to submit documents?**
Sometimes. Depending on location, affiliates may be asked for identity or tax documentation during onboarding, and the system prompts them directly.

**What happens if a payout fails?**
Rewardful notifies you with the reason. Retrying the payout may incur a fee, so it is worth checking the funding account balance before you fund.

## How to choose

Run your last three months of referred revenue and your average commission total through the numbers above before anything else.

Under $7,500 a month in attributed revenue, with payouts under about $1,000: Starter at $49, and Managed Payouts at $15 to $30 a month is cheaper than the hours you would spend on paperwork. Between $7,500 and $15,000, or the moment you need a second campaign or your own domain, Growth at $99. Above $15,000, Enterprise starts at $149 and the tier depends on volume, so get the $30,000, $75,000 and $150,000 bands in writing. If payouts pass roughly $10,000 a month and you already have a finance process, export the PayPal or Wise file and keep the 3%.

Two things to confirm before you enter a card: that your program currency is USD if you want the managed route, and whether the annual discount is worth tying up a year given that automatic upgrades follow your revenue regardless. Rewardful lists a 14-day trial and a 30-day refund on monthly plans, which is enough time to see where your first meter reading lands.

👉 [Start with the current Rewardful pricing and 14-day trial](https://www.rewardful.com/pricing?via=f59d8e)
