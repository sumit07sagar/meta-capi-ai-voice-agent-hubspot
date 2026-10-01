# Meta Conversions API + AI Voice Agent for a Wealth Management Firm

**Client:** Lumida Wealth · **Built by:** [Sumit Sagar](https://github.com/sumit07sagar) · [Growth100X](https://growth100x.com)

A full lead-to-call system for a US wealth management firm: clean Meta ad tracking through the **Conversions API (CAPI)**, a fresh paid campaign on top of it, and an **AI voice agent wired into HubSpot** so every new lead gets a call automatically.

> **Showcase repository.** This README documents what was built and why. Client code, IDs and credentials are not published.

---

## The problem

The tracking stack had grown across **9 Webflow sites, 44 GoHighLevel funnels, HubSpot and 6 Google Tag Manager containers**. The audit found:

- Several Meta Pixels firing on the same site, inflating events
- "Lead" firing on a button click instead of a real submission
- Raw (unhashed) email being sent to Meta
- No way to tell Meta which leads actually turned into booked calls or clients

Meta was optimising toward noise, and new leads waited for a human to call them back.

## What was built

### 1. Meta Conversions API (CAPI)
- A dedicated Meta dataset and GTM container, kept separate from the incumbent agency's setup
- Browser and server events sent together and **de-duplicated by `event_id`**
- Email and phone **SHA-256 hashed** before they leave the site
- HubSpot stage changes (meeting booked → call held → client) fed back to Meta as **lead-quality signals**, so the algorithm learns from real outcomes, not form fills

### 2. Funnels and campaign
- Three clean funnels: **Direct Booking, Tax Mitigation, Lumida Ledger**
- First Growth100X-run Meta campaign launched on the new tracking stack

### 3. AI voice agent + HubSpot
- An AI voice agent that **calls new leads automatically** the moment they land in HubSpot
- Qualifies the lead and books the next step. No manual dialling, no lead left waiting

## Architecture

```
Meta ad → Funnel (GHL / Webflow) → GTM browser event ─┐
                                   Server CAPI event ─┴─► Meta dataset (dedup by event_id)
                 │
                 ▼
              HubSpot ──► AI voice agent calls the lead
                 │
                 └── stage changes (booked / held / client) ──► Meta CAPI (lead quality)
```

## Stack

`Meta Conversions API` · `Google Tag Manager` · `GoHighLevel` · `HubSpot workflows` · `Webflow` · `Calendly` · `AI voice agent`

## Need the same for your business?

Growth100X builds tracking, CRMs and AI voice agents that get leads found, booked and answered automatically.

📧 sumit.sagar07@gmail.com · 💼 [LinkedIn](https://www.linkedin.com/in/sumitsagar07/) · 🌐 [growth100x.com](https://growth100x.com)
