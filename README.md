# Website Speed by Industry & Therapy Mobile Benchmarks (Open Dataset)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24695956.svg)](https://doi.org/10.5281/zenodo.24695956) · [Figshare Mirror (`10.6084/m9.figshare.35165569`)](https://doi.org/10.6084/m9.figshare.35165569) · [Harvard Dataverse (`10.7910/DVN/PYR1PS`)](https://doi.org/10.7910/DVN/PYR1PS)

Anonymized Google Lighthouse mobile lab speed, accessibility, readability, and crawlability benchmark datasets published by **[Mirin Research](https://mirin.com/research)** under **CC BY 4.0**.

- **Interactive Studies:**
  - [Which Small-Business Industries Have the Slowest Websites? (692 sites)](https://mirin.com/research/small-business-website-speed-benchmark-2027)
  - [The 10-Second Waiting Room: Why Therapy Websites Lose Mobile Clients (170 sites)](https://mirin.com/research/state-of-therapist-websites-2027)
  - [9 Website Platforms, Tested Live (406 sites)](https://mirin.com/research/website-builder-benchmarks-2027) ([open dataset](https://github.com/mirinlabs/website-builder-benchmarks-2027))
  - [Can AI Search Actually Read Local Websites? (1,063 sites)](https://mirin.com/research/local-business-ai-search-readability-2027) ([open dataset](https://github.com/mirinlabs/ai-search-readability-benchmark-2027))
- **Downloadable Open Data:** CSV and JSON files in [`data/`](data/) (no login, no API key, CC BY 4.0)

![2027 Small Business Speed Benchmark](https://mirin.com/research/charts/smb-speed-2027.png)

## Headline Findings

Across 692 unique public small-business websites audited between January 31 and November 25, 2026 (686 with valid Lighthouse mobile LCP):

| Metric | 692 Small-Business Sample | 170 Therapist Websites | 43 Contractor Websites |
| --- | ---: | ---: | ---: |
| Valid Lighthouse lab mobile LCP | 686 sites | 169 sites | 43 sites |
| **Median lab mobile LCP** | **8.13s** | **10.35s** | **10.25s** |
| **Over 3.0s mobile LCP** | **92.9%** (637 of 686) | **97.0%** (164 of 169) | **90.7%** |
| **Good (<= 2.5s)** | **3.5%** (24 sites) | **1.8%** (3 sites) | **4.7%** |
| **Needs Improvement (2.5s–4.0s)** | **12.8%** (88 sites) | **10.1%** (17 sites) | **9.3%** |
| **Poor (> 4.0s)** | **83.7%** (574 sites) | **88.2%** (149 sites) | **86.0%** |
| **Readability fail (contrast/font)** | **58.3%** (n = 688) | **56.2%** (n = 169) | **72.1%** (n = 43) |
| Median Lighthouse Performance | 57.0 / 100 | 56.0 / 100 | 60.0 / 100 |
| Median Lighthouse Accessibility | 91.5 / 100 | 94.0 / 100 | 90.0 / 100 |
| Median Lighthouse SEO | 92.0 / 100 | 92.0 / 100 | 92.0 / 100 |

Key takeaways:

- **Mobile speed cliff across builders:** Only **3.5%** (24 of 686) of sampled small-business sites met Google's 2.5s Good lab LCP threshold; **83.7%** (574 sites) exceeded 4.0s.
- **Therapists & contractors both crossed 10 seconds:** Private-practice therapists (n = 170, **10.35s** median LCP, 97.0% over 3.0s, only 1.8% Good) and home services & contractors (n = 43, **10.25s** median LCP, 90.7% over 3.0s, 86.0% Poor) trailed coaches (5.91s) and photographers (6.24s) by roughly 4 seconds.
- **Contractors recorded the highest readability failure rate:** **72.1%** of sampled contractor websites failed Lighthouse color-contrast and font-size audits, compared with 58.3% across the full sample and 56.2% for therapists.
- **Builder cohort gap:** Every sampled Squarespace site with LCP data (84 of 84 overall; 57 of 57 therapist sites) loaded over 3.0s, with a **14.00s** overall median lab mobile LCP (47.0 median Lighthouse performance).

## Platform Medians (692-Site Sample, Named Cohorts n >= 10)

| Platform | Sites | Median Lab Mobile LCP | Over 3.0s | Median LH Perf |
| --- | ---: | ---: | ---: | ---: |
| Squarespace | 86 (84 LCP) | 14.00s | 100.0% | 47.0 |
| Custom | 30 | 8.64s | 90.0% | 64.5 |
| WordPress | 135 | 8.48s | 92.6% | 59.0 |
| Unknown / CDN-masked | 342 (338 LCP) | 7.36s | 90.2% | 61.0 |
| Wix | 58 | 6.54s | 98.3% | 63.5 |
| Shopify | 25 | 6.16s | 96.0% | 62.0 |
| Other | 16 | 5.69s | 93.8% | 63.5 |

![Cross-Industry Mobile Speed Benchmark](https://mirin.com/research/charts/smb-verticals-2027.png)

## Cross-Industry Vertical Medians (n >= 15)

| Industry Cohort | Sites | Median Lab Mobile LCP | Over 3.0s | Good (<= 2.5s) | Poor (> 4.0s) | Readability Fail |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Private-practice therapists | 170 | 10.35s | 97.0% | 1.8% | 88.2% | 56.2% |
| Home services & contractors | 43 | 10.25s | 90.7% | 4.7% | 86.0% | **72.1%** |
| Ecommerce & retail | 64 | 8.21s | 95.3% | 1.6% | 87.5% | 64.1% |
| Full benchmark sample | 692 | 8.13s | 92.9% | 3.5% | 83.7% | 58.3% |
| Photographers & studios | 16 | 6.24s | 100.0% | 0.0% | 80.0% | 18.8% |
| Coaches & consultants | 17 | 5.91s | 82.4% | 5.9% | 70.6% | 47.1% |

## Files in `data/` & Schema

- [`data/small-business-study-2027.json`](data/small-business-study-2027.json) — complete aggregated 692-site benchmark dataset (metadata, LCP tiers, builder cohorts, Lighthouse audit checks, methodology)
- [`data/therapist-study-2027.json`](data/therapist-study-2027.json) — complete aggregated 170-site private-practice dataset
- [`data/small-business-platforms-2027.csv`](data/small-business-platforms-2027.csv) — builder cohort medians for the 692-site sample (`platform`, `sites`, `lcpSites`, `medianPerfScore`, `medianMobileLcpSec`, `slowMobileCount`, `slowMobilePct`)
- [`data/therapist-platforms-2027.csv`](data/therapist-platforms-2027.csv) — builder cohort medians for the 170-site therapist sample (same columns)
- [`data/cross-industry-lcp-2027.csv`](data/cross-industry-lcp-2027.csv) — five-vertical plus full-sample breakdown (`key`, `label`, `sites`, `lcpSites`, `medianPerfScore`, `p25PerfScore`, `p75PerfScore`, `medianAccessibilityScore`, `medianSeoScore`, `medianMobileLcpSec`, `slowMobilePct`, `goodLcpPct`, `needsImprovementLcpPct`, `poorLcpPct`, `readabilityFailPct`)
- [`data/small-business-checks-2027.csv`](data/small-business-checks-2027.csv) & [`data/therapist-checks-2027.csv`](data/therapist-checks-2027.csv) — pass/fail rates for Lighthouse speed, mobile, readability, crawlability, and HTTPS audits (`key`, `label`, `rule`, `sampleSize`, `passPct`, `failPct`)

Embeddable chart PNGs (1200x630, CC BY 4.0): [`smb-speed-2027.png`](https://mirin.com/research/charts/smb-speed-2027.png) · [`smb-verticals-2027.png`](https://mirin.com/research/charts/smb-verticals-2027.png) · [`therapist-speed-2027.png`](https://mirin.com/research/charts/therapist-speed-2027.png) · [`therapist-platforms-2027.png`](https://mirin.com/research/charts/therapist-platforms-2027.png)

## Methodology, Privacy & Limitations

- **Anonymization & deduplication:** Every domain, URL, business name, and contact detail is stripped before aggregation. Each unique public hostname is counted once (latest completed evaluation), excluding internal test domains, directory profiles, sales outreach runs, and non-public hosts.
- **LCP source:** All 686 small-business (and 169 therapist) LCP measurements come directly from Google Lighthouse's `largest-contentful-paint` audit (zero browser-navigation fallbacks). On transient mobile API errors, the pipeline can retry using Lighthouse desktop strategy.
- **Cohort floors:** Minimum cohort floor of 10 unique domains per named builder (smaller platforms folded into `Other`) and 15 per named industry.
- **Important caveats:**
  1. *Lab vs. field data:* Single-run Lighthouse lab runs simulate throttled mobile devices and are stricter than Google's 28-day Chrome UX Report (CrUX) real-user field Core Web Vitals (LCP, INP, CLS), where pass rates are typically higher.
  2. *Sampling bias:* Benchmarks draw from businesses that ran a free website audit rather than a random census of all small businesses, which may skew toward owners already evaluating a redesign or speed improvement.

## Companion Free Browser Tools & Auditors

All tools at **[mirin.com/tools](https://mirin.com/tools)** are free to use without an account:

- **Structured Data & Local SEO:** [LocalBusiness JSON-LD Schema Generator](https://mirin.com/tools/local-business-schema-generator) (100% browser-local JSON-LD builder with service areas, hours, booking actions, and `sameAs` links)
- **Med Spa & Aesthetics:** [Med Spa Treatment Menu & Pricing Builder](https://mirin.com/tools/med-spa-menu-generator) (mobile-ready HTML menu + `OfferCatalog` JSON-LD) · [Med Spa Website Audit](https://mirin.com/tools/med-spa-website-audit)
- **Home Services & Contractors:** [Contractor Website Audit](https://mirin.com/tools/contractor-website-audit)
- **Private-Practice Therapists:** [Therapist Website Grader](https://mirin.com/tools/therapist-website-grader) · [Good Faith Estimate Generator](https://mirin.com/tools/good-faith-estimate-generator) (No Surprises Act plain-text & HTML notice) · [Therapist Website Bio Generator](https://mirin.com/tools/therapist-bio-generator)
- **Planning & Migration:** [3-Year Website Cost Calculator](https://mirin.com/tools/website-cost-calculator) · [Website Switch & SEO Checklist](https://mirin.com/tools/website-switch-checklist)

## Citation (CC BY 4.0)

> Mirin Research (2026), *Which Small-Business Industries Have the Slowest Websites?* (692 sites) and *The 10-Second Waiting Room: Why Therapy Websites Lose Mobile Clients* (170 therapist sites). https://mirin.com/research
