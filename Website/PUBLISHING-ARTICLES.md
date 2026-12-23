# Where articles live and how to publish them

> **The short version:** the articles do **not** live in this website. They
> live in the **backend** — the press repo at `GenZ-Coop/press` — and the
> website reads them from the press API. To see articles on the site, the
> website must run the **`master` branch** (see `BRANCHES-AND-DEPLOYS.md`).

---

## 1. Where everything lives

| What | Where | Notes |
| --- | --- | --- |
| **Article files** | `GenZ-Coop/press/content/stories/<slug>.en.md` + `<slug>.am.md` | Always a pair: English + Amharic. The site lists a story only when both exist. |
| **Homepage cover** | `GenZ-Coop/press/content/person-of-the-week.md` | One file. The `slug:` must match a story file. |
| **"Also this week"** | `GenZ-Coop/press/content/also-this-week.md` | One file. Change only the `slug:` line. |
| **Recommendations** | `GenZ-Coop/press/content/recommendations.md` | `lead`, `recommend`, `explore` lists + per-story lists. |
| **Story images** | CloudFront → S3 bucket `genz-posts-794038230436-eu-central-1-an` under `December2026/` (`https://deqt9oflnv9qw.cloudfront.net/December2026/...`) | The story's frontmatter points at the full URL. No image files are stored in the website repo. |
| **Magazine issues** | `GenZ-Coop/press/content/magazines/<YYYY-MM>.md` + the cover image in the same folder | The press serves `/v1/magazines` and `/v1/magazines/<slug>/cover`. The homepage shelf fetches from the press; local covers are proxied through `/api/magazines/cover?slug=...`. |
| **The press API** | `GenZ-Coop/press` (Rust) → `/v1/stories`, `/v1/week`, `/v1/curation`, `/v1/magazines` | The website fetches from here. There is no article code or database in the website. |
| **Legal pages & cookie copy** | The press `legal_documents` table (edit via the GenZ admin) | Not files, after the first-boot import. |

---

## 2. Anatomy of an article

Two files, same slug. Example from the corpus
(`press/content/stories/blen-mekonnen-bana.en.md`):

```markdown
---
publishDate: '2026-11-09'
title: 'Blén built the label before she released the songs'
description: 'Blén Mekonnen, 27, co-founded Bana Records in Addis Ababa and sings on @blenmusiq.'
excerpt: 'She graduated in computer engineering in 2020 and spent the next years building Bana Records. The debut EP is Sèkèn. She posts as @blenmusiq.'
image: 'https://deqt9oflnv9qw.cloudfront.net/December2026/blen-mekonnen.jpg'
portrait: 'https://deqt9oflnv9qw.cloudfront.net/December2026/blen-mekonnen.jpg'
imageAlt: 'Blén, photographed for her OkayAfrica profile'
portraitAlt: 'Blén in a coin headpiece'
desk: music            # food | fashion | music | startups | design | shops | services | culture
country: ET            # ISO code — this pins the story on the world map
mediaHref: 'https://www.instagram.com/blenmusiq/'   # optional clip/profile link
writer: 'Zee D.'                                            # article byline
writerRole: 'Founder and Editor, GenZ 4 Real'                    # role shown with the byline
writerSocial: 'https://www.instagram.com/zee_d__/'             # writer's social media link
writerBio: 'Zee D. is the founder and editor of GenZ 4 Real, a free press desk for Gen Z business owners.'
profileName: 'Bana Records'                         # business profile card at the end of the article
profileFounder: 'Blén Mekonnen'
profileLocation: 'Addis Ababa, Ethiopia'
profileNote: 'Follower counts as of 8 December 2026.'   # optional note under the facts
profileLinks: ['Website|https://banarecords.com', 'Instagram|https://www.instagram.com/blenmusiq/']
tags: [music, black-owned]                          # identity-circle tags live here
---

Body: 4–7 short paragraphs. What they built, what it cost, one real quote
from the interview, and where to find them (linked handles). Keep the grain:
their culture, their city, their words.
```

Slug format: `owner-firstname-business` (`blen-mekonnen-bana`,
`danawit-alema-dann`). Lowercase letters, digits, and single dashes only —
the press rejects anything else.

