# Plain-English Email Deliverability Checker: build spec

**Owner:** Joseph, Prime Automate Systems
**Version:** 1.0, 15 December 2026
**Build target:** 1 week with an AI coding agent
**Working name:** "Why Are My Emails Going to Spam?" Hosted at primeautomate…/email-check, or on its own domain (to be decided).

---

## 1. The job it does

A business owner types in their domain (e.g. `smithplumbing.co.uk`) and gets a traffic-light report, in plain English, on whether their email is set up so that Gmail, Yahoo and Outlook will trust it. Each problem comes with the exact fix for the provider they actually use (Google Workspace, Microsoft 365, Zoho, GoDaddy, 123-reg, Squarespace, Wix and so on).

**Why now.** Since February 2024, Google and Yahoo require every sender to authenticate with SPF or DKIM. Bulk senders (around 5,000+ a day to Gmail) need SPF, DKIM and DMARC with alignment, plus one-click unsubscribe. Microsoft brought in similar rules for Outlook.com in May 2025. Small businesses with half-configured domains are seeing quotes and invoices land in spam, and they don't know why.

**Competition.** MxToolbox, EasyDMARC, dmarcian and Google's own Check MX all exist, but they speak to IT people. The gap is: *"Explain it to a plumber, and tell me exactly which button to press in my 123-reg account."*

**One-line promise:** "Find out in 10 seconds why your emails land in spam, and how to fix it yourself."

---

## 2. Ground rules

1. **No AI in the checks.** Every result comes from DNS records and fixed rules. Plain-English wording comes from templates written once and checked once.
2. **No server needed for the free check.** Lookups go from the browser to public DNS-over-HTTPS endpoints. Both of these return JSON and allow browser requests:
   - `https://dns.google/resolve?name=…&type=TXT`
   - `https://cloudflare-dns.com/dns-query?name=…&type=TXT` with header `accept: application/dns-json`
3. **Read-only and public data only.** It never sends an email or asks for a login.
4. **Honest limits.** Where it can't know something (e.g. a DKIM selector it couldn't find), it says "couldn't confirm", not "fail".

---

## 3. Checks (version 1)

