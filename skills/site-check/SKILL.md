---
name: site-check
description: Pre-launch check of a website, landing page or SaaS for being found and convincing visitors - SEO basics (page titles, meta descriptions, robots.txt, sitemap, social share images, internal links, alt text, structured data), calls to action, reviews, FAQ, case studies, 404 and thank-you pages, analytics, consent, loading speed. Use before putting a site online, or when the user asks "is my site ready?", "why does nobody find it?" or "why don't visitors sign up?". Audits first, fixes on request. For security and production readiness use launch-check instead.
argument-hint: "[folder or url] [search|trust|pages|measure...]"
---

# site-check

Say what will stop people from finding this site, or from acting once they are on it. Every verdict needs evidence.

## Rules

- **Audit only.** Change nothing until the user asks for fixes.
- **Never invent proof.** No made-up reviews, ratings, client logos, case studies, team photos, figures or delivery promises, not even as placeholders that could ship. Ask the user for real ones; with none, leave the section out.
- **Arguments** narrow the check to a folder or URL, or to groups (`search`, `trust`, `pages`, `measure`). No argument: the whole public site, all groups.

## Method

1. Say what the site is (SaaS, showcase site, local business, shop), who it is for, and the one action a visitor should take. Ask if it is not clear.
2. List the public pages. Pages behind a login are out of scope.
3. Check the code and, when it runs, the rendered pages: what a crawler receives can differ from the source. Check visibility on a phone-sized screen too.
4. Give each check a verdict: **Fail** (cite the page or `file:line`), **Pass** (cite the proof), **Unverified** (needs an outside account or the live site; say where to look), **N/A** (does not fit this kind of site; say why).

## Checks

### search
1. **Unique title** on every public page. Each page meant to be found targets one search a visitor would actually type, and its title and main heading say it.
2. **Unique meta description** on every public page.
3. **`robots.txt`** present and not blocking pages that should be found; no leftover `noindex`.
4. **`sitemap.xml`** lists the public pages.
5. **Internal links:** every page is reachable by a real link, none broken. The link text says where it goes, never just "click here" or "read more".
6. **Breadcrumb** when the site is more than two levels deep.
7. **Alt text** on meaningful images, empty on decorative ones.
8. **Social share image** and title (Open Graph) on the pages people share.
9. **Structured data** that fits the site and matches what the page shows. Local business markup only for a business with a place or service area.

### trust
10. **Clear call to action** visible without scrolling, saying what happens next.
11. **Call to action kept in reach on mobile** (sticky) on long pages, without covering content.
12. **Real customer reviews.** Reviews, ratings, figures and promises already on the site trace back to a real source the owner can show: ask for it, and fail the ones with none.
13. **Case study** or concrete example of a result.
14. **Real photo** of the team or founder.
15. **Rights to content:** photos, illustrations, icons, fonts, video and music are the owner's or licensed for this use. No proof in the project: Unverified, naming the files.
16. **FAQ** answering what stops a visitor (price, cancellation, data, delay).
17. **Response or delivery time** stated, and one the owner can keep.

### pages
18. **Custom 404** with a way back, returning a real 404 status.
19. **Thank-you page** or clear confirmation after a form, saying what happens next.
20. **Map and directions,** for a business people visit.
21. **Legal pages** linked from every page: privacy policy, legal notice where required, terms of use for a service, and when something is sold, terms of sale with withdrawal and refund rights. They describe what the site really does: never invent company details, and flag them for review by someone qualified.

### measure
22. **Analytics** records visits and the main action.
23. **Consent** collected before non-essential trackers load, where the law requires it (EU, UK), with a cookie policy listing them. Third-party embeds (video, maps, external fonts, chat widgets) count too: none sets a non-essential tracker before consent, and the policies name them. Only strictly necessary cookies: no banner needed. This is a checklist, not legal advice.
24. **Loading speed** on a phone: measure it (Lighthouse or similar), note heavy images and blocking scripts.
25. **Google Search Console and Bing Webmaster Tools** set up and the sitemap submitted.

## Report

In the language of the conversation, readable by someone who has not read the code.

1. Two or three sentences: is it ready, and what to fix first.
2. Failures, most useful to fix first: **Blocker** (cannot be found, or the visitor cannot act), **Important**, **Minor**. Each one: what the visitor or search engine gets today, the fix, page or `file:line`.
3. **Unverified:** one line each, with where to check.
4. **Passed** and **N/A:** one line each.

State what was not covered. For accessibility only alt text is checked here: say so, and point to `ux-fix a11y`. Do not promise rankings, traffic or sales.

Then offer to fix, blockers first. For a deeper SEO audit, point to a dedicated SEO skill if one is installed.
