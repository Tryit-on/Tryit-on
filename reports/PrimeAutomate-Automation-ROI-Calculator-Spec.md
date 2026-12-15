# Prime Automate: Automation ROI Calculator, build spec

**Owner:** Joseph, Prime Automate Systems
**Version:** 1.0, 15 December 2026
**Build target:** 2–3 days with an AI coding agent
**Purpose:** a sales tool, not an ad earner. It turns "AI automation" into a £ figure the owner believes, then books the call.

---

## 1. The job it does

A local service owner (£15k–£100k a month) doesn't buy "automation". They buy back evenings and stop losing jobs. This calculator takes 2 minutes and shows three numbers:

1. **Hours a week** lost to admin that could be automated
2. **£ a year** leaking from missed calls, slow quotes, no-shows and late invoices
3. **Payback period** against a Prime Automate package

Then one button: **"Book a free 20-minute automation review"**.

**One-line promise:** "See what admin is costing your business, in hours and pounds, in 2 minutes."

---

## 2. Ground rules

1. **Conservative by default.** Every default and every "recoverable %" sits at the low end, and the user can see and change it. A believable £8,000 closes more sales than an inflated £80,000, and it keeps you on the right side of the ASA/CAP rules on misleading claims.
2. **Show the working.** Each result line expands to its own formula with the user's numbers.
3. **No AI, no login, no server** to calculate. The email capture happens only when they ask for the PDF or book a call.
4. **UK-specific:** pounds, UK trades, UK wording.

---

## 3. Flow

**Step 1: business type** (sets the defaults). Options: Plumbing & heating / Electrical / Building & renovation / Cleaning / Landscaping & gardening / Beauty & salon / Other service.

**Step 2: five leak areas**, one card each. Each card holds 2–3 sliders, with defaults from the business type.

| Leak | Inputs | Default (plumber example) |
|---|---|---|
| A. Missed calls | Calls missed a week; % that would have become jobs; average job value | 8; 25%; £280 |
| B. Slow or no quote follow-up | Quotes sent a month; win rate now; average job value | 20; 30%; £1,200 |
| C. Admin hours (scheduling, data entry, invoicing) | Hours a week; your hourly value | 8 hrs; £45 |
| D. No-shows and late cancellations | A month; average lost value | 3; £150 |
| E. Late invoice chasing | Hours a month chasing; average days paid late | 4 hrs; 21 days |

Each card has an "Doesn't apply to me" toggle.

**Step 3: results.** Shown instantly, updating as the sliders move.

---

## 4. Formulas (in config)

All rates live in `roi-config.json`: the defaults per trade, the recoverable %, and the package prices.

```
A_missed   = calls_missed_wk × conv_rate × job_value × 48 weeks × recover_A
B_quotes   = quotes_mo × 12 × job_value × uplift_B           # uplift_B = win-rate points gained (default +3 pts)
C_admin    = admin_hrs_wk × 48 × hourly_value × recover_C
D_noshow   = noshows_mo × 12 × lost_value × recover_D
E_chasing  = chase_hrs_mo × 12 × hourly_value × recover_E    # time only; don't monetise cash-flow days

annual_recoverable = A + B + C + D + E
hours_back_week    = admin_hrs_wk × recover_C + chase_hrs_mo × recover_E / 4.33
payback_months     = package_setup_fee / (annual_recoverable / 12 − package_monthly_fee)
```

**Default recoverable rates (conservative, editable):**

| Leak | What automation does | recover % |
|---|---|---|
| A | AI receptionist or missed-call text-back | 40% |
| B | Automated quote follow-up sequence | +3 win-rate points |
| C | Booking, CRM and invoice automation | 35% |
| D | SMS reminders and deposits | 40% |
| E | Automated payment reminders | 60% |

Show the payback as "under 1 month" if it's under 1, and "over 12 months" if it's over 12. If the monthly saving is below the package's monthly fee, show: "Automation probably isn't worth it for you yet. Here's what would change that." That honesty builds trust.

---

## 5. Results screen

1. **Headline:** "You could win back **~6 hours a week** and **~£9,400 a year**." Always say "estimate" and round to the nearest £100.
2. **Bar chart:** the £ by leak area, biggest first. The biggest bar is their pain point and the hook for the call.
3. **"What we'd automate first":** the top 2 leaks, mapped to specific Prime Automate fixes in plain English. For example: "Missed calls: an AI receptionist answers 24/7, books the job and texts you a summary."
4. **Payback card** against your entry package (prices from config).
5. **CTA 1:** "Book a free 20-minute automation review" (Cal.com or Calendly embed, results passed in the booking notes).
6. **CTA 2:** "Email me this report (PDF)". Asks for name, email, business name and postcode, with consent tick-boxes compliant with PECR and UK GDPR.
7. **Show the working:** a collapsible panel with every formula.

---

## 6. Behind the scenes (feeds Priority 3: hands-off onboarding)

On PDF request or booking, send a webhook to n8n or Make:
- Create or update the CRM contact with every input and output as fields (trade, biggest leak, £ estimate)
- Tag with a lead score: £ estimate above £10k and the "Book" CTA used = hot
- Send the PDF email immediately, then a 3-email follow-up sequence led by their biggest leak
- Push the booking notes into your discovery-call template (the existing client-automation-scoping skill can read them)

This means every discovery call starts with the prospect's numbers already in hand.

---

## 7. Placement and traffic

- **Prime Automate site:** /roi-calculator, linked from the main menu and every service page
- **UK Trade Rates (UKHub):** a "For tradespeople" banner. The site already attracts trades through its quote leads.
- **Outreach:** use it as the first touch in cold email and DMs from the local-client-finder list: "I ran rough numbers for a [trade] your size; check yours here."
- **SEO pages (secondary):** "missed call cost calculator", "how much do missed calls cost a plumber", "admin time calculator small business UK"
- **Pre-filled share links:** /roi-calculator?trade=plumber for use in emails

---

## 8. Technical notes

- A single client-side component (Next/React or plain JS), plus the config JSON
- PDF generated in the browser (jsPDF or a server function), with Prime Automate branding
- Analytics events: `trade_selected`, `leak_toggled`, `result_viewed`, `pdf_requested`, `booking_clicked`
- Mobile-first: trades will open it on a phone from a text or a van

---

## 9. Test cases

| # | Inputs | Expected |
|---|---|---|
| 1 | Plumber defaults | A = 8×0.25×280×48×0.4 = £10,752; C = 8×48×45×0.35 = £6,048; headline shows rounded totals |
| 2 | Every leak toggled "doesn't apply" | "Not enough data". No £0 headline |
| 3 | Monthly saving below package monthly fee | Honest "not worth it yet" message, no payback figure |
| 4 | Slider changed | Result updates within 100ms |
| 5 | PDF requested | Webhook fires with every field; email arrives within 1 minute |
| 6 | 360px-wide phone | No horizontal scroll; chart readable |

---

## 10. Decisions you need to make before the build

1. Package prices to show (setup fee and monthly), or a "from £X" figure
2. Booking tool (Cal.com or Calendly) and CRM (HubSpot free, GoHighLevel, or a Notion database)
3. Whether to show trade-specific case-study quotes. Only use real ones; don't invent testimonials.
