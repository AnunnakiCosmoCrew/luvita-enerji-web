# luvita-enerji-web

Public marketing site for **Luvita Enerji** — the consumer-facing solar / storage /
heat-pump brand of Luvita Teknoloji Enerji Yazılım San. ve Tic. Ltd. Şti. (Bodrum).
Astro 7 static + Tailwind v4, TR (default, unprefixed) / EN (`/en/`), GitHub Pages.
Sister repo: `AnunnakiCosmoCrew/luvita-web` (software-only corporate site, luvita.tr).

## Hard rules

- **Never publish the registered street address.** It is a residential address.
  `site.address` in `src/i18n/ui.ts` stays city-level (`Bodrum, Muğla`). No map embeds.
  (Same rule as luvita-web; see `adr/0002`.)
- **Keep the two vitrines separate.** This site may say it is "a Luvita Teknoloji
  company" in the footer/about text, but must NOT link to luvita.tr or present the
  software business as a division. luvita-web's ADR-0003 forbids solar copy there.
- **No dealership claims, and CW Enerji is not named.** There is no written
  authorisation from any manufacturer, so the site must never say "yetkili bayi",
  "yetkili çözüm ortağı", "authorised dealer/partner" or similar. CW Enerji was
  removed from the site entirely (2026-08-22, owner's decision); only TommaTech is
  named, and only as equipment used. Revisit if a written authorisation arrives.
- **No prices on the site.** Supply costs are USD-based; the site never shows TL or
  USD prices. Packages are described by capacity + components; price comes via quote.
- **Brand voice** (see `adr/0003`): technical-but-plain, no hype, benefit-led
  (efficiency, accessibility, reliability, cost). Sustainability is a side benefit,
  never the headline. Never promise "%100 bağımsızlık" / "bedava elektrik".
- **Minimal external requests.** No analytics SDKs, no web fonts, no CDN embeds.
  The only third parties are the form endpoint (Web3Forms) and optional Cloudflare
  Turnstile, both loaded only on the quote page.
- Every page exists in both locales; `src/i18n/ui.ts → routes` maps slug pairs and
  drives the language switcher + hreflang. Add both entries when adding a page.

## Layout

- `src/i18n/ui.ts` — UI strings (TR/EN), route map, `site` constants (phone,
  WhatsApp, e-mail, form keys — **fill the TODOs before launch**).
- `src/content/{solutions,packages}/{tr,en}/*.md` + `faq/faq.json` — content
  collections (`src/content.config.ts`). Quote every frontmatter string.
- `src/views/*.astro` — one shared view per page type; `src/pages/**` are thin
  locale wrappers.
- `src/components/` — Header, Footer, Logo (inline SVG), QuoteForm, cards, CTA.
- `scripts/gen-qr.py` → `src/data/qr.json` — pre-rendered QR paths for the
  business-card page (`adr/0004`). Re-run when contact details change.

## Commands

```
npm run dev      # http://localhost:4321/
npm run check    # astro check — must pass
npm run build    # static build to dist/
```

Node ≥ 24 (`nvm use`). CI (`.github/workflows/deploy.yml`) runs check + build and
deploys to GitHub Pages on push to `main`. Branch naming `feature/le-N-slug`; PRs
to `main`. ADRs live in `adr/` (site-scoped decisions).

## Production does not depend on a local machine

The founder's rule for every Luvita repository (2026-12-12): production is as independent of any
local environment as it can be. It is the Twelve-Factor App approach (all twelve factors, listed
at the end of this section) plus infrastructure as code.

Apply each point where it fits this repository. A static site, a library or an app that runs on
the user's own device has no live server, but its build and release still come from CI. Where a
point clashes with an older rule in this file, this section states the goal and the older rule
states today's setup: work towards the goal and don't break today's setup.

- Nothing that runs live needs the founder's Mac, an agent's workspace, or a file that only one
  machine holds.
- Build, test and deploy from the repository through CI (GitHub Actions). A deploy by hand from a
  laptop is the emergency path only, and each use is written down in the release's issue.
- Build once (a container image, or the stack's own artifact) and run that same build in every
  environment. Environments differ only in settings, never in code paths.
- Settings and secrets come from the environment and the hosting platform's secret store (Azure
  Key Vault on Azure, Secret Manager on Google Cloud, the platform's own secrets elsewhere), never
  from a file on one machine. Nothing secret is committed or logged.
- Cloud resources are created and changed from code kept in the repository (Bicep, Terraform or a
  script that is safe to run twice), not by hand in the portal. A step that still has to be done by
  hand is written down in the repository.
- Local development stays easy and is a copy of production for development, never a part of it.
- Where this repository still needs the founder's Mac today (a scheduled job, a token, a deploy by
  hand), that is a known gap, not the model: keep it working, add nothing new that needs it, and
  move it to CI when work touches it.
- A pull request that adds a step only one machine can do (a deploy or release by hand, a setting
  or secret in a local file, a path on one machine, a scheduled job on the Mac) says why in its
  body. The review treats a missing reason as a finding.

Here that pipeline is `.github/workflows/deploy.yml` (see "Commands" above).

### The twelve factors here

All twelve Twelve-Factor rules, one line each for this repository. Where a line above already
says it, the list points there. This is a static site on GitHub Pages with no live server, so
several factors say what holds instead.

1. **Codebase:** this repository is the one codebase of the Luvita Enerji site, and every deploy
   is a build of `main`. Code from another repository (luvita-web included) is moved here or
   published as a package, never copied by hand.
2. **Dependencies:** every dependency is declared in `package.json` and pinned by
   `package-lock.json` (`npm ci`). `.nvmrc` pins Node for `ci.yml` and a local run; `deploy.yml`
   sets Node 24 directly, so keep the two in step. Nothing is assumed from the Mac.
3. **Config:** the site needs no runtime secrets; the form keys in `src/i18n/ui.ts → site` are
   public by design, and nothing secret goes in the repository or a file on one machine (above).
4. **Backing services:** the quote form posts to Web3Forms, with Cloudflare Turnstile when its
   site key is set. Both keys are public build-time constants in `site`, so changing one is a
   commit and a rebuild, not a setting in the environment (a known gap).
5. **Build, release, run:** `deploy.yml` builds `dist/` once on `main` and publishes that exact
   artifact to GitHub Pages (above). Nothing is changed by hand on the live site.
6. **Processes:** not a server here: the site is static files and keeps no state; a quote request
   goes to Web3Forms, which mails it.
7. **Port binding:** not a server here: GitHub Pages serves the files; `npm run dev` binds a port
   only for a local look.
8. **Concurrency:** not a server here: GitHub Pages carries the load.
9. **Disposability:** not a server here: any deploy can be replaced by the next build of `main`.
10. **Dev/prod parity:** `ci.yml` and `deploy.yml` both run `npm ci`, `npm run check` and
    `npm run build`. `ci.yml` also runs the brand and claim check, which `deploy.yml` does not, and
    `deploy.yml` pins Node 24 directly instead of reading `.nvmrc` (factor 2).
11. **Logs:** not a server here: the site writes no logs and sends no analytics; nothing secret is
    in the build output.
12. **Admin processes:** one-off tasks (regenerating `src/data/qr.json` with `scripts/gen-qr.py`,
    the brand and claim check) run from this repository's code, and their output is committed or
    checked in CI, never changed by hand on the live site.