| # | Check | How | Pass / Warn / Fail logic |
|---|---|---|---|
| 1 | **MX records** | `MX` lookup | Fail: none. Pass: present. Also detects the provider from the hostname (e.g. `aspmx.l.google.com` = Google Workspace, `*.mail.protection.outlook.com` = Microsoft 365, `mx.zoho.eu` = Zoho) |
| 2 | **SPF exists** | `TXT` at the root, starting `v=spf1` | Fail: none. Fail: more than one SPF record (a common mistake) |
| 3 | **SPF ending** | Parse the `all` mechanism | Pass: `-all` or `~all`. Warn: `?all`. **Fail: `+all`** (allows anyone to send as you) |
| 4 | **SPF lookup count** | Recursively count `include`, `a`, `mx`, `ptr`, `exists` and `redirect` | Fail: more than 10 DNS lookups (permerror). Warn: 8–10 |
| 5 | **SPF covers the mail provider** | Is the detected provider's include present (e.g. `_spf.google.com`, `spf.protection.outlook.com`)? | Warn if missing |
| 6 | **DKIM** | Try common selectors at `selector._domainkey.domain`: `google`, `selector1`, `selector2` (Microsoft), `k1`, `k2`, `k3` (Mailchimp), `s1`, `s2` (SendGrid), `zoho`, `zmail`, `default`, `dkim`, `mail`, `smtp`, `mxvault`, `protonmail`, `fm1`, `fm2`, `fm3` | Pass: a valid `p=` key found. Warn: "couldn't confirm"; ask "Which email service do you use?" and test that provider's selector. Fail: the selector exists but `p=` is empty (revoked) |
| 7 | **DMARC exists** | `TXT` at `_dmarc.domain` | Fail: none. Fail: syntax error, or more than one record |
| 8 | **DMARC policy** | Parse `p=`, `sp=` and `pct=` | Pass: `quarantine` or `reject`. Warn: `none` (enough for the Google/Yahoo minimum but doesn't protect you). Warn: `pct` below 100 |
| 9 | **DMARC reporting** | Is `rua=` present? | Warn if missing: "You're flying blind." |
| 10 | **Website / email mismatch** | Compare the domain they typed with a typed "address you send from" (optional field) | Warn if they send from Gmail or Hotmail addresses for a business: "Customers trust you@yourbusiness.co.uk more." |

**Version 2 (Pro or later):** MTA-STS and TLS-RPT records, a BIMI record, blacklist checks (these need a server, because Spamhaus blocks queries from public resolvers), and a mail-tester style "send us a test email" check of the headers.

---

## 4. Scoring and result screen

- **Score out of 100:** MX 10, SPF 30 (checks 2–5), DKIM 25, DMARC 35 (checks 7–9). Any **Fail** caps the grade at C.
- **Grade with headline:**
  - A (90+): "Your email is set up properly."
  - B (75–89): "Mostly fine, a couple of quick wins."
  - C (50–74): "Some of your emails are likely landing in spam."
  - D/F (below 50): "Gmail and Outlook will treat a lot of your mail as suspicious."
- **Each check row** shows a traffic light, a one-line plain-English verdict and an expand arrow, which opens:
  1. **What this means** (2 sentences, no jargon)
  2. **Why it matters for you:** "Your quotes and invoices may go to spam."
  3. **How to fix it in [detected provider + detected DNS host]:** numbered click-by-click steps
  4. **The exact record to paste**, generated for their domain, with a copy button. For example, a suggested starting DMARC record: `v=DMARC1; p=none; rua=mailto:dmarc@theirdomain.co.uk`, with advice to move to `quarantine` after 2–4 weeks of clean reports.
  5. **Technical detail** (raw record), collapsed, for their IT person
- **DNS host detection:** an `NS` lookup identifies where they edit records (Cloudflare, GoDaddy, 123-reg, IONOS, Namecheap, Wix, Squarespace, Fasthosts, Krystal). Fix guides are written per host. Ship 8 host guides × 3 mail providers at launch.

**CTAs below the report:**
- "Fix it yourself": the guides above (free)
- **"Want us to fix it? £[X] fixed price, done in 48 hours"**: Prime Automate's done-for-you service (booking or payment link)
- "Email me this report": captures name and email for the Prime Automate CRM (PECR/UK GDPR consent)

---

## 5. Free versus Pro

| Feature | Free | Pro (£4.99/month, or bundled with a Prime Automate care plan) |
|---|---|---|
| Full check, score, fix guides | ✓ | ✓ |
| Shareable report link | ✓ | ✓ |
| Weekly re-check and email alert when something breaks (e.g. a new tool overwrote the SPF record) | – | ✓ |
| Multiple domains (agencies, people with several businesses) | 1 | 10 |
| DMARC report digest in plain English (needs a server to receive `rua` reports) | – | ✓ |
| Blacklist monitoring | – | ✓ |
| White-label PDF for agencies | – | Later |

**Revenue order:** done-for-you fixes (Prime Automate) first, then Pro monitoring, then affiliates (Google Workspace and Microsoft 365 resellers, Zoho, a DMARC service), then AdSense on the guide pages only.

---

## 6. SEO pages (build with the tool)

| URL | Intent |
|---|---|
| /email-check | email deliverability checker, why are my emails going to spam |
| /spf-record-checker | SPF checker, SPF too many DNS lookups |
| /dmarc-checker | DMARC checker, DMARC record generator |
| /dkim-checker | DKIM checker, DKIM selector |
| /emails-going-to-spam-gmail | why my emails go to spam in Gmail |
| /emails-going-to-junk-outlook | Outlook junk folder business email |
| /google-yahoo-sender-requirements | Google/Yahoo bulk sender rules |
| /setup/123-reg-dmarc (one page per host × record type) | "add DMARC record 123-reg", "GoDaddy SPF record" |

The per-host setup pages are the long-tail goldmine: low competition, exact intent, and each one ends with the "we'll fix it" CTA.

---

## 7. Technical notes

- **Free tier:** a client-side app (Next/React) with a DNS-over-HTTPS fetch layer, a rules engine in TypeScript, and fix templates in JSON/Markdown
- **Rate-limit politely:** debounce lookups and cap them at 40 per check
- **Pro tier:** a small server, or Supabase plus a scheduled function, for weekly re-checks and alerts. DMARC `rua` ingestion goes to a dedicated mailbox and a parser (phase 2).
- **Analytics events:** `check_run`, `grade`, `provider_detected`, `host_detected`, `fix_expanded`, `dfy_clicked`, `report_emailed`
- **Prospecting reuse:** the same engine can run in bulk over the local-client-finder list (an internal script, not public). "Your email setup scores D; here's the report" is a strong, specific cold-outreach opener.

---

## 8. Test cases

| # | Domain setup | Expected |
|---|---|---|
| 1 | Google Workspace, SPF `include:_spf.google.com ~all`, DKIM `google`, DMARC `p=reject` with rua | Grade A |
| 2 | Two separate `v=spf1` records | SPF Fail, grade capped at C |
| 3 | SPF ending `+all` | Fail, with the "anyone can send as you" explanation |
| 4 | SPF with 12 nested lookups | Fail: lookup count, and lists the includes to remove or flatten |
| 5 | No DMARC | Fail, with a generated `p=none` starter record |
| 6 | DMARC `p=none`, no rua | Two warnings, grade B or C |
| 7 | DKIM selector not in the list | "Couldn't confirm", prompts for the provider, no Fail |
| 8 | Domain with no MX | Fail, with "This domain can't receive email" |
| 9 | Non-existent domain | Clean error: "We couldn't find that domain. Check the spelling." |
| 10 | Microsoft 365 on GoDaddy DNS | Provider = Microsoft 365, host = GoDaddy; fix steps are the GoDaddy-specific ones |

The build is accepted when all 10 pass, a check completes in under 3 seconds on 4G, and it renders cleanly on a 360px-wide screen.

---

## 9. Decisions you need to make before the build

1. **Domain:** host it under Prime Automate (lead flow) or on a standalone domain (better for SEO and resale value). I recommend Prime Automate for the first 6 months, because you need the leads more than a separate brand.
2. **Done-for-you price.** I suggest a £149–£249 fixed fee, and that the fixes are written as a delivery SOP so an AI agent with DNS access can do most of the work.
3. **Which 8 DNS hosts to write guides for first.** Pull them from the NS records of your local prospect list.
