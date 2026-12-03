# Branches and deploys — which site is live, and what ships from where

> **The one-line rule:** `coming-soon` is what ships right now (a small site,
> no articles, no people). `master` is the full site with the article layer —
> it deploys **only when you say so**. Articles themselves are edited in the
> press backend either way (see `PUBLISHING-ARTICLES.md`).

---

## 1. The two website branches

| | `coming-soon` | `master` |
| --- | --- | --- |
| **What it is** | The holding page: mission, eight desks, map (empty), socials, newsletter, contact | The full press: stories, person of the week, search, recommendations, photos |
| **Article layer** | **Removed entirely.** `src/lib/press/stories.ts` is a stub with zero press calls, zero URL building, zero slugs resolved — nothing to traverse | Full story fetching from the press API |
| **People / photos** | None. `public/images/people/` and `public/images/press/` are deleted; contact and donate pages are text-only | Photos return with the stories |
| **Deploys** | **Automatic** — every push to `coming-soon` builds and ships | **Manual** — pushes do nothing; deploy from the Actions page, or restore the push trigger |
| **Workflow trigger** | `branches: [coming-soon]` | `workflow_dispatch` only (the restore line is commented in the file) |
| **Story URLs** | Answer with the not-found page | Render the article |

Both branches carry the **identical security layer** — structured error
details, injection and traversal guards, the origin allowlist, no
`console`/`debugger` (lint + compiled out + `scripts/check-no-debug.mjs` gate).
All 25 security-critical files are byte-identical between them, so switching
branches can never drop a fix.

---

## 2. What ships from where

| You change… | You push… | What happens |
| --- | --- | --- |
| An article, the cover, curation | `GenZ-Coop/press` repo | Press CI builds and redeploys the **backend**; the site serves the new content immediately |
| A site feature / bug fix | `Website/app` → **`master`** | Nothing deploys until you run the workflow by hand — then the full site ships |
| The holding page (copy, icons, layout) | `Website/app` → **`coming-soon`** | Deploys automatically; the live site updates in ~3 minutes |

---

## 3. Publishing articles — the master requirement

Articles can only be **published to a site running `master`**:

1. Add the story pair to `GenZ-Coop/press/content/stories/` (see
   `PUBLISHING-ARTICLES.md` for the exact format and checklist).
2. Push the press repo (backend redeploys itself).
3. Put the website on `master`:
   - either run **Actions → Build and deploy → Run workflow** on `master`
     (one-off deploy), or
   - restore the push trigger in
     `Website/app/.github/workflows/deploy-to-server.yml`
     (`branches: [master, staging, coming-soon]`) and push.
4. The front page switches on by itself: person of the week, story lists, map
   pins. The coming-soon intro disappears because master does not have it.

> While the site runs the `coming-soon` branch, **no amount of article
> publishing makes them appear** — the branch has no code to show them. That
> is deliberate: nothing features a person until you flip the site yourself.

---

## 4. Current deploy state

- `coming-soon` → deploys on push; latest run: **"The front page drops the
  empty Latest band" — success** (test → build → deploy → healthcheck).
- `master` → latest push **did not deploy** (by design). Last deployed commit
  of the full site is the one you last ran manually.
- Press backend → deploys on push to its `master`; the traversal test suite
  runs in CI before anything ships.

---

## 5. Emergency rollback

The deploy workflow ships a Docker image tagged with the version and short
SHA. To roll the website back: run the workflow on the branch whose content
you want (workflow_dispatch), or on the server
(`docker compose` file at `/var/www/genz4real-frontend/`) point the `image:`
line at the previous tag and `docker compose up -d`. The press rolls back the
same way from `/var/www/genz4real/`.
