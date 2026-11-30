---
name: verkada-blog-post
description: Write and publish a Verkada product-update blog post on bluecapit.com (this Astro repo) from Verkada's official release notes at verkada.com/updates — researches the release, writes the post in the house format (Verkada Gold Partner logo, product-line sections, sales CTA, Learn More link), builds, commits, pushes, and confirms it is live. Use whenever Scott asks for a blog post, article, write-up, or recap about a Verkada release, product update, new Verkada products/features, or pastes a verkada.com/updates link — e.g. "write a blog about the new Verkada release", "do the February 2027 Verkada update post", "blog the latest Verkada features". Do NOT use for posts about other partners (Meter, spot.ai, Huntress, Coro) or for Verkada comparison/opinion pieces like "Verkada vs Avigilon".
---

# Verkada Product-Update Blog Post

Scott (the site owner, not a developer) publishes a post on the Blue Cap IT blog after each Verkada release. The posts drive sales leads: Blue Cap IT is a Verkada Gold Partner, so every post shows the partner logo, explains what's new in plain business terms, and ends by pushing readers to contact the sales team. This skill produces that post end to end and publishes it.

Explain what you're doing in plain English as you go — Scott reads along but doesn't read code.

## 1. Pick the release and ask the one question up front

Figure out which release to cover:
- If Scott names a release or pastes a link, use that.
- Otherwise list `src/content/blog/verkada-*-product-update.md` to see which releases already have posts, then fetch `https://www.verkada.com/updates/?category=general-product-updates&page=1` and take the newest release that has no post yet. If every listed release is already covered, tell Scott and stop.

Then ask Scott this before writing anything, so the rest of the run can go unattended:

> Should this post include the "Tired of Managing the Network?" section promoting Blue Cap IT's Meter Network as a Service offering?

## 2. Research the release from the full announcement

Fetch the release's own page (e.g. `https://www.verkada.com/updates/october-2026-product-updates/`), not just the listing — the listing only has one-line previews. Collect, per product line: product names and model numbers, key specs, and every availability note (main software release date, anything "available later", beta / private beta, region limits, compliance certifications, end-of-sale / end-of-life dates).

Accuracy matters more than polish here: this is a partner's product information published under Blue Cap IT's name. Only state what Verkada's announcement says. Don't invent prices, ship dates, specs, or benefits Verkada didn't claim. Framing like "a strong fit for parking lots" is fine; new facts are not. If a detail is unclear, leave it out rather than guess.

## 3. Write the post

**File:** `src/content/blog/verkada-<month>-<year>-product-update.md`, using Verkada's own name for the release (Verkada's "October 2026" release is `verkada-october-2026-product-update.md` even if it was announced in September).

