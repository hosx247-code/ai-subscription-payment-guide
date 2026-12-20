# AI Subscription Payment & Stripe 3DS Troubleshooting Guide

> An open-source, community-maintained technical reference for developers, researchers, and heavy AI users troubleshooting **OpenAI (ChatGPT / Codex)** and **Anthropic (Claude)** payment declines, Stripe 3D Secure (3DS) failures, AVS mismatches, and cross-border USDT settlement costs.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Interactive Calculator](https://img.shields.io/badge/GitHub%20Pages-Cost%20Calculator-10b981.svg)](index.html)

---

## About & Independence Disclosure

This repository is maintained by **[HOS24-7](https://hos24-7.com/)**, an independent cross-border AI subscription top-up, B2B wholesale supply, and free AI cost-comparison utility platform. **HOS24-7 is not affiliated with, endorsed by, or an official partner or authorized reseller of OpenAI, Anthropic, or Google, and is not a bank, virtual card issuer, or cryptocurrency exchange.**

### Verifiable Public Operating Rules ([Trust Center](https://hos24-7.com/about/))
- **Globally Unified USD Pricing (6 Languages):** Identical public USD catalog pricing across English, Russian, Spanish, Persian, Arabic, and Traditional Chinese storefronts; switching language never alters retail prices.
- **Calculate-First Zero-Login Utilities:** 6 free client-side AI cost and availability calculators at [hos24-7.com/tools/](https://hos24-7.com/tools/) plus an official AI vendor change and pricing tracker at [hos24-7.com/updates/](https://hos24-7.com/updates/) — no login required.
- **Upfront Delivery-Mode Clarity:** Every SKU states before checkout whether fulfillment is a **Direct Top-Up** (on your own eligible account, keeping existing chat history), an **Official Redeem Code**, **Activation Support**, or a **Separate KYC-Verified Ready Account** — zero shared or cracked pool accounts.
- **Explicit Delivery Windows & 24-Hour Warranty:** Automated digital codes and credit packs typically deliver within **1–10 minutes** after on-chain USDT confirmation; assisted direct top-ups and activation-support plans typically complete within **15 minutes to 2 hours**. Missing items after confirmed USDT payment, codes failing to redeem, separate ready accounts failing first-time login, or eligible direct top-ups failing to activate are replaced free or refunded to the original USDT network within **24 hours** after verification via [@HDS_ChatGPT](https://t.me/HDS_ChatGPT). *(Wallet or exchange on-chain network fees on BEP20 / Polygon / TRC20 are separate from listed plan prices; post-delivery vendor bans caused by policy violations, abusive misuse, high-risk shared IPs, or ineligible-account orders are excluded.)*
- **Trust Center & B2B Wholesale:** Full operating rules and verified official channels are published at **[hos24-7.com/about/](https://hos24-7.com/about/)**, and pre-funded USDT reseller tiers (Bronze / Silver / Gold) are detailed at **[hos24-7.com/wholesale/](https://hos24-7.com/wholesale/)**.

---

## Table of Contents

1. [Multilingual Regional Guides](#1-multilingual-regional-guides)
2. [Why OpenAI & Anthropic Reject Cross-Border Cards](#2-why-openai--anthropic-reject-cross-border-cards)
3. [Objective Comparison of 4 Overseas Payment Methods](#3-objective-comparison-of-4-overseas-payment-methods)
4. [Quick Reference: Transparent Public USD Tiers](#4-quick-reference-transparent-public-usd-tiers)
5. [Deep-Dive Technical Handbooks](#5-deep-dive-technical-handbooks)
6. [Interactive Browser Micro-Tools (Zero Sign-Up)](#6-interactive-browser-micro-tools-zero-sign-up)
7. [Contributing & Security Policy](#7-contributing--security-policy)

---

## 1. Multilingual Regional Guides

Payment friction varies heavily by banking rail, local FX policy, and SMS/KYC rules. Select the handbook written specifically for your region:

| Language / Region | Focus Topics | Handbook |
| :--- | :--- | :--- |
| **English (Global)** | Stripe 3DS troubleshooting, BIN/AVS signals, network fees | You are here (`README.md`) |
| **Русский (RU / CIS)** | Russian bank BIN blocks, VCC markups, BEP20/Polygon zero-gateway-fee top-ups | [docs/ru.md](docs/ru.md) |
| **فارسی (Iran / FA)** | Cardless USDT workflow from Iranian exchanges, Anthropic KYC/SMS hurdles | [docs/fa.md](docs/fa.md) |
| **Español (LATAM / ES)** | FX taxes, bank dollar spreads, Stripe 3DS `authentication_required` fixes | [docs/es.md](docs/es.md) |
| **العربية (MENA / AR)** | Regional card limits, clean IP hygiene, direct top-up vs. KYC-ready Claude | [docs/ar.md](docs/ar.md) |
| **繁體中文（香港 / ZH-HK）** | HK debit/virtual card 3DS friction, HKD/USD FX spread, Codex & Max 5X sizing | [docs/zh-hk.md](docs/zh-hk.md) |

---

## 2. Why OpenAI & Anthropic Reject Cross-Border Cards

When checkout returns `Your card has been declined` or `Unable to authenticate your payment method`, the underlying cause is usually a **multi-signal risk score** inside Stripe Radar rather than insufficient balance:

| Risk Signal | What Triggers It | Immediate Mitigation |
| :--- | :--- | :--- |
| **Prepaid / Virtual BIN Filter** | High-abuse virtual card ranges flagged before 3DS challenge | Stop rotating low-reputation VCCs; each failed load wastes 3%–10% fees |
| **3D Secure (`authentication_required`)** | Issuer bank blocks recurring SaaS/USD authorizations or times out OTP | Confirm international e-commerce toggle or switch to non-card settlement |
| **IP vs. Issuer / AVS Mismatch** | Datacenter VPN IP combined with unrelated billing country or random ZIP | Use one stable clean exit region and never fabricate random US ZIP codes |
| **Retry Velocity Lockout** | 3+ failed card attempts in short succession | **Stop after 2 declines** — further retries can trigger a 24–72h billing freeze |

For an exhaustive error-code lookup table, see **[docs/stripe-3ds-error-codes.md](docs/stripe-3ds-error-codes.md)**.

---

## 3. Objective Comparison of 4 Overseas Payment Methods

| Payment Method | Typical Real Cost (on $20 Plan) | Hidden Fees / Friction | Account Privacy | Best Fit |
| :--- | :---: | :--- | :---: | :--- |
| **1. Official Local / Foreign Bank Card** | $20.00 – $28.50 | 0%–35% FX spread & local dollar taxes (varies by country) | High | Users in supported regions with 3DS-friendly USD cards |
| **2. Prepaid Virtual Credit Card (VCC)** | $23.00 – $27.00 | $5–$15 issuance + 3%–10% reload fee + stranded leftover balance | High | Occasional USD SaaS payments when BIN is still accepted |
| **3. App Store / Platform Gift Cards** | $21.50 – $25.50 | 5%–20% gift card markup + region-locked Apple/Google ID rules | High | Mobile-first users already holding a clean US/SG Apple ID |
| **4. Automated USDT Direct Top-Up / CDK** | **$20.90** (ChatGPT Plus 1M) | **0% gateway fee**; Polygon gas ~$0.01 or BEP20 ~$0.05 | High (no email password required) | Developers & card-restricted users already using USDT |

> **Important security note:** Avoid handing over your primary email password to manual chat resellers or buying ultra-cheap shared accounts. Shared logins leak conversation history and routinely hit rate limits or bans.

---

## 4. Quick Reference: Transparent Public USD Tiers

If you compare automated USDT settlement on [hos24-7.com](https://hos24-7.com/) against virtual card reload fees, below are the standard public USD tiers (0% payment gateway surcharge on Polygon / BEP20 / TRC20):

| Plan / SKU | Fulfillment Type | Public Price (USD) | Typical Use Case |
| :--- | :--- | :---: | :--- |
| **ChatGPT Go (1 Month)** | Direct Top-Up on your eligible account | **$7.50** | Everyday light queries and study workflows |
| **ChatGPT Plus (1 Month)** | Direct Top-Up (keeps your chat history) | **$20.90** | Standard daily writing, coding, and file analysis |
| **ChatGPT Pro 5X ($100 Plan)** | Official $100 Tier Top-Up | **$109.00** | Heavy reasoning and extended research headroom |
| **ChatGPT Pro 20X ($200 Plan)** | Official $200 Tier Top-Up | **$189.00** | Maximum sustained compute for power users |
| **Claude Pro (1 Month)** | Direct Top-Up on your verified account | **$25.90** | Long-context coding, refactoring, technical prose |
| **Claude Pro KYC (Ready Account, 1M)** | Separate verified account with Pro active | **$69.00** | Users blocked by overseas SMS/KYC verification |
| **Claude Max 5X ($100 Official CDK)** | Official Direct Redemption Code | **$139.00** | Heavy Claude Code sessions without frequent 5h caps |
| **OpenAI Codex (500 Credits Pack)** | Direct 500-credit pack redemption | **$27.90** | Autonomous repository tasks and extra coding quota |

Live restock notifications (especially for limited-batch Claude KYC ready accounts) are broadcast automatically on Telegram: **[t.me/HOS247_Updates](https://t.me/HOS247_Updates)**.

---

## 5. Deep-Dive Technical Handbooks

- **[Stripe & 3DS Decline Error Codes Reference](docs/stripe-3ds-error-codes.md)** — Exact meanings and safe recovery steps for `card_declined`, `generic_decline`, `do_not_honor`, `authentication_required`, `incorrect_zip`, `fraudulent`, and velocity lockouts.
- **[USDT Network Fee & Confirmation Speed Comparison](docs/usdt-network-fee-comparison.md)** — Side-by-side gas benchmarks for Polygon PoS, BEP20, TRC20, Arbitrum, and ERC20, plus exchange withdrawal net-amount checklists.
- **[USDT Invoice Fee Reconciliation Examples (Gateway vs. Exchange vs. Gas)](docs/usdt-fee-reconciliation-examples.md)** — Exact reconciliation arithmetic for gateway processing fees, exchange withdrawal fees, and on-chain network gas, with worked AI subscription invoice examples, four failure counterexamples, and a six-field pre-send checklist.

---

## 6. Interactive Browser Micro-Tools (Zero Sign-Up)

- **Built-in GitHub Pages Calculator**: Open [`index.html`](index.html) directly in any browser (zero external JS/CSS dependencies, supports 6 languages including RTL Arabic & Persian) to compare local card FX loss, virtual card fees, and USDT Polygon/BEP20/TRC20 net totals.
- **Online Free Tools Suite on HOS24-7** (client-side, no login required):
  - Full Tools Hub: [hos24-7.com/tools/](https://hos24-7.com/tools/)
  - USDT vs. Virtual Card Cost Calculator: [hos24-7.com/tools/usdt-cost-calculator/](https://hos24-7.com/tools/usdt-cost-calculator/)
  - Interactive Payment Decline Diagnoser: [hos24-7.com/tools/payment-decline-diagnoser/](https://hos24-7.com/tools/payment-decline-diagnoser/)
  - Heavy AI Plan Recommender: [hos24-7.com/tools/ai-plan-recommender/](https://hos24-7.com/tools/ai-plan-recommender/)

---

## 7. Contributing & Security Policy

- **Pull Requests welcome:** Verified Stripe decline messages, regional banking quirks, exchange withdrawal fee updates, and translation improvements are appreciated.
- **No secrets or credentials:** Never submit API keys, private keys, card numbers, session tokens, or personal emails in issues or pull requests.
- **Support & compatibility checks:** Before upgrading an account with an active subscription, verify eligibility via [@HDS_ChatGPT](https://t.me/HDS_ChatGPT) or check official guides at [hos24-7.com/guides/fix-chatgpt-claude-card-declined-usdt/](https://hos24-7.com/guides/fix-chatgpt-claude-card-declined-usdt/).

Licensed under the [MIT License](LICENSE).
