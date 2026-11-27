# 2027 Small Business & Private Practice Website Speed Benchmarks (Open Dataset)

Anonymized Google Lighthouse mobile lab speed benchmarks published by **[Mirin Research](https://mirin.com/research)** under **CC BY 4.0**.

- **Full Interactive Reports:**
  - [2027 Small Business Website Speed Benchmark (692 sites)](https://mirin.com/research/small-business-website-speed-benchmark-2027)
  - [The 2027 State of Private Practice Websites (170 therapist sites)](https://mirin.com/research/state-of-therapist-websites-2027)
- **Free Diagnostic Tools:**
  - [Therapist Website Grader](https://mirin.com/tools/therapist-website-grader) · [Contractor Website Audit](https://mirin.com/tools/contractor-website-audit) · [Med Spa Website Audit](https://mirin.com/tools/med-spa-website-audit) · [LocalBusiness Schema Generator](https://mirin.com/tools/local-business-schema-generator)

![2027 Small Business Speed Benchmark](https://mirin.com/research/charts/smb-speed-2027.png)

## Headline Findings (692 Small-Business Websites)

| Metric | 692 Small-Business Sample | 170 Therapist Websites |
| --- | ---: | ---: |
| Valid Lighthouse lab mobile LCP | 686 sites | 169 sites |
| **Median lab mobile LCP** | **8.13s** | **10.35s** |
| **Over 3.0s mobile LCP** | **92.9%** (637 of 686) | **97.0%** (164 of 169) |
| **Good (<= 2.5s)** | **3.5%** (24 sites) | **1.8%** (3 sites) |
| **Poor (> 4.0s)** | **83.7%** (574 sites) | **88.2%** (149 sites) |
| Median Lighthouse Performance | 57.0 / 100 | 56.0 / 100 |
| Median Lighthouse Accessibility | 91.5 / 100 | 94.0 / 100 |
| Median Lighthouse SEO | 92.0 / 100 | 92.0 / 100 |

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

| Industry Cohort | Sites | Median Lab Mobile LCP | Good (<= 2.5s) | Poor (> 4.0s) |
| --- | ---: | ---: | ---: | ---: |
| Private-practice therapists | 170 | 10.35s | 1.8% | 88.2% |
| Home services & contractors | 43 | 10.25s | 4.7% | 86.0% |
| Ecommerce & retail | 64 | 8.21s | 1.6% | 87.5% |
| Full benchmark sample | 692 | 8.13s | 3.5% | 83.7% |
| Photographers & studios | 16 | 6.24s | 0.0% | 80.0% |
| Coaches & consultants | 17 | 5.91s | 5.9% | 70.6% |

## Files in `data/`

- [`data/small-business-study-2027.json`](data/small-business-study-2027.json) — complete aggregated 692-site dataset
- [`data/therapist-study-2027.json`](data/therapist-study-2027.json) — complete aggregated 170-site private-practice dataset
- [`data/small-business-platforms-2027.csv`](data/small-business-platforms-2027.csv) — builder cohort table (692 sites)
- [`data/therapist-platforms-2027.csv`](data/therapist-platforms-2027.csv) — builder cohort table (170 therapy sites)
- [`data/cross-industry-lcp-2027.csv`](data/cross-industry-lcp-2027.csv) — five-vertical mobile LCP breakdown
- [`data/small-business-checks-2027.csv`](data/small-business-checks-2027.csv) & [`data/therapist-checks-2027.csv`](data/therapist-checks-2027.csv) — Lighthouse audit pass/fail rates

## Methodology & Privacy

- Every domain, URL, business name, and contact detail is stripped before aggregation.
- Deduplicated to one record per unique public hostname (latest completed evaluation).
- Single-run automated Google Lighthouse mobile lab evaluations (throttled mobile simulation), not 28-day Chrome UX Report (CrUX) real-user field Core Web Vitals.
- Minimum cohort floor of 10 unique domains per named builder and 15 per named industry.

## Citation (CC BY 4.0)

> Mirin Research (2026), *2027 Small Business Website Speed Benchmark* (692 sites) and *The 2027 State of Private Practice Websites* (170 therapist sites). https://mirin.com/research
