# esimker MCP server

[esimker](https://esimker.com) sells prepaid travel data eSIMs for countries,
regions and global coverage. Buy as a guest and keep the private order link.
Once the eSIM is ready, the order page shows its QR code and installation steps.
The plans provide mobile data only.

The hosted MCP server uses the same API as the storefront. This repository
contains the [Agent Skill](skills/esimker/SKILL.md) and MCP Registry metadata.

## Connect

Use `https://esimker.com/api/mcp` as a stateless Streamable HTTP endpoint.
Browsing, checkout and creating a wallet work without credentials. Reading,
funding and spending a wallet require `Authorization: Bearer <wallet code>`.

### Claude Code

Run one of these commands, depending on whether you need wallet access:

```sh
claude mcp add --transport http esimker https://esimker.com/api/mcp
claude mcp add --transport http esimker https://esimker.com/api/mcp \
  --header "Authorization: Bearer <wallet code>"
```

### Claude.ai and Claude Desktop

Add a custom connector under **Customize → Connectors** and enter the endpoint
URL. Select **No sign-in** for guest checkout. For wallet access, if your client
offers **API key** sign-in, choose **Authorization: Bearer** and enter the
wallet code as the key. Use a private connector for a personal wallet.

[Claude custom connector setup](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)

### VS Code and other clients

Use `mcp.json` in your VS Code user profile or `.vscode/mcp.json` in a
workspace:

```json
{
  "servers": {
    "esimker": {
      "type": "http",
      "url": "https://esimker.com/api/mcp"
    }
  }
}
```

For wallet access, add an `Authorization` header using your client's
credential storage. In VS Code, use a password input and reference it as
`Bearer ${input:esimker-wallet-code}`. Keep the wallet code out of shared
configuration.

[VS Code MCP configuration](https://code.visualstudio.com/docs/agent-customization/mcp-servers)

### Install the skill

```sh
npx skills add Esimker/mcp
```

The skill covers checkout, wallet purchases and top-ups. For direct HTTPS
calls, use the [agent guide](https://esimker.com/agents) and
[OpenAPI schema](https://esimker.com/api/openapi.json).

## Buy with a checkout link

1. Call `search_destinations` and `get_plans`. Confirm the destination, plan
   and total USD price with the buyer. Check `location_codes` for coverage.
2. Call `get_payment_methods` and choose an enabled method. Use
   `payment_method: "paypal"` for PayPal checkout, including card payment
   where PayPal offers it, or `"crypto"` for a crypto invoice. Use
   `"card"` only when the tool lists it separately.
3. Call `create_checkout` with the selected `plan_id` and payment method.
   Give the buyer `checkout_url` and keep the token and `order_url` private.
   Each call creates a new order. Reuse an open checkout link.
4. After the buyer pays, poll `get_order(token)` about every 10 seconds.
   When `status` is `ready`, share `order_url` with the buyer. The response
   includes the LPA activation string at `esim.activation_code` for a new eSIM.

For a Daily Unlimited plan, `retail` is the daily price. Multiply it by
`period_num` (1–365 days, default 7) before confirming the total. For a top-up,
use `list_topups(iccid)` and pass the chosen `plan_id` with `topup_iccid`.

## Buy from a prepaid wallet

1. Call `create_wallet(accept_terms=true)` after accepting the
   [terms](https://esimker.com/terms). It returns the 32-character hex code
   and its 12-word equivalent once. Store them as credentials. The wallet
   code cannot be recovered.
2. Send the code as `Authorization: Bearer <wallet code>` on calls to
   `get_wallet`, `create_deposit`, `get_deposit` and `purchase_esim`.
   Read current deposit limits, bonus tiers and cashback from `get_wallet`.
3. If you need funds, call `create_deposit` with an enabled method.
   For a direct crypto transfer, pass `payment_method: "crypto"` and
   a provider currency code such as `USDTTRC`. Send the exact `pay.amount`
   to `pay.address` on `pay.network` before `pay.expires_at` if returned.
   For hosted payment, use `checkout_url`, including for PayPal deposits.
4. Poll `get_deposit(deposit.token)` about every 30 seconds after payment
   until the status is `paid`. Once the balance covers the confirmed total,
   call `purchase_esim(plan_id, client_ref)`. Reuse the same `client_ref`
   for retries so the wallet is charged once. Check `get_order` for delivery.

A wallet balance can be spent on eSIM orders. Treat the wallet code and backup
phrase, order token, order link and activation code as private. Buyers can link
the wallet to an optional [esimker account](https://esimker.com/account).

## Tools

| Tool | Purpose | Wallet code |
| --- | --- | --- |
| `search_destinations(query)` | Find destinations by name, slug or ISO code. Omit the query to list them all. | |
| `get_plans(slug)` | Read plans, coverage and current prices. Use `plans[].id` as `plan_id`. | |
| `get_payment_methods()` | List enabled methods and gateways. | |
| `create_checkout(plan_id, …)` | Create an unpaid order with `token`, `checkout_url` and `order_url`. | |
| `get_order(token)` | Read the status and activation details of an order. | |
| `list_topups(iccid)` | List plans compatible with an existing esimker eSIM. | |
| `get_usage(iccid)` | Read remaining data and eSIM status. | |
| `create_wallet(accept_terms)` | Create a wallet and return its code and phrase once. | |
| `get_wallet()` | Read the balance, deposit rules, ledger, orders and deposits. | Required |
| `create_deposit(amount_usd, …)` | Open a deposit and get a hosted link or direct crypto payment details. | Required |
| `get_deposit(token)` | Check whether a wallet deposit has been credited. | Required |
| `purchase_esim(plan_id, client_ref, …)` | Charge the wallet and return the order. The same `client_ref` returns the existing order. | Required |

If an order or deposit reports `payment_held`, contact support before
attempting another payment. On HTTP 429, back off and honor `Retry-After` when
present. Guest checkout and wallet purchases are for personal use or for a
buyer you act for. Bulk purchasing for resale uses the
[reseller API](https://esimker.com/agents#wallet).

## Support

Contact [esimker support](https://esimker.com/contacts) at
`support@esimker.com`. Share the order token or the wallet's public `ref`
in the support request and keep the wallet code and phrase private.
See the [refund policy](https://esimker.com/refund) and
[acceptable use policy](https://esimker.com/aup).

## License

This repository's contents are MIT-licensed. The hosted service is subject
to the [esimker terms](https://esimker.com/terms).
