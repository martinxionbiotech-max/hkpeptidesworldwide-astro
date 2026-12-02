# HK Peptides — Content Quality & SEO Configuration Audit

Date: 2026-12-02  
Site: https://hkpeptides.net  
Repo: `/root/.openclaw/workspace/repos/hkpeptidesworldwide-astro`  
Scope: content quality and on-page SEO configuration only. Compliance, medical claims, advertising law and regulatory status are explicitly **out of scope**.

Supersedes the content/SEO portions of the 2026-11 audit. That audit's compliance findings are not reused here.

## 1. Scope and build

- Content collection: 165 Markdown files
  - 96 products
  - 36 pages
  - 29 blog posts
  - 4 pillars
- Build: 168 HTML pages; 167 sitemap URLs
- Build exit code: 0
- Markdown mirrors: 167
- No `_template.md` content files found

## 2. Executive summary

**Overall: content volume is strong; differentiation, authorship and internal-link architecture are weak.**

| Dimension | Result | Severity | Key number |
|---|---|---|---:|
| Duplication | **FAIL** | P0 | 15 product pairs ≥0.90 Jaccard; 589 reused sentences |
| AI / mechanical texture | **FAIL** | P1 | `comprehensive` 270 times across collections |
| Thin content | **FAIL** | P1 | 4 rendered pages under 300 words |
| Low-value / interchangeable copy | **FAIL** | P1 | 96 Product pages share one offer template |
| Missing editorial viewpoint | **FAIL** | P1 | 0/29 blog posts; 0/4 pillars; 7/96 products |
| Originality vs source corpus | **PARTIAL** | — | No source corpus available; only citation discipline assessed |
| SEO configuration | **FAIL** | P1 | 54 titles >60 chars; 24 orphan pages; 96 Product offers lack price |

## 3. Six-dimension detail

### 3.1 Duplication — FAIL / P0

Word counts:

```text
Products: n=96, min 363, mean 1,530, median 1,075, max 3,313
Pages:    n=36, min 0,   mean 1,333, median 1,658, max 2,466
Blog:     n=29, min 1,014, mean 2,058, median 2,124, max 3,256
Pillars:  n=4,  min 852, mean 3,367, median 3,908, max 4,801
```

Product-to-product 4-gram Jaccard:

```text
≥0.90:      15 pairs
0.70–0.90:   6 pairs
0.50–0.70:  86 pairs
0.30–0.50: 190 pairs
<0.30:   4,263 pairs
```

Exact 1.0 pairs include:

- `hgh-15-mg-recombinant-growth-hormone-research-usa` ↔ `hgh-40-mg-recombinant-growth-hormone-research-usa`
- `hgh-10-mg-recombinant-hormone-research-usa` ↔ `hgh-30-mg-recombinant-hormone-research-usa`
- `dsip-10-mg-research-peptide-usa` ↔ `dsip-5-mg-research-peptide-usa`

Unique-sentence word share:

```text
Mean 0.691 / median 0.791 / min 0.000
```

Lowest pages:

```text
0.000  pages/support-us.md
0.121  products/sermorelin-5-mg-biochemical-research-peptide.md
0.140  products/sermorelin-10-mg-molecular-research-peptides.md
0.202  products/hgh-10-mg-recombinant-hormone-research-usa.md
0.202  products/hgh-15-mg-recombinant-growth-hormone-research-usa.md
```

Cross-file reused sentences: **589**.

Top reuse includes product boilerplate repeated 25–29 times:

- signaling pathway sentences
- working-concentration sentences
- verification-protocol sentences
- stability and reconstitution sentences

By collection:

```text
Products: max Jaccard 1.000
Pages:    max Jaccard 0.437
Blog:     max Jaccard 0.179
Pillars:  max Jaccard 0.036
```

Blog and pillar bodies are substantially differentiated. The duplication problem is concentrated in products and, to a lesser degree, location/buy pages.

### 3.2 AI / mechanical texture — FAIL / P1

