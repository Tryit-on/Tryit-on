# SoleTraderHQ: MTD Readiness Checker, build spec

**Owner:** Joseph, SoleTraderHQ (soletraderhq.co.uk)
**Version:** 1.0, 15 December 2026
**Build target:** 1–2 weeks with an AI coding agent
**Status:** Ready to build. Every rule marked **[VERIFY]** must be checked against the linked gov.uk page on launch day.

---

## 1. Why build this now

Making Tax Digital for Income Tax (MTD ITSA) started on 6 April 2026 for sole traders and landlords with qualifying income over £50,000. The next group joins on **6 April 2027**: everyone over **£30,000** on their 2025/26 return. That return is due 31 January 2027, so these people are filing it, and searching for answers, right now. A third group follows on **6 April 2028** at over **£20,000**.

Three things make this the right next tool for SoleTraderHQ:

1. Search demand is highest over the next four months.
2. It is the gap in the current toolset (Tax Finder, VAT Forecaster, profit, late fees, pension).
3. Every user who finds out they're in scope needs MTD software, and that's the affiliate sale.

**One-line promise:** "Find out in 30 seconds whether Making Tax Digital applies to you, from which date, and exactly what to do before then."

---

## 2. Ground rules

1. **No AI in the calculation.** The in-scope decision, the dates and the deadlines come from fixed rules in code (the rule set in section 5). Claude may only be used, optionally, to explain a result in plain English after the rules have produced it, and never to decide it. This keeps every answer auditable and keeps the cost per free use at zero.
2. **Free and no login** for the core check and the result. This is the SEO and AdSense surface.
3. **Every result shows its source:** a "Based on HMRC guidance, checked [date]" line linking to gov.uk.
4. **Disclaimer on every result:** "This is guidance, not tax advice. HMRC will write to you to confirm. If in doubt, speak to an accountant."
5. **Stay current.** One config file holds the tax-year rules (section 5.5). Fixing the site-wide "2025/26" banner to **2026/27** ships alongside this tool.

---

## 3. Users

| Persona | Situation | What they need |
|---|---|---|
| Side-hustler | Employed, plus around £25k–£45k turnover from a side business | "Does my salary count?" (No.) Which date applies to them |
| Full-time sole trader | £30k–£50k turnover, already doing Self Assessment | Their start date, the quarterly deadlines, which software to use |
| Accidental landlord | 1–3 rental properties, maybe jointly owned | Whether rent counts, how joint ownership splits it |
| Mixed earner | Some trade income plus some rental income | That the two are added together, which often surprises people |
| Already in (£50k+) | Mandated since April 2026 | Next deadline, penalty points, whether they're keeping up |

---

## 4. User flow (one page, five questions, one result)

