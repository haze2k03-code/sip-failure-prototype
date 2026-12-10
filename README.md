# SIP failures, handled before they become exits

A clickable phone prototype for a product case study: how a trading app could handle failed mutual fund SIP debits, by **preventing** them, **recovering** from them and **retaining** the SIP after a miss.

- **Live prototype:** _add the Vercel link here after deploying_
- **Figma file (36 screens, click-through):** https://www.figma.com/design/eYiJhOK0GVgOBDYCafckYi

The screens are rebuilt on the app's existing patterns (fund page, order screen, payment-processing sheet, date sheet) at iPhone size, 393×852.

## What it covers

**Prevent: before debit day**
- A reminder 3 days before the debit, with a one-tap **Skip this month**.
- A nudge to move idle cash from the trading balance to the bank.
- A mandate health check that catches a revoked AutoPay or a limit below the SIP amount.
- A "Your SIPs" list on the Mutual Funds home screen.

**Recover: on debit day, by failure reason**
- Low balance: move money or add funds, with retries outside UPI peak hours.
- Mandate revoked: set AutoPay up again, then optionally invest this month's amount.
- Limit too low: raise the limit and the next retry runs.
- Bank error: not a miss, nothing to do.

**Retain: keep the SIP alive**
- Lower, skip, pause or change the date, each with its 10-year cost.
- A plain-language confirmation of what happens next.
- A one-tap restart if the SIP is stopped after 3 misses in a row.

## Try it

Open the page and use the **Simulate** panel. Pick the debit-day result (success, low balance, mandate revoked, limit too low, bank error) and how many instalments were missed before, then press **Run debit day**. Preventive actions (moving money, setting up AutoPay again, raising the limit) change what happens on debit day. UPI requests approve themselves after 3 seconds.

## How it's measured

- **North star:** share of due instalments that get invested, on the first try or a retry.
- **Guardrails:** SIP stop rate (by cohort, monthly) and notification opt-outs (daily alert).
- Each is compared against a 5–10% holdout on the current flow.

## Run locally

It's a single self-contained `index.html` with no build step. Open it in a browser, or serve the folder with any static server.

## Notes

Concept prototype by Piyush Kumar Mishra for a product case study. Not affiliated with Nubra. No real payments; fund figures and values are sample data. Built with the help of Claude.
