---
name: esimker
description: Buy prepaid travel data eSIMs from esimker through MCP or HTTPS. Use when someone needs mobile data abroad, wants to compare eSIM plans, asks to buy or top up an eSIM, or needs to check an existing esimker eSIM. Create a hosted checkout for the buyer or purchase from a prepaid wallet.
license: MIT
metadata:
  author: esimker
  homepage: https://esimker.com/agents
  docs: https://esimker.com/llms.txt
  repository: https://github.com/Esimker/mcp
  version: "1.1.0"
---

# esimker

esimker sells prepaid travel data eSIMs for countries, regions and global
coverage. Plans provide mobile data only. Buyers can check out as guests.

## Connect

Use Streamable HTTP at `https://esimker.com/api/mcp`.

```sh
claude mcp add --transport http esimker https://esimker.com/api/mcp
```

Catalogue, checkout and `create_wallet` work without credentials. For
`get_wallet`, `create_deposit`, `get_deposit` and `purchase_esim`, configure
the client to send `Authorization: Bearer <wallet code>`. Use the client's
credential storage. For setup examples, see the
[repository README](https://github.com/Esimker/mcp#connect).

If MCP is unavailable, see the [agent guide](https://esimker.com/agents)
and [OpenAPI schema](https://esimker.com/api/openapi.json) for the corresponding
HTTPS calls. Send the wallet code in `X-Wallet-Code` when calling the HTTPS
API directly.

## Select the plan

1. Call `search_destinations(query)` and `get_plans(slug)`. Use the returned
   plan's `id` as `plan_id`. Check `location_codes` for every country the
   buyer needs.
2. To top up an existing esimker eSIM, call `list_topups(iccid)` and use the
   returned `plan_id` with `topup_iccid` in checkout or a wallet purchase.
   Use `get_usage(iccid)` to check remaining data.
3. Confirm the destination, plan and total USD price with the buyer before
   creating checkout or charging the wallet. For a Daily Unlimited plan,
   multiply the daily `retail` by `period_num` (1–365 days, default 7).

## Let the buyer pay

1. Call `get_payment_methods()`. Use an enabled method. For PayPal checkout,
   including card payment where PayPal offers it, pass `"paypal"`. Use
   `"crypto"` for a crypto invoice. Pass `"card"` only when it appears as a
   separate enabled method.
2. Call `create_checkout(plan_id, payment_method=…)`. Give the buyer
   `checkout_url`. Keep the returned token and `order_url` private and reuse
   the existing checkout link while it is open.
3. After the buyer pays, call `get_order(token)` about every 10 seconds.
   At `ready`, give the buyer their `order_url`. For a new eSIM, use
   `esim.activation_code` to render its LPA string as a QR code.

## Pay from a prepaid wallet

1. If needed, create a wallet with `create_wallet(accept_terms=true)` after
   accepting the [terms](https://esimker.com/terms). Save the 32-character hex
   code and its 12-word equivalent as credentials. The wallet code cannot
   be recovered.
2. Call `get_wallet()` for the balance and current deposit limits, bonus
   tiers and cashback. Check `get_payment_methods()` before funding.
3. For a direct crypto deposit, call
   `create_deposit(amount_usd, payment_method="crypto", currency=…)` with a
   provider currency code such as `USDTTRC`. If `pay` is present, send
   exactly `pay.amount` to `pay.address` on `pay.network` before
   `pay.expires_at`. For a hosted deposit, give the payer `checkout_url`.
   Use `payment_method="paypal"` for PayPal. If a crypto deposit has no
   `pay` details, use its existing checkout link.
4. After payment, poll `get_deposit(deposit.token)` about every 30 seconds.
   Spend the funds once the status is `paid`.
5. Call `purchase_esim(plan_id, client_ref)` using the confirmed total and
   plan options. Reuse the same `client_ref` on retries. The wallet is charged
   once for that reference. Use the returned status or call `get_order(token)`
   until the eSIM is ready.

## Handle failures and credentials

- On `payment_held`, stop polling and ask the buyer to contact support
  before paying again. For an expired or failed order, report its status
  before starting a new checkout.
- HTTP 402 on wallet purchase means the balance is too low. HTTP 403 can
  mean purchases are unavailable in the caller's jurisdiction. On HTTP 429,
  back off and honor `Retry-After` when present.
- Keep wallet codes, phrases, order tokens, links and activation codes
  private. Share an order link or activation details with its buyer only.
  The buyer can link the wallet to their optional
  [esimker account](https://esimker.com/account).
- A wallet balance pays for eSIM orders. See the
  [refund policy](https://esimker.com/refund) for eSIM refund eligibility.
  Automated bulk resale uses the [reseller API](https://esimker.com/agents#wallet).
- Contact [esimker support](https://esimker.com/contacts) at
  `support@esimker.com` with the order token or the wallet's public `ref`.
  Keep the wallet code and phrase out of the support request.
