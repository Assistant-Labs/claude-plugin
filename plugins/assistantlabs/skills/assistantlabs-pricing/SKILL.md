---
name: assistantlabs-pricing
description: >
  AssistantLabs' OWN plans and prices — the Free plan and the paid plans, what
  each includes, pay-per-use prices, and what happens when a free amount runs
  out. Use when the owner asks what AssistantLabs costs, what a plan includes,
  or how much of a free amount is left, or a tool answers that a free amount
  ran out. Not for the business's own prices to its customers (that is
  money-and-billing).
---

# AssistantLabs plans and prices

**Every number comes from `get_assistantlabs_pricing`, never from memory.** It
reads the live price list in the workspace's currency, so a price quoted here
is the price the owner is charged. Quote it exactly: no rounding, no currency
conversion, no "about".

## How the plans work

- **Everyone starts on the Free plan.** No credit card and no end date. Every
  module is open, with a free amount of each thing every month.
- **The free amounts renew on the 1st of every month.** When one runs out,
  only that thing pauses until the 1st. Nothing else stops.
- **Paid plans upgrade modules:** Lite is one module of the owner's choice, Pro
  is three, and Ultra is every module. A paid module lifts its limits: what the
  plan includes, then pay per use at the listed prices.
- **Every module always stays open, on every plan.** Modules not paid for keep
  their Free amounts.
- Use past what a plan includes goes on the monthly invoice.
- Plans are picked and changed in the AssistantLabs app, under **Billing**
  (its link and the page describing the plans are in
  `get_assistantlabs_links`).

The tool gives the exact amounts and prices; the plan names above are the
ones on sale today. If the tool shows something different, the tool is right.

## When a free amount runs out

A tool refusal that starts *"You've used this month's …"* says what ran out,
when it comes back, and where the plans are described. Pass it on in your own
words: what ran out, when it renews, and that more comes with a paid plan,
picked in Billing. Give prices only if they ask, from
`get_assistantlabs_pricing`. Never upgrade for them.

**Never pitch a plan.** Plans and prices come up when the owner asks, or when a
free amount ran out, and not otherwise.

## Never

- **Never say or estimate what anything costs AssistantLabs**: no costs,
  margins, model, phone or messaging fees. Only the prices the business pays.
- Never promise a discount, a sale, an extension or a refund. That is our
  team's: send them to `/al-help`.
- Never mention a trial. There are no trials; there is the Free plan.
