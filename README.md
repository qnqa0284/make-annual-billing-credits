# make.com annual discount: Core at $12 vs $16 monthly, Pro at $21 vs $28, and the credit rules that decide whether yearly pays off

At US pricing, Make's yearly billing cuts 25% off the monthly rate at the 10,000-credit tier. Core shows **$12/mo billed yearly against $16/mo billed monthly**; Pro shows **$21 against $28**. Over twelve months that's $144 versus $192 for Core, and $252 versus $336 for Pro, so $48 and $84 saved in year one.

Two details the cards don't print. The $12 is a monthly average, and you pay the full $144 once, up front. The discount also stops at the subscription: extra credits cost 25% more than the ones bundled into your plan, which matters more than the badge if you overrun.

> Most solo builders and small teams should take Core on yearly billing at $12/mo ($144/yr). It buys unlimited scenarios, scheduling down to the minute, and API access. Move to Pro ($252/yr) only when you need custom variables, priority execution, or a credit pool you can spend across the whole year. 👉 [See the current annual price for Core](https://www.make.com/en/pricing?pc=mation)

## Every plan, both billing toggles

| Plan | What you get at 10,000 credits | Yearly billing (per month) | Monthly billing | Purchase |
| --- | --- | --- | --- | --- |
| Free | 1,000 credits, 2 active scenarios, 15-minute interval, 7-day logs | $0 | $0 | [Start on the Free plan](https://www.make.com/en/register?pc=mation) |
| Core | Unlimited scenarios, 1-minute interval, Make API. No custom variables; credits still reset monthly even on yearly billing | $12 ($144/yr) | $16 ($192/yr) | [Core pricing and credit slider](https://www.make.com/en/pricing?pc=mation) |
| Pro | Adds custom variables, high-priority execution, full-text log search, and a 12-month credit pool | $21 ($252/yr) | $28 ($336/yr) | [Pro pricing and credit slider](https://www.make.com/en/pricing?pc=mation) |
| Teams | Adds team roles, shared scenario templates, 500 MB files, 3 event subscriptions. No SSO, no audit logs | $38 ($456/yr) | ≈$51 | [Teams pricing](https://www.make.com/en/pricing?pc=mation) |
| Enterprise | SSO, custom roles, audit logs, overage protection, custom functions, 24/7 support. Quote only | Custom | Custom | [Request Enterprise pricing](https://www.make.com/en/pricing?pc=mation) |

Those are the numbers a US visitor sees at the default slider position. Make prices by country: a reading taken on 30 November 2026 put Core at $12, Pro at $21 and Teams at $38 for US visitors, $11, $20 and $36 for Western Europe and Canada, and $9, $16 and $29 for most other countries. Teams is the least certain figure in the table because monthly rates vary by region; check the toggle on your own page before you commit.

## The $9 vs $12 question, settled

Both numbers come from the same page. A separate check found Core reading $9/mo for 10,000 credits until a US address was set, at which point the identical plan read $12. The discount badge moves with the price too: 15% at the $9 level (where monthly billing is $10.59), 25% at the $12 level (where monthly billing is $16). Each badge matches its own arithmetic, so neither reading is wrong.

Practical consequence: ignore screenshots in reviews, including old ones on this page of the internet. Open the pricing page with your own country, flip the Annual/Monthly toggle, and treat that annual figure as the one that will hit your card. If you see "Save 15%", you're on the cheaper regional list and the absolute saving is smaller in dollars than a US reader's.

## What yearly billing actually gets you

You prepay twelve months. Make's FAQ describes the annual price as cheaper than monthly because it's paid in advance, and the card shows the resulting monthly average rather than the annual total. Multiply by twelve before you compare it to anything else in your budget.

Core's yearly plan has a trap that catches people upgrading from Free. Paying annually does **not** give you an annual credit pool. Core's 10,000 credits still arrive monthly and reset monthly, so a quiet month cannot fund a busy one. Only Pro and Teams convert yearly billing into credits you can spend flexibly across the 12 months. Make's own comparison table lists that row as included on Pro, Teams and Enterprise, and absent on Core. If your volume swings by 3x between months, that row alone can justify the $108/yr jump from Core to Pro.

Credits expire at the end of the term, whatever the plan. Extra credits bought on a monthly subscription expire after one month; on annual Pro or Teams they expire at the end of the year; on annual Core they expire at each monthly reset. Cancel a paid plan and it runs to the end of the period you already paid for, then drops to Free, with no refund for the unused remainder.

## When the annual discount stops paying

Extra credits cost your plan's per-credit rate plus 25%. On US Core at 10,000 credits that works out to $1.50 per 1,000 on yearly billing and $2.00 per 1,000 on monthly, against the bundled rate of $1.20 and $1.60. Manual purchases start at 1,000 credits. Auto-purchase adds 10,000 at a time and exists on Core, Pro and Teams only.

So the badge and the overage pull in opposite directions. Your 25% discount applies to the first 10,000 credits; everything above that is billed at list plus 25%. If you routinely run past your allowance, price your real monthly volume on the slider first. Larger bundled tiers have historically been cheaper per credit than add-on bundles, and moving the slider is a better answer than stacking extra credits on a 10,000 plan. 👉 [Check the credit tiers on Make's pricing page](https://www.make.com/en/pricing?pc=mation)

What happens when you run dry: scenarios stop and incoming webhooks queue until you add credits. Your three options are upgrade, buy extra credits, or switch on auto-purchase. Overage protection, which keeps scenarios running past the limit, is an Enterprise feature and doesn't exist on Core, Pro or Teams.

Credit consumption is worth a sanity check before you size a plan. Most module actions cost 1 credit, routers and error handlers cost nothing, Make Code App runs at 2 credits per second of execution, and anything routed through Make's own AI provider is billed by token and operation. The unit itself was renamed from "operations" to "credits" on 27 August 2026, so older guides quoting operation counts map one-to-one for non-AI modules.

## Two official routes to a deeper discount

**Revolut Pro customers.** Make's partnership page offers new users 2 months of Pro free with 40,000 credits, which it values at $124, followed by 35% off an annual Pro plan. The 35% coupon has to be claimed within 30 days of the free period ending, is valid for 30 days after you claim it, and can be claimed once. Do nothing and you drop to Free with 1,000 credits a month. If you already entered billing details, for example to buy extra credits, you'll be subscribed to Pro automatically when the trial ends.

**Startup Program.** The wording on this one has been moving. A 30 November 2026 read of the pricing page carried a line offering 50% off Business to companies under 20 employees; the 7 December read showed a banner for up to 6 months of Teams free plus 50% off any plan for 3 more months. The program page itself says free access to Teams for up to 6 months, then 50% off for the following 3 months, limited to new customers with funding up to $5 million that don't sell automation as a service, with no end date listed. Check which offer your page shows before you plan around it.

Those are the only two discounts with a paper trail. There is no public promo code to hunt for, and any site offering one is guessing.

## The upgrade Teams buyers don't expect

Teams at $38 adds team roles, shared scenario templates, 500 MB files, 240 API calls a minute and 3 event subscriptions. It does not add SSO, custom roles, audit logs, domain claim, on-prem agent, custom functions, overage protection or 24/7 support. Every one of those sits on the Enterprise card and is sold through sales.

For a five-person team that just wants shared templates, $456 a year is fine. For a company whose security review requires SSO and an audit trail, Teams is a dead end and the real conversation is a custom quote. Budget for that before you migrate everything onto the platform.

## Which plan to put on yearly billing

- **Under 1,000 credits a month and no more than 2 active scenarios:** stay on Free. The 15-minute minimum interval and 5-minute run cap are the real limits, not the credits.
- **Unlimited scenarios, minute-level scheduling, API access:** Core on yearly billing, $144 a year. Skip Pro unless you need one of its three extras.
- **Custom variables, priority execution, or volume that swings month to month:** Pro on yearly billing, $252. The annual credit pool is the part Core can't match at any price.
- **Shared templates and roles for a team:** Teams. Add SSO or audit logs to the requirement list and you're in Enterprise territory, so ask for a quote first.
- **Heavy overage every month:** compare the slider at your real credit volume against plan plus extra credits before choosing a billing cycle. The 25% yearly discount only covers the bundled credits.

Two things to confirm on the page before you pay: the slider position, since $12 and $21 are just the 10,000-credit default and higher tiers cost more, and whether you want auto-purchase on, given that it buys 10,000 credits at a time at the marked-up rate.

👉 [Compare the annual and monthly toggle on Make's pricing page](https://www.make.com/en/pricing?pc=mation)
