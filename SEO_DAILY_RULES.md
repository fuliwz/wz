# Daily SEO publishing rules

## Site and repository
- Repository: `fuliwz/wz`
- Branch: `main`
- Production origin: `https://kuaiboavdianyingwang.top/`
- Site name: 快播电影网.
- The homepage uses a content-aggregation layout; do not create a traditional category navigation unless explicitly requested.
- Use this exact origin for canonical URLs, sitemap entries, and internal absolute links.
- Every HTML page, including the homepage and each generated article, must include `<script src="/js/tj.js" defer></script>` in the `<head>` so the site-wide tracking script is consistently loaded. Do not duplicate the tag. The `/js/tj.js` asset must be deployed at the site root path `js/tj.js`; do not invent or replace its tracking code.
- Never publish `wz.example`, GitHub Pages URLs, or `*.pages.dev` URLs as canonical.

## Daily workflow
1. Read `seo-keywords-queue.json` from the current main branch.
2. Randomly select 1 or 2 distinct entries from `pending`. Do not select a keyword already published.
3. Before drafting, verify what the keyword refers to. For film titles, confirm the title, release year, region, and basic credits where available. Do not invent facts. For brand/navigation terms, write a neutral identification or search-intent explainer; never impersonate the brand, claim official affiliation, or fabricate an official access URL.
4. Write a useful, original Chinese article that fully satisfies the likely search intent. Prefer concrete film facts, plot premise without spoilers, genre, cast/crew when verified, release context, viewing guidance, and related recommendations. Avoid keyword stuffing, spun/repetitive paragraphs, fake reviews, fake availability, fake streaming links, and thin doorway pages.
5. Adult-category terms may only produce non-graphic editorial/catalogue information about lawful content featuring consenting adults, with clear 18+ classification and age-gating language. Do not generate explicit sexual descriptions. Reject and retain terms involving minors or age ambiguity, coercion, non-consent, sexual violence, voyeurism/hidden cameras, incest/exploitation, leaked private material, or other illegal content.
6. If the term is ambiguous, unsafe, brand-misleading, or cannot be supported with verified information, skip it and leave it in `pending`. Do not force publication to meet a daily quota.
7. Create a static article at `articles/<safe-ascii-slug>/index.html`. Include a unique title, meta description, canonical URL, one H1, useful H2 sections, publication date, the site-wide `/js/tj.js` script reference, and links back to the homepage and other real articles. Keep mobile-friendly HTML and accessible markup.
8. Add a concise link card for the new article to the homepage's “最新影视文章” section. Add the article URL to `sitemap.xml` using the exact production origin.
9. Validate HTML structure, canonical URL, internal links, title/description, and that the article is not a duplicate of an existing page.
10. Only after the article file, homepage link, and sitemap update are all successfully committed to `main`, remove exactly the corresponding keyword object(s) from `pending` and append them to `published` with article path and publication date. Commit the queue update after the content commit. If any content commit or validation fails, do not remove the keyword.
11. Report the keyword(s), article URL(s), commit SHA(s), remaining queue count, and any skipped terms. Never claim publication until GitHub confirms the commit.

## Content quality
- One keyword is not automatically one page if it duplicates the intent of an existing article. If intent overlaps, improve/link the existing page and keep the keyword in the queue or mark it as merged with a documented target; do not create near-duplicate pages.
- Target comprehensive but readable content; length must follow the topic, not a fixed word count.
- Use descriptive Chinese headings and natural keyword placement. Include related terms only where relevant.
- No fabricated search-volume claims, ratings, rankings, cast lists, release dates, legal availability, or user reviews.
- Use structured data only when every field is accurate and visible on the page.
- Do not use cloaking, hidden text, doorway pages, scraped duplicate content, or deceptive redirects.
