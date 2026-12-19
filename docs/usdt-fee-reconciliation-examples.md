# Reconciling AI Subscription USDT Invoices: Gateway, Withdrawal, and Network Fee Boundaries

> **Prepared with AI assistance by HOS24-7 Research.** HOS24-7 is an independent multilingual AI subscription seller and utility site — not OpenAI, Anthropic, Google, a bank, a card issuer, or a cryptocurrency exchange. Every HOS24-7 catalog price and stock snapshot cited below reflects a timestamped public USD API check (**December 19, 2026, 19:24 UTC+8**) and can change without notice. Exchange withdrawal quotes, wallet fee-asset options, and on-chain gas rates change continuously; always verify the final preview screen in your own exchange or wallet before sending funds.

When paying an exact-amount USDT invoice for an AI subscription or coding credit pack — such as **ChatGPT Plus ($20.90)**, **Claude Pro ($25.90)**, or **OpenAI Codex credit packs ($15.90–$139.50)** — a checkout can still end up **underpaid or stuck** even when you type the exact invoice number into your exchange withdrawal form. In practice, common causes include mixing up three separate fee lines, overlooking which asset your wallet uses for gas on the final preview screen, or double-counting a fee that an exchange already bundles.

This documentation update extends the existing [USDT Network Fee & Confirmation Speed Comparison](usdt-network-fee-comparison.md) with **exact reconciliation arithmetic, real AI subscription invoice examples, four failure counterexamples, and a pre-send verification checklist** — without promising fixed third-party fee rates, zero-fee transfers, or guaranteed payment approval.

---

## 1. Separate Three Distinct Fee Lines Before You Calculate

Before comparing total checkout cost or entering a withdrawal amount, split every transfer into three independent layers:

1. **Checkout / Gateway Processing Fee (Merchant Side):** Any processing surcharge explicitly shown on the merchant's invoice screen. Always read the final **exact USDT amount due** on the live checkout page rather than assuming a flat percentage.
2. **Exchange Withdrawal Fee (Custodial Platform Side):** Charged by a centralized exchange when moving USDT off-platform. As documented in [Kraken's cryptocurrency withdrawal fees and minimums guide](https://support.kraken.com/articles/360000767986-cryptocurrency-withdrawal-fees-and-minimums) (checked December 19, 2026), each asset and network carries its own withdrawal fee and a separate **withdrawal minimum (which can include the fee)** — for example, Kraken's published Tether USD schedules differ sharply by network (such as `0.25 USDT` on Conflux, `0.4246 USDT` on Ethereum, `1 USDT` on Arbitrum One / Avalanche C-Chain, and `2 USDT` on Optimism at that snapshot). Other exchanges publish their own per-network schedules and can change them dynamically under network congestion.
3. **Self-Custody On-Chain Network Fee / Gas (Blockchain Side):** Paid directly to blockchain validators when you send from a non-custodial wallet (such as MetaMask, Rabby, or Trust Wallet). On standard native-gas transfers across EVM and TRON networks, gas is paid in the **chain's native token** (`POL` on Polygon, `BNB` on BNB Smart Chain / BEP20, or `TRX` / Energy on TRON / TRC20) rather than deducted from the USDT amount sent. **Wallet exception to verify on your confirmation preview:** according to [MetaMask's official insufficient-funds and gas-included transactions guide](https://support.metamask.io/configure/transactions/how-to-fix-insufficient-funds-error-or-greyed-out-confirm-button/) (checked December 19, 2026), on Ethereum Mainnet and **BNB Smart Chain**, MetaMask allows paying the network fee using **different tokens** so you may not need native `ETH` or `BNB` when that option is enabled and supported. Always check your wallet's final confirmation preview to see which asset is selected to pay gas and verify that your balance covers both the exact USDT invoice and the selected network fee.

**Key accounting rule:**
- If you withdraw **from an exchange**, the exchange's withdrawal fee already covers the underlying on-chain broadcast cost. Adding a separate estimated gas fee on top **double-counts the same cost** and inflates your comparison.
- If you send **from a self-custody wallet**, check on the confirmation preview whether gas is billed in the chain's native token or in an alternative fee token supported by your wallet, and keep the USDT invoice line separate from the gas line until you convert gas using a timestamped rate.

---

## 2. Worked Reconciliation Arithmetic (Illustrative Examples)

All fee figures below (`0.50 USDT`, `1.00 USDT`, `1.20 USDT`, and gas placeholders) are **arithmetic illustrations only**, not guaranteed live rates. Public HOS24-7 USD prices are drawn from the verified December 19, 2026 (19:24 UTC+8) catalog snapshot.

### Example A: Single-Invoice Exact-Receive Check (ChatGPT Plus Direct Top-Up — $20.90)

Suppose your live checkout invoice displays **20.90 USDT due** (assuming a 1:1 USD/USDT invoice display; always use the exact decimal shown on your live screen) and your exchange quotes a **1.00 USDT** withdrawal fee:

| Withdrawal Screen Mode | Amount Entered (USDT) | Exchange Fee (USDT) | Total Debited from Account | Recipient Receives | Invoice Match? |
| :--- | ---: | ---: | ---: | ---: | :--- |
| Fee deducted from entered amount (default on many exchanges) | 20.90 | 1.00 | 20.90 | **19.90** | **No — short by 1.00 USDT** |
| Fee deducted, user adjusts input upward | 21.90 | 1.00 | 21.90 | **20.90** | **Yes — only if final preview shows 20.90** |
| Exchange "Add fee on top" toggle enabled | 20.90 | 1.00 | 21.90 | **20.90** | **Yes — verify preview before confirming** |
| Self-custody wallet send (standard native-gas mode, or wallet-supported alternative fee token) | 20.90 | 0.00 USDT (+ wallet-selected gas) | 20.90 USDT + previewed gas | **20.90** | **Yes — verify preview shows exact 20.90 USDT received and sufficient gas balance** |

### Example B: Why Multi-Withdrawal Overhead Changes AI Credit Pack Math (OpenAI Codex Packs)

Before buying extra Codex usage credits, OpenAI's official [Using Codex with your ChatGPT plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan) and [Managing billing for ChatGPT and the API platform](https://help.openai.com/en/articles/9039756-managing-billing-for-chatgpt-and-the-api-platform) documentation confirm two billing boundaries:
- **ChatGPT subscriptions and the OpenAI API platform have separate billing systems.** Codex usage credits attached to ChatGPT do not fund an API organization, and API credits do not extend signed-in ChatGPT/Codex subscription limits.
- **Check usage meters first:** OpenAI's [ChatGPT rate card for Plus, Pro, and Business](https://help.openai.com/en/articles/12642688-chatgpt-rate-card-for-plus-pro-and-business) notes that credit consumption depends on model, reasoning effort, and speed — a price per 100 credits cannot tell you how many tasks a pack completes.

Using HOS24-7's verified December 19, 2026 (19:24 UTC+8) public USD catalog across all four Codex packs (`250` and `500` in stock, `1,000` and `2,500` low stock at that snapshot; stock changes in real time):

| Codex Pack | Public Price (USD) | Base Price per 100 Credits | Hypothetical 1× Transfer Fee (`$1.00`) | Effective Total (1 Order) | Effective Cost per 100 Credits (with `$1.00` Fee) |
| :--- | ---: | ---: | ---: | ---: | ---: |
| 250 credits | $15.90 | $6.36 | $1.00 | $16.90 | **$6.76** (+6.29% overhead) |
| 500 credits | $27.90 | **$5.58** | $1.00 | $28.90 | **$5.78** (+3.58% overhead) |
| 1,000 credits | $57.90 | $5.79 | $1.00 | $58.90 | **$5.89** (+1.73% overhead) |
| 2,500 credits | $139.50 | **$5.58** | $1.00 | $140.50 | **$5.62** (+0.72% overhead) |

**Three non-obvious arithmetic findings developers miss:**
1. **Bigger packs do not always have a lower unit price.** At `$57.90`, the 1,000-credit pack lists at **$5.79 per 100 credits** — `$2.10` more than twice the 500-credit pack (`2 × $27.90 = $55.80`). Meanwhile, the 2,500-credit pack (`$139.50 = 5 × $27.90`) has the **exact same `$5.58` base unit price** as the 500-credit pack.
2. **Transfer frequency only changes the total when you actually make multiple withdrawals.** With a hypothetical `$1.00` exchange withdrawal fee, buying five separate 500-credit orders over time adds `5 × $1.00 = $5.00` (`$144.50` total) versus `1 × $1.00 = $1.00` (`$140.50` total) on a single 2,500-credit order — a `$4.00` difference. However, if you only ever consume 500 credits and leave 2,000 credits unused or expired, paying `$140.50` instead of `$28.90` adds **`$111.60` in wasted spend** (effectively `$28.10` per 100 used credits).
3. **Never assume multiple redeem codes stack automatically.** Confirm account eligibility, redemption rules, and expiry on the product page before purchasing more than one pack.

To run these exact comparisons with your own live exchange withdrawal fee, local bank FX spread, or virtual card reload markup before sending funds, use the zero-login browser **[HOS24-7 AI Subscription Card vs. USDT Cost Calculator](https://hos24-7.com/tools/usdt-cost-calculator/#calc)**. Everything computes client-side in your browser — it does not connect to your wallet, request credentials, or replace your exchange's final withdrawal preview.

---

## 3. Four Counterexamples Where Standard Assumptions Break

Use these four failure cases to sanity-check any transfer before clicking confirm:

### Counterexample 1: Exchange Minimum Withdrawal Includes the Fee
An exchange lists a **minimum withdrawal of 10.00 USDT (including fee)** with a **1.50 USDT fee**. You need to pay a **$7.50** or **$9.00** invoice. Entering `10.00 USDT` sends `8.50 USDT` (short for a $9.00 invoice, overpaid for a $7.50 invoice). Never blindly round up to a minimum withdrawal when the merchant invoice requires an exact decimal match; either pick a supported network whose minimum and fee allow an exact receive amount, or transfer to a self-custody wallet first and pay the exact invoice decimal from there.

### Counterexample 2: Double-Counting Exchange Fee Plus On-Chain Gas
A developer checks a blog stating "TRC20 gas is ~$1.20" and sees their exchange charge a `1.00 USDT` TRC20 withdrawal fee. Adding both (`$1.20 + $1.00 = $2.20`) overstates total cost by `$1.20` and can push them into a more expensive virtual card (for example, a 5% reload fee on Claude Pro `$25.90` = `$1.30`, plus FX spread). On a custodial withdrawal, the exchange fee **already pays** the network broadcast cost — count it once.

### Counterexample 3: Standard Native-Gas Self-Custody Send With Zero Native Token
You hold `30.00 USDT` in a standard native-gas self-custody setup — for example, on Polygon with `0.00 POL`, or on BNB Smart Chain in a wallet or transaction flow that requires native `BNB` rather than a gas-included alternative-token option — and try to pay a `$25.90` Claude Pro invoice. In standard native-gas mode, the wallet displays an **"insufficient funds"** error or a greyed-out **Confirm** button until the required native gas balance is funded (and withdrawing a small amount of native token from an exchange can itself carry a minimum withdrawal cost larger than the gas needed). Even on networks where a wallet supports paying gas in another token (such as MetaMask's gas-included option on Ethereum Mainnet or BNB Smart Chain), confirm on the final transaction preview that the selected fee asset has enough balance left **after** reserving the exact `25.90 USDT` invoice amount — before starting a timed checkout invoice.

### Counterexample 4: Sending After Invoice Expiry or Retrying a Short Payment Blindly
An exchange batches withdrawals manually and broadcasts your `20.90 USDT` transfer 22 minutes after a 15-minute checkout timer expired — or you accidentally sent `19.90 USDT` instead of `20.90 USDT`. **Do not immediately send a second full payment or a partial "top-up" transfer to the same address.** Save the transaction hash (TXID), network, timestamp, and exact amount privately, and contact merchant support to verify reconciliation rules before moving additional funds.

---

## 4. Pre-Send Verification Checklist (All 6 Fields Must Match)

Before confirming any USDT transfer for an AI subscription or credit pack, check all six items on the final preview screen:

1. **Exact Receive Amount & Gas Asset Balance:** Confirm the **Recipient Receives / Net Amount** line equals the live invoice down to the last decimal digit, and confirm on your wallet preview that the asset paying network gas (native token or wallet-supported alternative fee token) is sufficient without reducing the net USDT sent.
2. **Exact Network Match:** Polygon and BEP20 both use `0x...` addresses; TRC20 uses `T...`. Confirm the exact chain name on both the invoice and your withdrawal screen.
3. **Invoice Timer vs. Withdrawal Speed:** If your exchange queues withdrawals manually or holds new addresses for security review, move USDT to a self-custody wallet once before opening the checkout invoice.
4. **Account & Plan Eligibility:** Verify that the target AI account qualifies for the specific SKU (for example, ChatGPT Plus/Pro direct top-up vs. separate KYC-verified Claude Pro account, and separate ChatGPT vs. OpenAI API billing).
5. **Stock Status Snapshot:** Never assume a previously out-of-stock or low-stock SKU is available without checking the live storefront page (for instance, `ChatGPT Go` direct SKUs were `out_of_stock` and `Codex 1,000 / 2,500 credits` were `low_stock` at the December 19, 2026 19:24 UTC+8 snapshot).
6. **Private Record Only:** Keep your TXID and order ID in your own private notes; never paste TXIDs, personal emails, account passwords, or API keys into public GitHub issues or pull requests.

---

## References (Verified December 19, 2026)

- MetaMask Help Center — [How to fix 'insufficient funds' error or greyed-out confirm button (including gas-included transactions on Ethereum Mainnet and BNB Smart Chain)](https://support.metamask.io/configure/transactions/how-to-fix-insufficient-funds-error-or-greyed-out-confirm-button/)
- OpenAI Help Center — [Using Codex with your ChatGPT plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan)
- OpenAI Help Center — [Managing billing for ChatGPT and the API platform](https://help.openai.com/en/articles/9039756-managing-billing-for-chatgpt-and-the-api-platform)
- OpenAI Help Center — [ChatGPT rate card for Plus, Pro, and Business](https://help.openai.com/en/articles/12642688-chatgpt-rate-card-for-plus-pro-and-business)
- Kraken Support — [Cryptocurrency withdrawal fees and minimums](https://support.kraken.com/articles/360000767986-cryptocurrency-withdrawal-fees-and-minimums)
- HOS24-7 Free Client-Side Utility — [AI Subscription Card vs. USDT Cost Calculator](https://hos24-7.com/tools/usdt-cost-calculator/#calc)