Pattern counts by collection:

```text
Products: comprehensive 193, However 23, Moreover 6
Blog:     comprehensive 67, In this article 9, seamless 4, However 5
Pages:    Moreover 129, important 15, However 4, not automatically 1
Pillars:  comprehensive 10
```

These are not isolated. Product and page collections repeat the same explanatory scaffolds and summary vocabulary. The mechanical texture is a symptom of template-first writing, not of individual sentence grammar.

### 3.3 Thin content — FAIL / P1

Rendered pages below 300 words:

```text
/support-us        39
/shop              74
/how-to-buy       283
/contact          294
```

Additional structural thinness:

- `/home` renders at roughly 239 words and is a separate orphan route.
- 3 product pages are under 400 words.
- 6 page-collection entries are under 400 words.

Blog and pillar body lengths pass comfortably.

### 3.4 Low-value / interchangeable copy — FAIL / P1

Empty-phrase hits:

```text
Pages:    professional/leading/trusted manufacturer 35; generic claims 31
Blog:     manufacturer phrases 12
Products: manufacturer phrases 1
Pillars:  high-quality phrases 4
```

The product collection is the main issue:

- 96 Product schemas
- 96 pages share one Offer template
- 96 Offer nodes have **no `price` or `priceSpecification.price`**
- 15 product pairs are near-duplicates at ≥0.90
- 86 further product pairs sit in the 0.50–0.70 band

This is enough to make many SKU pages function as catalog variants rather than independently useful product pages.

### 3.5 Missing editorial viewpoint — FAIL / P1

Opinion-pattern pages:

```text
Products: 7 / 96
Pages:    4 / 36
Blog:     0 / 29
Pillars:  0 / 4
```

Metadata gaps:

```text
Products: 96/96 no author, 96/96 no pubDate, 81/96 no Sources section
Pages:    36/36 no author, 36/36 no pubDate, 36/36 no Sources section
Blog:     0/29 missing author, 29/29 missing pubDate
Pillars:  1/4 missing author, 4/4 missing pubDate, 4/4 no Sources section
```

The site has an editorial voice in places, but it is not attached to a named author, a date, or a structured take. That weakens E-E-A-T and makes the blog/pillar layer look undated and unsigned.

### 3.6 Originality vs source corpus — PARTIAL

No source corpus for hkpeptides.net was available in the workspace. Therefore:

- Source-echo duplication cannot be measured.
- Originality is **not** certified.
- Only internal duplication and citation discipline were assessed.

Citation discipline:

```text
Blog Sources:    29/29 have a Sources/References section
Products:        15/96 have a Sources section
Pages:            0/36
Pillars:          0/4
```

The blog layer has a clear source habit. Product and page layers largely do not.

## 4. SEO configuration

### 4.1 Title and description

Site scan:

```text
Title >60 chars: 54
Description >160 chars: 1
Missing title/description/canonical: 0
Duplicate titles: none
Duplicate descriptions: none
```

Title-length breakdown:

```text
Blog:     27 / 29 over 60
Pillars:   4 / 4 over 60
Products: rendered titles commonly 63–69 due to “— HK Peptides Worldwide” suffix
Pages:    several static-page titles over 60
```

The frontmatter title may be short, but the rendered template suffix pushes many Product and Blog titles past 60 characters. This is a template-level SEO issue, not only a copy issue.

Examples:

```text
/blog/understanding-safety-discussions-around-peptides   140 chars
/blog/hgh-peptides-online                                 130 chars
/pillars/complete-guide-research-peptides                 121 chars
```

### 4.2 Canonicals, H1 and indexability

```text
Missing canonical: 0
H1 != 1: 0
Duplicate H1: OK
Noindex pages: 0
Sitemap URLs: 167
HTML pages: 168 (includes 404)
```

Canonical/H1 foundations are clean.

### 4.3 Orphan pages — P1

24 pages have no inbound internal links:

```text
/buy-bacteriostatic-water-in-usa
/buy-dsip-peptide-online
/buy-glp-3-peptide
/buy-peptide-onloine
/buy-retatrutide-online
/buy-retatrutide-peptide-in-utah
/buy-retatrutide-peptide-in-washington
/buy-tesamorelin-in-alabama
/buy-tesamorelin-in-maryland
/buy-tesamorelin-online
/hcg-peptide-online
/high-purity-research-peptides
/home
/order-peptides-in-usa
/peptides-shop
/pure-health-peptides-online
/retatrutide-peptide-in-indiana
/retatrutide-wholesale-price
/shop
/support-us
/transfer-a-peptide-from-pen-to-a-vial
/where-can-i-buy-peptides
/where-to-buy-hgh-peptides
/where-to-buy-peptides
```

This is a significant crawl-equity and discoverability problem, especially because `/home` is a separate route from `/`.

### 4.4 Structured data

Site scan:

```text
Product: 96
BlogPosting: 29
FAQPage: 30
BreadcrumbList: 164
CollectionPage: 2
WebSite: 1
Organization: 1
```

Critical issue:

```text
Product Offer nodes: 96
With price or priceSpecification.price: 0
```

A sample Product offer contains only:

```json
{
  "@type": "Offer",
  "url": "...",
  "availability": "https://schema.org/InStock",
  "itemCondition": "https://schema.org/NewCondition",
  "businessFunction": "https://schema.org/Sell",
  "seller": { ... }
}
```

That is an incomplete Product offer for rich-result purposes. It is an SEO configuration issue even though the commercial setup itself is out of scope.

### 4.5 Hreflang / robots / sitemap

```text
Hreflang pages: 167
Hreflang: en + x-default only
Sitemap: 167 URLs
Robots: sitemap declared; AI crawlers explicitly allowed
```

The English-only hreflang pair is redundant but not an error. The more material issue is the orphan set and incomplete Product offers.

## 5. Priority matrix

### P0

1. Break up the 15 product pairs at ≥0.90 Jaccard.
2. Replace the exact duplicate Product pages with genuinely distinct specifications, use cases and evidence sections.
3. Fix Product Offer schema: add a real price/priceSpecification or remove offers until a price exists.

### P1

4. Shorten rendered titles to ≤60 characters, especially Blog and Pillar titles.
5. Add inbound internal links to the 24 orphan pages.
6. Add author/date/source metadata to Product, Page and Pillar collections.
7. Reduce template sentences in Products; keep the product-specific mechanism and use case.
8. Raise `/support-us`, `/shop`, `/how-to-buy`, `/contact` above the thin-content threshold with real utility content.
9. Add a structured editorial stance to at least the pillar pages.

### P2

10. Reduce `comprehensive` and other summary-word repetition.
11. Add topic-specific internal links inside product body copy.
12. Audit generated title suffix logic globally.

## 6. Verified vs assumptions

Verified:

- File counts and word distributions from `src/content`.
- Jaccard, unique-sentence share and reused-sentence counts from the current corpus.
- Rendered title/description/H1/canonical/orphan/schema counts from `dist`.
- Product Offer fields from the built JSON-LD.
- Build exit code 0.

Assumptions / not verified:

- No external source corpus was available, so source-echo originality is not certified.
- Search rankings, impressions and CTR were not available.
- The commercial meaning of “price” is not evaluated; this report only assesses schema completeness and SEO configuration.
- Compliance, medical claims, advertising law and regulatory status are out of scope by request.

## 7. Conclusion

HK Peptides is **not thin**. It has a large body of English content, especially in Products and Pillars.

The actual quality problem is:

```text
high volume
→ templated product differentiation
→ weak authorship
→ weak internal-link architecture
→ incomplete Product schema
```

The blog layer is materially better than the product layer: lower duplication, stronger source habits, and more varied prose. The next improvement should focus on Products first, then the orphan/page layer, then title/schema cleanup.
