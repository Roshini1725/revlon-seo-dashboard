# Revlon — SEO & SEA Performance Dashboard

An interactive audit dashboard for revlon.com, built as part of our Digital Marketing Analytics module (MSc AI for Marketing Strategy, EPITA × EM Normandie, Paris).

We audited 5 page types using public tools — no internal GA4 or Search Console access — and put everything into a single HTML dashboard you can open in any browser.

---

## What's in it

The dashboard covers 11 sections:

- **Executive Summary** — the 6 things that stood out most, plus key domain metrics
- **Brand Overview** — what Revlon sells, who they're selling to, two buyer personas
- **Keyword Strategy** — where they rank, where they don't, and what's being missed
- **Technical SEO** — Core Web Vitals per page type, schema status, SSL check
- **On-Page SEO** — title tags, meta descriptions, alt text, broken links
- **Backlink Profile** — DR 72, 130K backlinks, 91% dofollow — context on what those numbers mean
- **Google Ads (SEA)** — campaign setup, ad strength, SEO/SEA keyword matrix
- **Social Media** — follower breakdown and what it means for search
- **Competitor Benchmark** — Revlon vs L'Oréal, Maybelline, NYX across content and technical dimensions
- **SWOT** — four-quadrant summary
- **Action Plan & KPIs** — 9 prioritised actions, a 90-day roadmap, and 6-month targets

---

## How to view it

Download `index.html` and open it in a browser. That's it — no build step, no server, no dependencies.

---

## Key findings

The technical foundation is actually solid — HTTPS, clean URLs, sitemap in place. The problems are mostly on the content and metadata side, and they're very fixable.

**The three biggest issues:**

1. **No meta descriptions on any page** — Google is writing its own snippets instead, which suppresses click-through rates. This is a copywriting task, not a dev task.

2. **CLS failing on every page** — the layout shifts as images and fonts load. All three page types we tested (Homepage, Hair Category, Lipstick Product) fail the 0.1 threshold. Fixing image dimensions in CSS would mostly solve this.

3. **No editorial content** — compared to L'Oréal, Maybelline, and NYX, Revlon has almost nothing in terms of tutorials, guides, or trend content. This is why they rank well for brand terms but miss out on how-to and product research queries.

**What's genuinely good:** DR 72 with 130K backlinks and 91% dofollow is a strong link profile. Facebook at 10.4M followers gives solid branded search signals. The site structure is clean and crawlable.

---

## Audit findings at a glance

| Area | Status | Priority |
|------|--------|----------|
| HTTPS / SSL | ✅ Pass | — |
| Sitemap & robots.txt | ✅ Pass | — |
| Meta descriptions | ❌ Missing on all pages | High |
| Core Web Vitals (CLS) | ❌ Failing everywhere | High |
| Image alt text | ❌ Many null/empty | High |
| Product schema | ❌ None on product pages | High |
| Broken inbound links | ⚠️ 137 found | Medium |
| Content hub | ❌ Doesn't exist | Strategic |
| Pinterest presence | ❌ ~1K followers | Strategic |

---

## Tools used

| What for | Tool |
|----------|------|
| Core Web Vitals | Google PageSpeed Insights |
| Schema / structured data | Google Rich Results Test |
| Page headings & structure | Web Developer browser extension |
| Backlink data | Ahrefs (free) |
| Broken links | Ahrefs Site Audit |
| SSL certificate | Browser certificate viewer |
| Competitor content review | Manual audit |
| Google Ads | Google Ads Campaign Draft (live account) |

---

## Files

```
revlon-seo-dashboard/
├── index.html    ← the full dashboard, single file
└── README.md
```

---

## Team

Harini Umashankar · Roshini Sureshkumar · Venkata Sai Rishi  
MSc AI for Marketing Strategy — EPITA × EM Normandie, Paris 2026

---

*All brand names are trademarks of their respective owners. This is an academic project using only publicly available data.*
