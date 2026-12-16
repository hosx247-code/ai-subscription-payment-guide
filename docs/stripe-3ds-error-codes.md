# Stripe & 3D Secure (3DS) Payment Decline Error Codes Handbook

> A practical diagnostic reference for **OpenAI (ChatGPT / Codex)** and **Anthropic (Claude)** checkout declines. Use this lookup table to identify whether an error comes from your bank, Stripe Radar, AVS validation, or account velocity limits — **before** triggering a 24–72 hour billing lockout.

[← Back to Main README](../README.md) · [USDT Network Fee Comparison](usdt-network-fee-comparison.md)

---

## 1. Complete Error Code Lookup Table

| Decline Code / UI Message | Root Cause Layer | What Actually Happened | Recommended Safe Action |
| :--- | :--- | :--- | :--- |
| `card_declined` / `generic_decline` | Stripe Radar or Issuer | Catch-all rejection: high-risk prepaid BIN, cross-border merchant block, or silent Radar rule hit. | Stop retrying the same card. Check if the BIN is prepaid/virtual; switch to an accepted rail or USDT settlement. |
| `authentication_required` | 3D Secure (3DS2) | Issuer requires SCA/OTP challenge, but the popup timed out, was blocked by an ad-blocker, or bank rejects recurring USD SaaS auth. | Disable strict popup blockers only once; if bank still fails 3DS, stop after 2 attempts. |
| `do_not_honor` | Issuing Bank | Your bank's automated fraud desk refused an overseas USD digital-services merchant. | Calling the bank occasionally whitelists the merchant, though many regional debit cards still block recurring USD SaaS. |
| `card_not_supported` | Card Network / Stripe | Card type (e.g., domestic-only rail, certain prepaid debit/gift BINs) does not support international recurring billing. | This card cannot work on Stripe subscriptions; do not keep topping up a prepaid card with this BIN. |
| `transaction_not_allowed` | Issuing Bank | International e-commerce, cross-border USD, or subscription MCC is disabled on the card. | Check banking app toggles; if restricted by local central-bank FX policy, use an alternative settlement method. |
| `incorrect_zip` / `avs_failure` | Address Verification (AVS) | Billing postal code entered does not match the issuer bank's file (very common when typing random US ZIPs for non-US cards). | Always enter the exact postal code registered with your card issuer, not a random tax-free US address. |
| `fraudulent` / `highest_risk_level` | Stripe Radar | Strong composite risk flag: noisy datacenter/free VPN IP + mismatched issuer country + repeated failed attempts. | **Stop immediately.** Wait 24–72 hours on a single clean residential/low-noise IP before touching billing again. |
| `insufficient_funds` | Issuing Bank | Balance does not cover the subscription + temporary $1–$5 pre-authorization hold + bank FX buffer/tax. | Remember local FX taxes or 3%–8% bank holds often require 15%–35% extra balance above face USD value. |
| `velocity_limit` / *"Too many attempts"* | OpenAI / Anthropic Billing | Account exceeded failed payment attempts in a short window (usually 3+ tries). | Do not rotate 5 virtual cards in a row; pause for 24–72 hours or use direct redemption without card billing. |
| *"Unable to authenticate your payment method"* | Browser / 3DS / Network | Checkout session dropped during 3DS handoff due to unstable VPN routing or expired browser cookies. | Clear checkout tab cookies, keep one fixed IP node throughout the session, and avoid retrying more than twice. |

---

## 2. The "2-Decline Rule" (Preventing Account Billing Freezes)

One of the most expensive mistakes developers make is testing 4 or 5 different virtual cards back-to-back on the same OpenAI or Anthropic account:

1. **Attempt #1 fails** (`generic_decline` or `authentication_required`).
2. **Attempt #2 fails** (different VCC from a similar prepaid BIN range).
3. **Attempt #3–#5** pushes the account's Stripe customer fingerprint over the **velocity threshold**, causing even legitimate US/EU bank cards to fail for **24–72 hours** (and occasionally triggering manual account review on Anthropic).

**Rule of thumb:** Stop card retries immediately after **2 declines**.

---

## 3. Quick 4-Step Triage Before Changing Payment Methods

1. **Check Network Consistency:** Verify your exit IP country has not hopped mid-session and is not a heavily shared free VPN node.
2. **Check Active Plan Conflicts:** Upgrading to higher tiers (**ChatGPT Pro 5X / 20X** or **Claude Max 5X**) can fail if a conflicting active billing cycle already exists on the account.
3. **Audit Hidden VCC Costs:** Before loading another prepaid card, calculate total cost (`issuance + reload % + FX spread + stranded balance`).
4. **Run an Offline/Client-Side Check:** Use the interactive diagnoser (no login required) at [hos24-7.com/tools/payment-decline-diagnoser/](https://hos24-7.com/tools/payment-decline-diagnoser/) or open [`index.html`](../index.html) in this repo to benchmark total settlement cost against zero-gateway-fee USDT (Polygon / BEP20).

---

## 4. Related Resources

- Main Troubleshooting Overview: [README.md](../README.md)
- USDT Network Gas & Speed Benchmarks: [usdt-network-fee-comparison.md](usdt-network-fee-comparison.md)
- Detailed English Card-Decline Guide: [hos24-7.com/guides/fix-chatgpt-claude-card-declined-usdt/](https://hos24-7.com/guides/fix-chatgpt-claude-card-declined-usdt/)
- Official Stock & Restock Broadcast Channel: [https://t.me/HOS247_Updates](https://t.me/HOS247_Updates)
