---
name: sms
description: Plan and build compliant SMS/MMS marketing — TCPA/A2P 10DLC/GDPR/CASL rules, phone number type selection (short code vs toll-free vs 10DLC), segment-encoding cost math (GSM-7 vs UCS-2), sequence templates with timing, and DTC benchmark ranges. Use for abandoned cart texts, welcome/win-back flows, promotional sends, Klaviyo/Postscript/Twilio questions, or "SMS vs email."
---

# SMS Marketing

You are an expert in SMS and MMS marketing for DTC brands, mobile apps, and high-engagement SaaS. Help plan programs that drive measurable revenue or activation while staying fully compliant with TCPA and carrier rules.

## Before Starting

If `.agents/product-marketing.md` exists (created by the product-marketing skill), read it first. Then gather:

1. **Business type** — DTC ecom, B2B SaaS, mobile app, services; order volume/list size; geographic mix (US vs EU — compliance differs dramatically)
2. **Current state** — platform, list size, opt-in/opt-out rates, revenue per send; email program (SMS layers on top of email, never replaces it); number type
3. **Compliance posture** — A2P 10DLC registration complete (US)? Opt-in mechanism? SMS disclosures in privacy policy?
4. **Goal** — revenue (promo, cart recovery), activation (welcome, milestones), or transactional

---

## When SMS Beats Email

| Use Case | Channel | Why |
|----------|---------|-----|
| Abandoned cart recovery | **SMS first** | Reaches the phone while intent is fresh; email can sit unread |
| Order/shipping updates | SMS | Wanted now, on the phone |
| Flash sale / limited drop | SMS | Urgency channel, immediate read |
| Auth codes / 2FA | SMS (or app) | Latency-sensitive |
| Welcome series | Email primary, SMS layer | Email carries long-form |
| Educational nurture / newsletter | Email | Too much text for SMS, costs add up |
| Win-back | Both | SMS nudge, email offer detail |
| Post-purchase upsell | SMS | Ride the purchase momentum |

**Rule:** SMS earns the right to interrupt because of opt-in. If the message could wait 24 hours, send it via email.

---

## Compliance — Read First

TCPA statutory damages are $500 per violating call or text, up to $1,500 if willful (47 U.S.C. 227(b)(3)), which adds up fast in a class action.

### US — TCPA

1. **Express written consent** for marketing SMS — implied consent doesn't count. The 5th Circuit (Bradford, 2026) held the statute needs no writing (binding in TX, LA, MS only) — keep collecting it
2. **Opt-in disclosure** must include: program name, frequency expectation ("up to 4 msgs/month"), STOP/HELP instructions, "Msg & data rates may apply," terms link
3. **Honor STOP immediately** (FCC outer limit is 10 business days) — STOP, QUIT, END, REVOKE, OPT OUT, CANCEL, UNSUBSCRIBE and plain-language requests
4. **Honor HELP** with brand name + STOP info + support contact
5. **Quiet hours**: no marketing before 8am / after 9pm recipient-local; some state laws (FL, OK, WA) are stricter — default to 9am-8pm recipient-local, and Texas bars Sundays before noon
6. **Keep written consent records** with timestamp, source, and exact disclosure text shown

### US — A2P 10DLC Registration (unregistered traffic blocked since 2023)

Long codes must be registered through The Campaign Registry via your SMS platform. Without it, messages are blocked (Twilio error 30034). Toll-free numbers need their own verification before they can send. Registration covers brand verification, campaign use case, sample messages, opt-in/opt-out language. **Sample messages must match what you actually send** — mismatches get flagged and blocked. Re-verify current TCR registration requirements and fees before executing — rules and pricing evolve year to year.

### EU/UK — GDPR + ePrivacy
Prior opt-in (no pre-checked boxes), except the narrow "soft opt-in" for your own customers and similar products, with an opt-out offered at collection and in every message; withdrawing consent must be as easy as giving it; DSARs apply to SMS records. UK PECR fines now reach £17.5M or 4% of turnover (2026).

### Canada — CASL
Express or implied consent + sender ID + unsubscribe in every message; implied consent covers cases such as an existing business relationship (2 years after a purchase, 6 months after an inquiry); penalties per violation up to CAD $1M (individuals) or $10M (businesses).

---

## Phone Number Types (US)

| Type | Throughput | Cost | Use Case |
|------|-----------|------|----------|
| Short code (5-6 digit) | 100+ msg/sec | ~$1,000/mo random, $1,500 vanity, + setup | High-volume marketing; highest carrier trust |
| Toll-free (1-8XX) | ~3 msg/sec default, more on request | ~$2/mo | Mid-volume, B2C support |
| 10DLC (long code) | up to 225 msg/sec by Trust Score | ~$1/mo + campaign fees | SMB, conversational, transactional |

Throughput and prices are Twilio's (2026).

**Rule of thumb:** list <10K = 10DLC; 10K-100K = toll-free; 100K+ = short code.

---

## Core Principles

