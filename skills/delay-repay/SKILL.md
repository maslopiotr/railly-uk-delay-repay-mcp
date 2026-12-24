---
name: delay-repay
description: Use the Railly MCP server to verify UK National Rail destination delays and Delay Repay eligibility from the user's ticket emails, uploaded tickets, regular commute, or saved Railly routes, calculate refunds locally, and prepare operator claims via Railly's claim links without submitting without user approval.
---

# Railly Delay Repay Workflow

Use this workflow when the user asks to check whether a UK train was delayed, calculate a Delay Repay refund, or prepare a Delay Repay claim using the **Railly** (`myrailbuddy.com`) MCP server.

## Privacy & Approval Rules

- **Railly never receives ticket details.** Never send the user's fare, ticket type, booking reference, ticket photos/PDFs, or payment details to Railly tools.
- **Read-only scope.** The Railly MCP token is read-only and scoped to `https://myrailbuddy.com/api/mcp`.
- **Never submit without approval.** Always present every field of the prepared claim and obtain explicit user confirmation that they travelled and approve the submission before submitting anything on an operator's claim form.

## Step-by-Step Procedure

1. **Gather journey context locally (two paths):**
   - **Email or uploaded ticket (recommended):** If the user has connected email access or uploaded/attached a ticket or booking confirmation, read the travel date, origin and destination stations, scheduled departure time, fare paid, ticket type (Single, Return, Advance, Off-Peak, Anytime, Season), and booking reference locally.
   - **Commute or specific train (no email access):** Ask for their regular commute or the specific train and date they travelled on, or call `find_delayed_journeys` with no `fromCrs`/`toCrs` to scan up to 6 saved Railly favourites.
2. **Verify arrival delay and eligibility via Railly MCP (`find_delayed_journeys`):**
   - Pass only station CRS codes, date range, and optional departure window (`fromCrs`, `toCrs`, `fromDate`, `toDate`, `depFrom`, `depTo`). Never send ticket, fare, booking reference, passenger, or payment details to Railly.
   - Free accounts can search the last **7 days**; Railly Plus unlocks the full **28-day** claim window.
   - Read the returned destination arrival delay (`journey.delayMinutes`), cancellation status, `compensation.percentage`, `compensation.scheme`, `compensation.amountFormula`, operator claim portal URL (`claim.url`), and 28-day `claim.deadline`.
3. **Calculate the estimated refund locally:**
   - Using the ticket fare from email, an attachment, or the user, apply Railly's `compensation.percentage` and `compensation.amountFormula` (for example, percentage × single fare; for a return ticket, note operator rules for the affected leg) locally so Railly never sees fare data.
4. **Prepare and help raise the claim using the operator's Delay Repay link:**
   - Present a clear summary for each claimable journey: date, route, operator, scheduled vs. actual arrival and destination delay, eligibility percentage, estimated refund, 28-day deadline, and the operator claim portal link (`claim.url`).
   - Use the operator's Delay Repay link (`claim.url`) to help fill or prepare the claim form. Pause and obtain explicit user confirmation that they travelled and approve every field before anything is submitted.