**Frontmatter** (the blog's schema requires all four):

```
---
title: "Verkada <Month Year> Product Update: <3–5 headline items> & More"
description: "<One or two sentences, roughly 200–300 characters, naming the biggest items.>"
date: "<today, YYYY-MM-DD>"
author: "Blue Cap IT"
---
```

**First line after the frontmatter** — the Verkada Gold Partner logo linked to the Verkada page, exactly:

```
<a href="../verkada.html"><img src="/images/verkada-partner.webp" alt="Verkada Gold Partner" style="max-height:50px;width:auto;margin-bottom:2rem;" width="1600" height="226" fetchpriority="high" /></a>
```

**Body:**
1. An intro paragraph: the release, its software release date, and the two or three biggest headlines.
2. One `##` section per product line Verkada covered, in roughly this order when present: brand-new product lines first, then Cameras, Alarms, Access Control, Intercom, Command, Workplace, Connectivity, Sensors, and anything else. Use a short descriptive subtitle (e.g. `## Alarms: A Panel for Smaller Sites & Fire Alarm Monitoring`).
3. Within a section, give headline hardware/features their own `###` subsection with a short paragraph; group smaller items as bullets. Bold product names and model numbers. Mark beta or later-availability items inline (e.g. *(Available end of May)*, "launching as a private beta").
4. Call out end-of-sale / end-of-life notices in their own `### Heads-Up: ...` subsection — these are sales opportunities, so say what customers should do.
5. Write for business owners and facilities/IT managers, not engineers: say what a feature is *for* in a phrase ("useful for loading docks", "ideal for multi-tenant lobbies").
6. Link to Blue Cap IT's own pages where a section matches one. Pages that exist: `../cameras.html`, `../alarms.html`, `../access-control.html`, `../intercom.html`, `../command.html`, `../command-connector.html`, `../workplace.html`, `../sensors.html`, `../connectivity.html`, `../verkada.html`, `../naas.html`, `../meter.html`, `../contact.html`. Don't link to pages not on this list without checking `src/pages/` first.

**Closing**, after a `---` divider:

- Optionally (only if Scott said yes in step 1) a short "Which of these updates matter most for your business?" section with 3–4 questions aimed at likely buyers (e.g. "Still on Classic Alarms?"), ending with a sentence that Blue Cap IT as a Verkada Gold Partner can help evaluate, design, install, and support.
- If Scott said yes to the Network as a Service section, include it here, then another `---`. Base it on the section in `src/content/blog/verkada-may-2026-product-update.md` (heading "Tired of Managing the Network Underneath All This Technology?"), and tie its first paragraph to this release's network-hungry items.
- Always end with this call to action (keep the contact details exact; the last bullet is the required Learn More link):

```
## Want to Learn More About the Verkada Update?

As an official **Verkada Gold Partner**, Blue Cap IT can help you take full advantage of every feature in this release — <one clause naming 2–3 headline items from this release>.

**Reach out to the Blue Cap IT Sales Team today** to discuss how these new capabilities can work for your organization:

- **Phone:** [(410) 858-4031](tel:4108584031)
- **Email:** [info@bluecapit.com](mailto:info@bluecapit.com)
- **Online:** [Contact Us](../contact.html)
- **Learn More:** [Explore All Verkada Products](../verkada.html)
```

The "which updates matter" section is the best-converting part of a post, so include it by default. Skip it only if the release is too small to say anything useful.

## 4. Check it builds and the links work

From the repo root:

```bash
npm run build
```

The build must finish with "Complete!" and no errors, and `dist/blog/<slug>.html` must exist. Then confirm every internal link in the post points at a built page:

```bash
for l in $(grep -o '\.\./[a-z-]*\.html' src/content/blog/<slug>.md | sort -u); do f="dist/${l#../}"; [ -f "$f" ] && echo "ok $l" || echo "MISSING $l"; done
```

Fix anything that fails before going further.

## 5. Publish

Scott chose to have this skill publish automatically: asking for a Verkada post is his explicit approval to commit and push *that post*. That covers the post only. If something else needs changing (layout, other pages), stop and ask as usual.

Stage only the new post. Leave any other uncommitted files in the repo, like `brand/` or `email-campaigns/`, alone:

```bash
git add src/content/blog/<slug>.md
git commit -m "Add Verkada <Month Year> product update blog post" -m "<one line listing the headline items>" -m "Co-Authored-By: <the attribution line from the current session's instructions>"
git push
```

If the push fails (for example, someone else pushed first), don't force it. Run `git pull --rebase`, then push again. If that fails too, explain what happened to Scott.

## 6. Confirm it's live

Netlify usually takes **up to about 10 minutes** to publish after a push. GitHub doesn't show Netlify's progress, so poll the live site in the background, and add a cache-busting query so you don't get an old cached copy:

```bash
for i in $(seq 1 90); do c=$(curl -s -o /dev/null -w "%{http_code}" "https://bluecapit.com/blog/<slug>.html?n=$i"); [ "$c" = "200" ] && { echo "LIVE after ~$((i*10))s"; curl -s "https://bluecapit.com/blog.html?n=$i" | grep -c "<slug>"; exit 0; }; sleep 10; done; echo "Not live after 15 minutes"
```

While it runs, tell Scott it's been pushed and you're waiting for Netlify. Don't call it a problem before about 15 minutes. If it's still not live after that, send him to **app.netlify.com → Deploys** and ask him to tell you whether the top entry says Building, Failed (copy the error text), or isn't listed (click **Trigger deploy → Deploy site**).

## 7. Report back

Keep it short and in plain English:
- the live link
- the title, and a few bullets on what the post covers
- whether it's showing on the blog listing page
- anything you deliberately left out or weren't sure of (for example, a feature Verkada described too vaguely to include)