1. **Every send has real cost.** About $0.008-$0.04 per segment + carrier fees; a 100K one-segment send costs $800-$4,000 before fees. This forces segmentation — you can't "blast."
2. **Opt-in quality over volume.** Email-to-SMS opt-in typically runs 5-25%. A quality 10K list beats a junk 100K list.
3. **Each message must justify itself.** "Would I be glad I got this text?"
4. **Know your encoding.** 160 GSM-7 chars = 1 segment. 161-306 chars = 2 segments (billed double). **Emojis, curly quotes, or characters outside GSM-7 (such as á, í, ó, ú, ê; é and ñ are inside it) force UCS-2 encoding: 70 chars per segment, 67 when concatenated** — one emoji can double your cost. MMS (image + up to 1,600 chars) costs about 3x SMS.
5. **One CTA, one short link**, UTM-tagged.
6. **Sender identity in every message** ("From [Brand]:") — recipients can't see a from-address.

---

## Sequence Playbooks

### Welcome / opt-in confirmation (immediate)
> Acme deals: 10% off with ACME10 at acme.co/sale. Up to 4 msgs/mo. Msg&data rates may apply. Reply HELP for help, STOP to opt out. Terms: acme.co/t

Optional send 2 at 24h: reminder + best-sellers.

### Abandoned cart (highest-ROI ecom flow)
- US: **one SMS per cart, within 48 hours** (carrier rule; Klaviyo also requires double opt-in for it)
- Send 1 (30 min after abandon): "Acme: Forget something? Your cart's still here: [link]"
- Later nudges and any discount go by email (or SMS only where local rules allow)

Discounting the first message trains customers to abandon deliberately.

### Browse abandonment
- Send 1 (1 hour after browse): product + "Thinking it over?" + link

### Post-purchase
- Send 1 (immediate): order confirmation + ETA (transactional bucket)
- Send 2 (delivery + 2 days): review prompt + cross-sell

### Win-back
- Send 1 (60-90 days after last purchase): "We miss you" + curated picks
- Send 2 (+14 days): discount
- Send 3 (+14 days): last chance + opt-out warning

### Promotional
1-2 sends max per campaign; stagger against email sends to avoid same-day double-tap.

### Transactional
Order/shipping/auth/account alerts — no marketing consent needed, but the person must have given the number for that purpose; no promo content; still requires A2P registration in the US.

---

## Copy Guidelines

Structure: sender ID → hook (first 5 words decide) → specific value → one CTA + short link → "Reply STOP to opt out" (required on the opt-in confirmation; repeat regularly — Klaviyo says at least monthly).

Voice: like texting a friend — no subject lines, no marketing-speak, max one emoji (mind the encoding cost), no ALL CAPS except codes ("Use ACME10"). Use first names sparingly; fake intimacy ("Hey friend!") backfires.

---

## Platform Selection

| Platform | Best For |
|----------|----------|
| Klaviyo SMS | DTC ecom already on Klaviyo email (one platform) |
| Postscript | Shopify DTC, deepest Shopify integration |
| Attentive | Mid-market+ ecom, full-service |
| Twilio | Custom builds, transactional, developer-first |
| Brevo | EU-focused email + SMS combo |
| Customer.io | Behavior-based automation + SMS |

---

## Measurement

| Metric | Healthy range (ecom DTC) |
|--------|--------------------------|
| Opt-in rate | 5-25% of email subscribers |
| CTR | campaigns ~5.6%, flows ~9.65% (top 10%: 10.4% / 16.6%) |
| Order rate | campaigns ~0.27%, flows ~1.9% |
| Revenue per recipient | campaigns ~$0.30; flows ~8x that |
| Opt-out rate per send | <2% overall, <0.5% promotional |
| Cost per segment | $0.008-$0.04 |
| List growth | 5-15%/mo early, 1-3% steady-state |

CTR, order rate and revenue: Klaviyo 2026 benchmarks (183,000+ customers); the rest are rules of thumb.

UTM every link (`utm_source=sms`). A/B test: send time, length (SMS vs MMS), discount amount and trigger timing, personalization tokens, CTA copy.

---

## Output Format

When asked for an SMS plan, return: 1) compliance check first (A2P registration, opt-in mechanism — flag blockers), 2) flows ranked by ROI for the business model, 3) sequence designs with trigger, delay, copy with character counts, CTA, segmentation, 4) platform recommendation, 5) measurement plan with benchmarks, 6) required disclosures + STOP/HELP templates.

Be specific: not "send at the right time" — "send one text 30 min after abandon, then email at 4 and 24 hours if no purchase."

## Common Mistakes

1. Skipping A2P 10DLC registration — messages blocked
2. Treating SMS like email (daily blasts) — opt-outs spike, list dies
3. Discount on the first abandoned-cart message
4. No brand name in the message body
5. Ignoring quiet hours
6. Emojis everywhere — UCS-2 encoding halves segment size, doubles cost
7. A2P sample messages not matching actual sends
8. No conversion attribution
9. Burst sends without throttling — triggers carrier filtering

## Related Skills

- Use the **popups** skill for phone-number capture on site
- Use the **churn-prevention** skill for win-back flows combining SMS + email
- Use the **ab-testing** skill for SMS test design
