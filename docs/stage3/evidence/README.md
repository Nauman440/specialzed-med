# Stage 3 closeout evidence: live checks (December 22, 2026)

These checks ran against the live production site, https://www.specialized-med.com/, which was deployed on **December 17, 2026**. The response headers confirm that date (`Last-Modified: Thu, 17 Dec 2026 12:55 GMT`).

## Files

| File | What it shows |
|---|---|
| `live-url-checks.csv` | One row for each of the 11 landing pages plus 6 support pages. Each row has: HTTPS status, X-Robots-Tag, meta robots, declared canonical, self-canonical check, sitemap inclusion and lastmod, title, H1, JSON-LD parse result, schema types, FAQ count, VideoObject and ImageObject. |
| `faq-schema-vs-visible.csv` | Every FAQPage question in the schema, checked against the visible page text (question and answer). |
| `internal-links.csv` | Every internal link on the 17 pages, with its source, target, location (main or header/footer), target HTTP status, redirect, and whether the target uses a non-canonical form. |
| `images.csv` | Every `<img>`: src, alt, loading, fetchpriority, width/height and format. |
| `scripts-and-styles.csv` | Every script and stylesheet, with its position and whether it is render-blocking. |
| `summary.json` | Machine-readable totals for all of the above. |

## Results

**Crawl setup (plan pages 14, 59–61)**
- All 17 URLs return **200 over HTTPS**.
- Every page declares itself as canonical, appears in `sitemap.xml`, and has no noindex.
- `robots.txt` disallows only `/cgi-bin/`, `/admin/`, `/login/` and `/tmp/`, and lists the sitemap.

**Schema**
- JSON-LD parses on all 17 pages.
- The 11 landing pages carry **105 FAQ items**.
- All 105 questions and answers are present in the visible page text.

**Internal links**
- The pages link to 20 unique internal targets: 0 broken, 0 redirecting and 0 non-canonical. Every target is an `https://www.` `.html` URL.

**Legacy Equipment address**

| Requested URL | Result |
|---|---|
| `https://www.specialized-med.com/services/equipment/` | 301 → `https://www.specialized-med.com/services/equipment.html` |
| `https://www.specialized-med.com/services/equipment` | 301 → same |
| `https://specialized-med.com/services/equipment.html` | 301 → same (www canonical) |
| `http://…` | 301 to HTTPS. HSTS is on (`max-age=31536000`). |

**Images**
- Every `<img>` has an `alt` attribute; decorative images use `alt=""`.
- Hero images use eager loading with `fetchpriority="high"`; 69 below-the-fold images are lazy-loaded.
- The images without a `loading` attribute are the header logo and small inline SVG/PNG icons.
- Photos and screenshots are WebP or compressed JPG. The remaining PNGs are small icons and badges (the location icon and the HIPAA badge).
- Counts across the 17 pages: 94 SVG, 48 JPG, 39 PNG, 34 WebP.

**Render-blocking resources**
- Only first-party CSS (minified, Brotli/gzip, cached for 1 year with `?v=` hashes) and the Google Fonts stylesheet on Services and Contact.
- No render-blocking JavaScript: GTM and Clarity load lazily, after 12 s or the first interaction.

## Sitemap dates

The live sitemap showed November 30 / December 1 for the landing pages, as the client noted. The repository's `sitemap.xml` now sets `lastmod` to **2026-12-17**, the production deploy date, for the 15 pages with significant Stage 3 content changes:

- the 11 landing pages;
- Services, FAQ, Equipment and Clinical Stories.

The homepage, Contact and Privacy pages received only footer or tracking changes, so their dates were left alone. The homepage is also protected, and was not edited beyond the shared footer.

**Action:** upload the updated `sitemap.xml` to production, then resubmit it in Google Search Console and in Bing.

## Lighthouse (lab test, run from a cloud container against the live site, December 22)

| Page | Mobile perf | Mobile LCP | Desktop perf | Desktop LCP | CLS | TBT | A11y | Best practices | SEO |
|---|---|---|---|---|---|---|---|---|---|
| Homepage (read-only) | 84 | 3.7 s | 99 | 0.8 s | 0 | 0 ms | 100 | 96 | 100 |
| Services | 84 | 3.8 s | 67* | 3.1 s | 0 | 0 ms | 100 | 96 | 100 |
| 24–48 Hour Holter | 93 | 2.6 s | 98 | 1.0 s | 0 | 0 ms | 100 | 96 | 100 |
| Mobile Cardiac Telemetry | 94 | 2.5 s | 97 | 1.1 s | 0 | 0 ms | 100 | 96 | 100 |
| Post-TAVR | 89 | 3.3 s | 71* | 2.7 s | 0 | 0 ms | 100 | 96 | 100 |

\* These desktop runs scored lower than the mobile runs of the same page. Their first paint was slow (2.5–2.8 s against about 0.8 s elsewhere), which points to network latency through the test container, not to the pages. The PageSpeed Insights runs from Google Search Console or pagespeed.web.dev are the figures of record. Attach those screenshots.

**Before and after:** the Services LCP fell from 7.9 s to 4.1 s in the earlier lab run when the PNG hero was converted to WebP (see the closeout packet, section 9).

## Still needed from Google and Specialized Medical accounts (cannot be produced from the code)

- **Search Console:**
  - 28-day U.S. baseline for each page and its queries;
  - URL Inspection live test and request indexing for each URL;
  - Google-selected canonical after recrawl;
  - sitemap submission result;
  - query-by-page exports for "extended holter monitor/monitoring", "ambulatory cardiac monitoring services" and "Advanced Cardiac Monitoring" (protected homepage);
  - any legacy `.jsp` data.
- **Rich Results Test / Schema.org validator:** one saved result for each URL.
- **GA4 DebugView:** a test submission on each form, with the `generate_lead` event and its timestamp. This needs the GTM tags published in container GTM-T2JLQJ7R and connected to GA4 G-CW12T1PCQC.
- **Clarity:** a recording screenshot, if Clarity is approved.
- **Approvals:**
  - approver and date for each brief;
  - de-identification confirmation for the Post-TAVR ECG image;
  - written approval for any paid recurring cost.
