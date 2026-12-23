# XPay Merchant Assistant

![XPay](https://app-x-pay.llc/merchant-connector/xpay.png)

Free merchant tools for compatible MCP hosts. A separate integration from **XPay Payments**, the read-only developer plugin.

- Official website: https://x-pay.llc/
- Install and documentation: https://app-x-pay.llc/merchant-connector/
- Streamable HTTP MCP: https://app-x-pay.llc/merchant-mcp
- Facilitator: https://facilitator-xpay.llc/
- Support: support@x-pay.llc

## What it does

Five tools provide connection instructions, unsigned invoice preparation, merchant-scoped checkout creation, status and request lists. A customer opens the returned link, connects their wallet, authorizes the exact Base USDC payment and confirms submission through XPay. The assistant never receives private wallet keys or signs transactions.

Configure your **own receiver-restricted XPay facilitator key** in `Authorization: Bearer ${XPAY_FACILITATOR_KEY}` and your public receiving address in `X-XPay-Receiving-Wallet: ${XPAY_RECEIVING_WALLET}` using your host's secure header/environment settings. Never paste credentials into chat. Public setup and invoice preparation work without credentials. Other tools require a valid merchant connection. See `plugin/mcp.json` for configuration.

No paid assistant seat or Grok API key is needed to publish or use this connector itself. Standard facilitator/network fees and host access requirements may apply. Only Base mainnet native USDC checkout is enabled in this release. No BNB execution, custody, refunds, swaps or automatic payouts.

## Payment integrity

Server-fixed invoice terms; exact EIP-3009 recipient/amount/token/network checks; facilitator verification; per-request settlement lock; no automatic retries after uncertain settlement. Paid receipts require a successful matching USDC transfer in a canonical Base block with three confirmations. Every merchant uses their own key and receiving address. Payment references are idempotent within the 24-hour retention period.

Request links expire in ten minutes. Keys and signatures are removed after settlement attempts or expiry; cleanup runs each minute. Request metadata is retained for 24 hours; keep your own permanent accounting. Public descriptions and references are visible to anyone with the unguessable checkout link. Do not include sensitive information.

MetaMask classification review for app-x-pay.llc is pending. Do not bypass wallet risk warnings. Marketplace submission does not mean approval or public availability.

## Validation

Twelve automated checks passed. Twenty hosted checks cover all five tools, merchant access, repeat-request idempotency, checkout preparation and preservation of the original XPay Payments service. The installed Cursor CLI / Grok Build host loaded all five tools and successfully executed the public setup and unsigned invoice tools. No new payment was made. Native Grok Bot UI was not separately tested. The earlier private XPay Base checkout completed a separate owner-approved 0.01 USDC test; that is not a funded acceptance test of every merchant installation.

Complete source and tests: https://app-x-pay.llc/merchant-connector/XPay-Merchant-Assistant.zip

## Build and checks

Node 20+; `npm ci --ignore-scripts`, `npm test`, `npm run build`. Deploy `wrangler.jsonc` to the intended XPay Cloudflare account. Its three specific subpaths leave the existing XPay Payments MCP and merchant workspace in place. No production credentials are included. Source and plugin package are MIT-licensed; dependency licences apply separately.

X PAY LAB LIMITED · BVI company 2221444.