---

## 3. Publishing checklist (per story)

1. **Consent is logged** — owner said yes, draft approved, photos cleared
   (see the consent tracker in `GenZ-4-Real-Playbook.md` §2–3).
2. Write `stories/<slug>.en.md` **and** `stories/<slug>.am.md` (a real
   translation, not a stub).
3. Upload the images to S3 (`genz-posts-794038230436-eu-central-1-an`,
   `December2026/`) and point `image` and `portrait` in the frontmatter at
   their full `https://deqt9oflnv9qw.cloudfront.net/...` URLs. Do not add
   image files to `Website/app/public/`. Write `imageAlt` for every
   image — never "photo of".
4. Keep the writer profile in the frontmatter: `writer`, `writerRole`,
   `writerSocial`, and `writerBio`. The byline and writer card on the story
   page read from these fields.
5. Keep the business profile in the frontmatter too: `profileName`,
   `profileFounder`, `profileLocation`, and `profileLinks`. `profileLinks` is a
   list of `Label|https://...` pairs (or `mailto:`). Add `profileNote` when
   there is a caveat such as a follower-count date. The website renders the
   same card layout at the end of every article; do not repeat a
   `## Business Profile` section in the body.
6. Set `publishDate` to the day it should appear.
7. If they are the cover: edit `person-of-the-week.md` (match the `slug`).
   Optionally add them to `recommendations.md`.
8. **Commit and push the press repo** — its own workflow builds and ships the
   backend. The site picks the story up from the press API automatically.
9. **The website must be running `master`** — the `coming-soon` branch has no
   article layer at all (see `BRANCHES-AND-DEPLOYS.md`).
10. Promote with the matching post from `First-100-Social-Posts.md`.
11. Update the consent tracker: status → `published`.

---

## 3b. Publishing a monthly magazine issue

Magazine issues live in the press content folder, not in the website:

1. Create `press/content/magazines/<YYYY-MM>.md` with a catchy issue title and
   the buy link when it is ready:

```markdown
---
month: '2026-12'
title: 'Built From Scratch'
description: 'One line shown under the cover on the homepage shelf.'
cover: '2026-12.jpg'
coverAlt: 'Cover of the December 2026 issue of GenZ 4 Real magazine'
buyHref: 'https://checkout.example.com/2026-12'
buyLabel: 'Buy this issue'
---
```

2. Put the cover image in the same folder (`press/content/magazines/2026-12.jpg`).
   `cover` may also be a full `https://` URL when the image is hosted elsewhere.
3. Commit and push the press repo. The press lists the issue at `/v1/magazines`
   and serves its cover at `/v1/magazines/<slug>/cover`; the homepage shelf
   picks it up automatically, newest `month` first.
4. Leave `buyHref` empty until checkout is ready; the shelf then shows
   "Coming soon" instead of a buy button.

---

## 4. Editing or unpublishing a live article

- **Edit:** change the markdown file in `press/content/stories/`, commit,
  push. The press reloads the content folder automatically (it watches the
  directory) — the site reflects it on the next request.
- **Unpublish:** delete **both** files (`<slug>.en.md` and `<slug>.am.md`),
  commit, push. The story disappears from every list and its URL answers
  404. If they were the cover, update `person-of-the-week.md` too.
- **Remove on request:** same as unpublishing — and do it without argument.
  That is the desk's standing promise.

---

## 5. The newsletter

- Subscribers confirm through the press (`/v1/subscribe` → confirmation mail).
  Nothing is sent before they confirm.
- The weekly briefing is sent from the press admin (`POST /v1/send`, needs
  `PRESS_KEY`). Use `mode: rehearse` first, check it, then send.
- Send Saturday morning. Subject formula:
  `This week's desks: [headline 1] + [headline 2]`.

---

## 6. Where NOT to touch

- `Website/app/src/lib/press/stories.ts` — on `master` this fetches from the
  press; on `coming-soon` it is an empty stub. Content never goes in here.
- `Website/app/public/images/people/` on `coming-soon` — deleted on purpose.
  People images return only with the story layer on `master`.
- The website never stores articles locally — adding a `.md` file anywhere in
  `Website/app` does nothing.
