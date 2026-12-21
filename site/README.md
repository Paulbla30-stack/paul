# heartbeat-framework.org: the mirror and the build

Paul, 27 September 2026: "Roll the new pages in." Paul, 21 December 2026: "Bring repo up to date."

- `live/` is an untouched mirror of the site as served on **21 December 2026**: 50 pages and the 404 page, plus the stylesheet, script, fonts, images, sitemap, `robots.txt`, `llms.txt` and the feed. Cloudflare's challenge script is left in, as served. `_headers` and `_redirects` are kept from the 27 September mirror: the site does not serve them as files, and the security headers and the `/framework` redirect it sends on 21 December match them.
- `release/` is what `python3 site/build.py` builds from `live/`, and checks. On the 21 December mirror it is the mirror with the challenge script stripped, file for file: nothing is waiting to be published.
- `../docs/site-drafts-2026-09-27/README.md` explains every privacy-page change and its source. The drafts there are the September record; where the site has moved on since, `live/` is the newer text.

## 21 December 2026: brought up to date with the live site

The 27 September roll-in is live: the Advisory, Mission and Moat pages, the corrected privacy page, the consent-aware analytics loader, the opt-out link in every footer, the contact form's privacy line and enquiry prefill, the argument page's Moat link, and the founder page's "The framework is not for sale — my time is" line. When it was published is not known from here: the site sends no Last-Modified date.

The site had also changed after the 27 September build, and those changes are now in `live/`:

1. **Mobile menu, every page.** Mission, Sovereignty, The story and Privacy are full menu links; only `llms.txt` stays in the small line.
2. **`style.css`.** The menu becomes the burger at 1080 px and below, and the open menu scrolls on its own (`overscroll-behavior: contain`).
3. **`site.js`.** Opening the menu scrolls it back to the top.
4. **Founder page.** A sentence on the leadership roles that followed nursing, and a new section, "How it began" (`/founder/#why`).
5. **Argument page.** The closing paragraph now says the estate was published between July and September 2026 from two years' work, and links to the founder page's "How it began".

`build.py` was changed so that it is safe to run on a mirror that already has the roll-in. Run unchanged on the 21 December mirror, it reported 0 problems but would have put the privacy line, the prefill script and the Moat paragraph in twice, and replaced the four pages the site already serves with their September drafts, bringing back the old menu. Now a page the mirror serves is never replaced by its draft, nothing is inserted twice, and the check fails if the privacy line, the prefill script or the Moat paragraph appears other than once.

## What the build changes

On the 27 September mirror it made these changes; on the 21 December mirror each is already made, so it only strips the challenge script.

1. **Analytics.** The plain Cloudflare analytics tag on every page becomes the consent-aware loader. The opt-out on the privacy page therefore works site-wide, and Global Privacy Control is honoured.
2. **New pages.** It adds `/privacy/` (corrected), `/mission/`, `/moat/` and `/advisory/`, from the drafts, when the mirror does not already serve them.
3. **Navigation.** Mission goes first in the footer's About column and in the mobile menu; Advisory goes between Founder and Contact. Every footer gets "Visit counting: opt out".
4. **Links.** The contact form gets a privacy link and the enquiry prefill, and the argument page links to the Moat.
5. **Indexes.** The sitemap and `llms.txt` list the new pages.
6. **Challenge script removed.** Cloudflare's edge-injected challenge script is stripped. It is not part of the site.

## Checked

21 December 2026:

- Every page in the live sitemap (50) returned HTTP 200, and a missing page returned the 404 page with HTTP 404. `/framework` returns 301 to `/instruments/`. On the home page, the seven security headers sent, the Content-Security-Policy included, match `_headers`.
- `build.py`: 51 pages checked, 0 problems; 0 `[CONFIRM]` markers on the privacy page.
- `release/` against the live site, with the challenge script stripped from both: 66 files the same, 0 different, 0 missing.
- `build.py` run twice gives the same `release/`.
- The new checks, run on what the unchanged `build.py` made from the 21 December mirror, report the three duplications.
- Every served page has exactly one `beacon.min.js`, inside the consent-aware loader, so the served pages show no second, automatically injected beacon.
- Not checked on 21 December: a browser run of the pages, the opt-out, the contact form sending, and who published the site or when.

27 September 2026:

- `build.py`: 49 pages, 0 problems.
- Chromium, at 1280 px and 375 px, on the home, privacy, mission, moat, contact and argument pages: no script errors and no sideways scroll.
- The opt-out: the box is ticked by default, unticking stores `off`, and the next page then loads no analytics.

## Before publishing (Paul): where the 27 September list stands

1. The privacy page's `[CONFIRM]` markers: the live privacy page has none.
2. The 12-month enquiry retention and the "999 / NHS 111" line: both are on the live privacy page, whose text matches the September draft apart from the menus and footer.
3. Web Analytics as the manual snippet, not automatic injection: the served pages show one beacon each, inside the loader. The Cloudflare setting itself was not seen from here.
4. Publishing: the site was published outside this repo. A change made on the site directly needs the mirror taken again, as on 21 December, or the next build from this repo will not have it.

## Not changed, but worth knowing

The live argument page still says "Seven registered predictions". The drafts' checks counted eleven across the estate: four in The Cultural Safety Case, four in The Second Pair of Hands and three in After the Machine. That is Paul's call; it was out of scope for this roll-in and for the 21 December update.
