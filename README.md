# Railly MCP Plugin for Antigravity

Remote MCP server (`https://myrailbuddy.com/api/mcp`) for UK National Rail Delay Repay, powered by [Railly](https://myrailbuddy.com/ai-agent).

## How It Works

- **Best with your tickets (email or upload):** Connect your email (e.g. Gmail) so your assistant can find booked UK train tickets, or upload a ticket directly. Your assistant checks the Railly MCP to confirm whether the train ran late or was cancelled, verifies the arrival delay at your destination and Delay Repay eligibility, calculates your estimated refund locally from the ticket fare, and uses Railly's operator Delay Repay link to help raise the claim (always asking for your approval first).
- **Works without email access too:** Tell your assistant your regular commute, scan your saved Railly favourites, or name a specific train you took. It verifies the delay, eligibility, and 28-day claim deadline via Railly MCP, then helps you prepare the claim with your ticket details.

## Installation

### From GitHub
```bash
agy plugin install https://github.com/maslopiotr/railly-uk-delay-repay-mcp
```

### From a local folder
```bash
agy plugin install ./railly-plugin
```

## Setup

1. Create or sign in to a free account at <https://myrailbuddy.com/ai-agent>.
2. Generate a read-only MCP token (starts with `rly_`, shown only once).
3. Open the **Railly** plugin page in Antigravity, paste the token into **Railly MCP Token** (`RAILLY_MCP_TOKEN`), and enable the plugin.

## What's Included

- **MCP Server (`railly`)**: Remote Streamable HTTP connection to `https://myrailbuddy.com/api/mcp` using `Authorization: Bearer ${RAILLY_MCP_TOKEN}`.
- **Skill (`delay-repay`)**: Guides the agent through reading ticket details from email or uploads (or querying a commute/saved routes), verifying destination delays and eligibility via Railly MCP (7-day window on free accounts, 28 days on Railly Plus), calculating the refund locally, and preparing the operator claim form via Railly's claim links without submitting without user approval.

## Security & Privacy

- The Railly MCP token is read-only and scoped strictly to the MCP endpoint.
- No credentials are stored in this plugin. Tokens are supplied per user via Antigravity's plugin variables UI.
- You can revoke your token at any time from your Railly account.
- Railly never receives your ticket, fare, booking reference, or payment details.

## License

MIT