**Q1. Are you self-employed, a landlord, or both?**
Options: Self-employed / Landlord (UK or overseas property) / Both / Neither (company director, PAYE only, partnership only).
If "Neither": end with "MTD for Income Tax doesn't apply to you yet", plus a short explainer (limited companies use Corporation Tax; partnerships aren't in scope yet **[VERIFY]**).

**Q2. Self-employment turnover (sales before expenses), per tax year.**
Show a field for each relevant year: 2024/25, 2025/26 and 2026/27 (estimated is fine). Helper text: "Turnover is everything you invoiced or took, before costs. Not profit." Include a "+ add another business" option and sum all of them.

**Q3. Rental income (rent received before expenses), your share only.**
Same three year fields. Add a joint-ownership toggle: "I own this property jointly." Ask for their percentage, default 50%, and use their share only.

**Q4. Do any of these apply?** (checkboxes, all optional)
- I can't use computers or the internet because of age, disability, location or religion → possible "digitally excluded" exemption **[VERIFY]**
- I don't have a National Insurance number
- I'm a trustee, or I file a return for an estate
- I'm non-UK resident
- I use averaging (farmer, or creative artist relying on averaging)
- I get Married Couple's Allowance or Blind Person's Allowance

Each ticked box changes the result to "You may be exempt or deferred". Show the reason and the gov.uk link. Never say they are definitely exempt. **[VERIFY: the exemption and deferral list]**

**Q5. Are you already using MTD-compatible software?** Yes / No / Not sure. This only changes the call to action.

**Result screen.** Instant, with no submit page reload.

---

## 5. Rule set (the engine)

### 5.1 Qualifying income

```
qualifying_income(year) = sum(self_employment_turnover[year] for each business)
                        + sum(property_income[year] × ownership_share)
```
This is gross income, before expenses or allowances. Employment income, pensions, dividends, savings interest and partnership shares are **excluded**.

### 5.2 Mandation table (from config, not hard-coded)

| Test year (tax return) | Threshold (strictly greater than) | MTD start date |
|---|---|---|
| 2024/25 | £50,000 | 6 April 2026 |
| 2025/26 | £30,000 | 6 April 2027 |
| 2026/27 | £20,000 | 6 April 2028 |

```
for each row in table (earliest first):
    if qualifying_income(row.test_year) > row.threshold:
        return IN_SCOPE(start = row.start_date, test_year = row.test_year)
return NOT_YET_IN_SCOPE(gap_to_next_threshold)
```
- Exactly £30,000 is **not** in scope (the test is "more than").
- If the test-year figure is missing, use the next year's estimate. Label the result "Estimated: based on figures you expect to report."
- Once someone is in, they stay in unless income stays under the threshold for 3 consecutive years **[VERIFY: the exit rule]**. Show this as an info note, not a calculation.

### 5.3 Quarterly deadlines (standard quarters)

| Quarter | Period | Update due |
|---|---|---|
| Q1 | 6 Apr – 5 Jul | 7 Aug |
| Q2 | 6 Jul – 5 Oct | 7 Nov |
| Q3 | 6 Oct – 5 Jan | 7 Feb |
| Q4 | 6 Jan – 5 Apr | 7 May |
| Final declaration (tax return) | Whole tax year | 31 Jan following |

Include a toggle for "I use calendar quarters (1 Apr – 30 Jun, and so on)". The deadlines are unchanged.

Generate the full deadline list for the user's first MTD year. Example for a 6 April 2027 start: 7 Aug 2027, 7 Nov 2027, 7 Feb 2028, 7 May 2028, and final declaration 31 Jan 2029.

### 5.4 Penalties (an information panel, not a calculator)

- Points-based late submission: 1 point per missed quarterly deadline, and a **£200 penalty at 4 points** **[VERIFY]**.
- First-year soft landing: no points for late *quarterly updates* in 2026/27 for the April 2026 group **[VERIFY whether this extends to the April 2027 group in 2027/28]**.
- Late payment penalties and interest: link to gov.uk; don't calculate.

### 5.5 Config file

All thresholds, dates, deadline rules, the exemption list and the "last checked" date live in `mtd-rules.json`. Updating it once a year, after each Budget, is a 10-minute job with no code change.

---

## 6. Result screen content

**Headline:** one of four states.

| State | Headline example | Colour |
|---|---|---|
| In scope, future date | "You need to use MTD from **6 April 2027**" | Amber |
| In scope, already started | "You should be using MTD **now** (since 6 April 2026)" | Red |
| Not yet | "Not yet. You're **£4,200 under** the £20,000 threshold for April 2028" | Green |
| Possibly exempt | "You may be exempt or deferred: here's why" | Grey |

Below the headline:
1. **Countdown:** "112 days until your MTD start" (in-scope states).
2. **Your deadlines:** the generated table from 5.3, with "Add to calendar" (.ics download, free).
3. **Your 5-step checklist:** (1) Keep digital records from day one. (2) Choose HMRC-recognised software. (3) Sign up through HMRC (link). (4) Diary the quarterly deadlines. (5) Decide whether you or an accountant will submit.
4. **Software picker** (the affiliate block): 3–4 cards filtered by persona (see section 8).
5. **How we worked this out:** your qualifying income per year, the threshold it was compared against, and the source link. This builds trust and makes the result auditable.
6. **Disclaimer** plus the "Last checked against gov.uk: [date]" line.

Results are shareable via a URL with the inputs in the query string, so no server storage is needed.

---

## 7. Free versus Pro

| Feature | Free | Pro (existing SoleTraderHQ plan) |
|---|---|---|
| In-scope check, start date, deadlines | ✓ | ✓ |
| .ics calendar file | ✓ | ✓ |
| Checklist and software picker | ✓ | ✓ |
| Email and SMS reminders 14 and 3 days before each quarterly deadline | – | ✓ |
| Quarterly tracker: mark each update as submitted, with a penalty-point counter | – | ✓ |
| "Set-aside" estimate: how much tax to put aside each quarter (reuses your existing profit and tax logic) | – | ✓ |
| PDF summary for your accountant | – | ✓ |
| Multi-client view (for bookkeepers) | – | Later |

Don't paywall the in-scope answer. The free answer is what ranks and earns links. Reminders and tracking are a natural upgrade because the pain recurs four times a year.

---

## 8. Monetisation

1. **Affiliates (main revenue).** Software picker cards by persona:
   - Sole trader, simple: FreeAgent, Coconut, QuickBooks Self-Employed, Pandle (has a free tier)
   - Landlord: Hammock, Landlord Vision, Xero
   - Bridging (spreadsheet users): an HMRC-recognised bridging tool
   Check each programme's current terms and HMRC's recognised-software list before launch, label the links as affiliate links (ASA/CAP rules), and cross-list them on ClearChoiceTools.
2. **AdSense:** on the guide pages only, **never on the result panel** (it hurts trust and the layout).
3. **Pro upgrade:** reminders and tracker (section 7).
4. **Lead capture (optional):** a "Want an accountant to handle MTD for you?" form for an accountant referral fee. Phase 2.

---

## 9. SEO pages (build with the tool)

Each page embeds the checker pre-filled for its persona and carries 600–1,000 words of genuinely useful explanation.

| URL | Target intent |
|---|---|
| /mtd-checker | making tax digital checker, do I need MTD |
| /mtd-30000-threshold-april-2027 | MTD £30k threshold |
| /mtd-20000-threshold-2028 | MTD £20,000 2028 |
| /mtd-for-landlords | MTD for landlords, jointly owned property |
| /mtd-side-hustle-employed | MTD if I have a job and a side business |
| /mtd-quarterly-deadlines-2027-28 | MTD quarterly update deadlines |
| /mtd-penalties-points | MTD penalty points £200 |
| /mtd-qualifying-income-explained | what counts as qualifying income |
| /mtd-exemptions | MTD exemption, digitally excluded |
| /best-mtd-software-sole-traders | best MTD software (affiliate page) |

Add FAQ schema on each page, and HowTo schema on the checklist.

---

## 10. Technical notes

- Client-side only: one React/Next component plus `mtd-rules.json`. No database for the free tier.
- Pro reminders use the existing SoleTraderHQ account system, plus a scheduled job and email/SMS. Build it in n8n or Make if the stack doesn't already have a scheduler.
- Analytics events: `check_started`, `result_state`, `ics_downloaded`, `software_click`, `pro_click`, plus the share URL.
- Mobile-first: most traffic will come from phones in January.
- Load in under 1 second, with no layout shift from ads.

---

## 11. Test cases (acceptance criteria)

| # | Inputs | Expected |
|---|---|---|
| 1 | SE 2024/25 £52,000 | In scope from 6 Apr 2026 ("now") |
| 2 | SE 2024/25 £45,000, 2025/26 £34,000 | In scope from 6 Apr 2027 |
| 3 | SE 2025/26 exactly £30,000, 2026/27 £21,000 | Not in for 2027; in from 6 Apr 2028 |
| 4 | SE £18,000 + rent £14,000 (2025/26) | £32,000 → in from 6 Apr 2027 (combined) |
| 5 | Rent £40,000, joint 50% | Qualifying £20,000 → **not** in scope for 2027; if 2026/27 is also £20,000 → not in 2028 (not over) |
| 6 | Salary £60,000 + SE £12,000 | Qualifying £12,000 → not yet; £8,000 under the 2028 threshold |
| 7 | SE £40,000 + "digitally excluded" ticked | "May be exempt" state, with link |
| 8 | Two businesses at £16,000 each (2025/26) | £32,000 → in from 6 Apr 2027 |
| 9 | "Neither" selected in Q1 | Not applicable, with explainer |
| 10 | Only a 2026/27 estimate of £25,000 entered | In from 6 Apr 2028, labelled "Estimated" |

The build is accepted when all 10 pass, the result renders on a 360px-wide screen, and every **[VERIFY]** item has been signed off against gov.uk with the date recorded in `mtd-rules.json`.

---

## 12. Launch plan

| When | What |
|---|---|
| Week 1 | Engine, config file, result screen, test cases. Fix the site-wide banner to 2026/27. |
| Week 2 | 4 priority SEO pages (checker, £30k, landlords, side hustle), affiliate cards, .ics files, analytics |
| By 5 Jan 2027 | Live. This catches the January Self Assessment rush when the £30k group is filing its 2025/26 return. |
| Feb 2027 | Pro reminders and tracker, remaining SEO pages |
| Apr 2027 | Review: traffic, affiliate clicks, Pro conversions. Refresh the deadline page for 2027/28. |

**Success metrics at 90 days:** 5,000 checks, a 10%+ click rate on software cards, and 1%+ of in-scope users starting Pro.

---

## Sources

- [HMRC: Find out if and when you need to use MTD for Income Tax](https://www.gov.uk/guidance/find-out-if-and-when-you-need-to-use-making-tax-digital-for-income-tax)
- [HMRC: Check when to sign up](https://www.gov.uk/guidance/check-when-to-sign-up-for-making-tax-digital-for-income-tax)
- [HMRC policy paper: £20,000 threshold from April 2028](https://www.gov.uk/government/publications/making-tax-digital-for-income-tax-self-assessment-reducing-the-mandation-threshold-from-30000-to-20000-from-april-2028)
- [HMRC: Use MTD for Income Tax](https://www.gov.uk/guidance/use-making-tax-digital-for-income-tax/introduction)
- [ICAEW: MTD IT FAQs](https://www.icaew.com/technical/tax/making-tax-digital/mtd-guidance/mtd-it-faqs)
- [ICAEW: Penalty regime becomes clearer (Mar 2026)](https://www.icaew.com/insights/tax-news/2026/mar-2026/penalty-regime-for-mtd-for-income-tax-becomes-clearer)
- [LITRG: When does MTD start for me](https://www.litrg.org.uk/tax-nic/making-tax-digital-income-tax/when-does-making-tax-digital-start-me)
