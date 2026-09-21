# Specter Automations — SEO

## Read this first: what these files do and don't do

`sitemap.xml` and `robots.txt` help Google **find and crawl** your site.
They do **not** affect ranking. A sitemap is a table of contents, not a vote.

Ranking #1 for **"Specter Automations"** is very achievable — brand-name
searches are the easiest to win, because almost nobody else is competing for
your exact business name. But it comes from the steps in *"What actually gets
you to #1"* below, not from these two files.

Realistic expectation: with Search Console submitted and a Google Business
Profile live, a distinctive brand name like yours usually ranks first for its
own name within **1–4 weeks**. Nothing here makes it instant.

---

## 1. The one thing that will silently kill your ranking

Every URL in these files points to `https://specterautomations.in`.

If you deploy to a GitHub Pages URL (e.g. `https://you.github.io/specter/`)
and leave them as-is, you are telling Google:

> "Don't rank this page. The real one lives at specterautomations.in."

Google will obey. Your new site will not rank at all.

**So pick one:**

- **Using specterautomations.in** (recommended) — change nothing. Point the
  domain at GitHub Pages (add a `CNAME` file containing
  `specterautomations.in`) and everything already lines up.
- **Staying on github.io** — find-and-replace `https://specterautomations.in`
  with your real URL in **four places**: `index.html` (canonical, `og:url`,
  `og:image`, `twitter:image`, and every `"@id"`/`"url"` in the JSON-LD),
  `sitemap.xml`, and `robots.txt`.

**Never run both at once.** Two live copies of the same site compete with each
other and split whatever authority you build. If the old site is being
replaced, take it down or 301-redirect it to the new one.

---

## 2. What's already done

| Item | Status |
|---|---|
| Title + meta description | Brand-first, service keywords included |
| Canonical URL | Set |
| `robots` meta | `index, follow`, large image previews enabled |
| Open Graph + Twitter | Full set, with a real 1200×630 image |
| `og-image.png` | Generated, on-brand |
| `logo.png` | 512×512, referenced in structured data |
| JSON-LD | Organization, WebSite, WebPage, ProfessionalService — validated |
| Service catalog | All 6 services marked up individually |
| Phone + email | In structured data and crawlable HTML |
| `sitemap.xml` | With `lastmod` and image entry, validated |
| `robots.txt` | Allows all crawlers incl. AI crawlers, points to sitemap |
| Semantic HTML | One `h1`, four `h2`, ten `h3` |
| No-JS fallback | Services + contact readable without JavaScript |
| Mobile-friendly | Verified at 320–1920px |
| Speed | ~54 kB gzipped, no images on load, no blocking scripts |

---

## 3. What actually gets you to #1 — in priority order

### a) Google Search Console — do this first, it's the biggest lever
1. Go to `search.google.com/search-console`
2. Add your property, verify (DNS record, or upload an HTML file)
3. **URL Inspection → paste your URL → Request Indexing** ← this is what makes
   Google come *now* rather than whenever it feels like it
4. **Sitemaps → submit** `sitemap.xml`

Without this, you're waiting to be discovered. With it, you're usually indexed
within days.

### b) Google Business Profile — the single best move for a brand search
`business.google.com` — free. This is what produces the big panel on the right
of the results page with your phone number and hours. For a brand-name search
it very often *is* the #1 result.

You'll need a business category, service area, your phone number and hours.
Verification is usually by phone or postcard.

### c) Get your name consistent everywhere
Google confirms a business is real by seeing the same details repeated across
the web. Use the **exact same** spelling, phone and email on:

- LinkedIn company page
- Instagram / X / Facebook business profiles
- JustDial, IndiaMART, Sulekha (high-trust in India)
- Any directory in your industry

Then add those profile URLs to the `sameAs` array in the JSON-LD — it tells
Google those accounts are you. There's a commented placeholder ready for it.

### d) Earn a few real links
Even 3–5 links from real sites (a client's site crediting you, a directory, a
local business association) move a brand term a lot. Ask clients whose systems
you built to link to you — that's the most natural link you'll ever get.

### e) Use your own domain
A `github.io` subdomain can rank, but `specterautomations.in` is far stronger
for a brand search and looks legitimate to customers. If you own it, use it.

---

## 4. The honest limitation of a one-page site

This site is a single page. That's great for your **brand name** and fine for
a general "AI automation" impression — but it caps you for service searches
like *"WhatsApp automation for clinics"* or *"NFC loyalty system India"*.

Google ranks **pages**, not sites. One page can realistically rank well for
one topic. To compete for service terms you eventually need one real page per
service, each with genuine detail — and case studies of work you've actually
done (the dental booking bot, the NFC loyalty system) are the highest-value
pages you could add, because nobody else can write them.

That's a later project, not a blocker. Ship this first.

---

## 5. After you deploy — verify it worked

| Check | Where |
|---|---|
| Sitemap loads | `yourdomain/sitemap.xml` |
| Robots loads | `yourdomain/robots.txt` |
| Structured data valid | `search.google.com/test/rich-results` |
| Social preview | `opengraph.xyz` — paste your URL |
| Mobile-friendly | Search Console → Page Experience |
| Speed | `pagespeed.web.dev` |
| Indexed yet? | Search `site:specterautomations.in` in Google |

That last one is the real test. If `site:` shows nothing after a week, the
page isn't indexed — go back to step 3a.
