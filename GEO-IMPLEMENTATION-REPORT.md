# GEO implementation report — GM Deal Advisory

Date: 2026-12-17  
Repository: https://github.com/Murad422/gm-advisory-site  
Branch: `geo/brand-foundation-2026-12-17`  
Current public host: https://gm-deal-advisory.onrender.com/

## Findings in the source before changes

1. The homepage and English page primarily positioned the site around valuation and M&A. The requested identity, **Business Architect & M&A Advisor**, was not consistently represented in page titles, hero copy or service descriptions.
2. The Person structured data used a LinkedIn URL different from the LinkedIn URL supplied by the owner.
3. The sitemap only listed the Russian and English homepages and had an old last-modified date of 2026-07-31.
4. The robots.txt allowed all crawlers generically but did not explicitly name OAI-SearchBot, PerplexityBot, Google-Extended, Googlebot or Bingbot.
5. The homepage had a combined metric for 300+ companies advised. That number was not part of the current project brief and conflicted with other historical descriptions of the owner's client count, so the metric was replaced with the supplied advisory start year (2018) rather than repeated without reconciliation.
6. The repository already contained English and Russian static HTML pages, CSS, a photo, a sitemap and an IndexNow key file. No build framework was required for the changes below.

## Implemented on this branch

- Unified Russian and English homepage titles, descriptions, Open Graph fields and visible positioning around Business Architect & M&A Advisor.
- Updated the LinkedIn profile URL to the URL supplied by the owner.
- Rebuilt homepage JSON-LD as a linked graph of Person, Organization, WebSite, WebPage and FAQPage entities.
- Added a dedicated Russian and English About page with ProfilePage / Person structured data.
- Added dedicated Russian and English landing pages for Business Architecture, M&A Advisory and Business Valuation.
- Added a fifth service card for Business Architecture on both homepages.
- Updated the 40M+ wording to describe cumulative deal and advisory experience, rather than completed deal volume alone.
- Added responsive styles for the new expert pages.
- Updated robots.txt to explicitly allow OAI-SearchBot, PerplexityBot, Perplexity-User, Googlebot, Google-Extended and Bingbot.
- Expanded sitemap.xml to include all 10 language-specific URLs with reciprocal hreflang references and lastmod 2026-12-17.
- Added llms.txt as a concise machine-readable guide to the site's identity, official pages and scope of public claims.

## Important limits

- `llms.txt` is an informational convention, not a ranking or indexing guarantee.
- robots.txt is a crawl preference, not an access-control mechanism. It does not force a search engine or AI service to index or recommend a site.
- Google-Extended is a product token that controls certain Gemini-related grounding/training uses. It is not a separate crawler and does not improve Google Search ranking.
- No custom domain was supplied, so canonical URLs remain on the current Render host.
- The live Render host could not be fetched from the current web inspection route. Repository source has been inspected, but live deployment and HTTP response codes remain to be verified after deployment.
- Google Search Console, Bing Webmaster Tools, Render deployment settings, analytics accounts and server logs were not available through this repository connection.

## Owner verification required before relying on the public case claims

The existing homepage contains specific case values and outcome statements (including car fleet, clinic, restaurant, ValueUp and other examples). These were preserved rather than invented or silently rewritten. Before treating them as public evidence, verify that:
- each case is authorized for publication, even when anonymized;
- each valuation range, revenue figure and outcome has a supporting workpaper;
- each statement distinguishes an indicative valuation from an agreed or completed transaction;
- all currency and reporting dates are clear;
- any growth or uplift claim has a documented baseline and measurement period.

The homepage's education, language, media and experience claims should also be checked against supporting records.

## Post-deployment checklist

1. Confirm the Render deployment completed and the 10 URLs return HTTP 200.
2. Check each URL's canonical, hreflang and rendered HTML.
3. Test JSON-LD with Schema.org Validator and Google Rich Results Test. ProfilePage eligibility depends on Google's content and technical guidelines; markup alone does not guarantee a rich result.
4. Submit the refreshed sitemap in Google Search Console and Bing Webmaster Tools.
5. Inspect the About page and core service pages in Google URL Inspection.
6. Run a clean-session 45-query baseline across ChatGPT Search, Perplexity and Gemini; repeat monthly.
7. Add a first-party custom domain when selected and owned; then update canonical URLs, sitemap, robots.txt and structured data consistently and configure 301 redirects.
