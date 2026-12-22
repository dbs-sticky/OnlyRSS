# AGENTS.md

Guidance for Codex when working on **OnlyRSS** (`onlyrss.org`) — Mark's hand-coded blog and learning
project. **Read this before making changes.**

## ✋ This site is hand-coded on purpose

OnlyRSS exists as a **learning tool** — an excuse to learn HTML, CSS and JavaScript from first principles.
It is **entirely hand-written**: no CMS, no framework, no static-site generator, **no build step**, and the
RSS feed is updated by hand. **Do not** introduce a framework, bundler, build tooling, npm dependencies, or
analytics — that would undermine the whole point (see the wiki's `04-Decisions/ADR-001-hand-coded-no-framework`).
Match the existing hand-written patterns; keep the lean performance budget.

The **one exception** is the `apps/` folder — vibe-coded mini-apps hosted under the domain. They're their
own projects; don't fold them into the site's hand-coded conventions.

## ⚠️ Deploy safety — `master` publishes live

Deployment is **push to `master`** → GitHub Actions proofs the HTML → **FTP-deploys to cPanel**. There is
**no staging**: a commit to `master` goes live on `onlyrss.org`. Treat every push as publishing, and expect
the HTML-proofing step to fail the build if markup/links are broken.

## 🧠 Knowledge system (repo ↔ wiki ↔ logseq)

Durable knowledge lives **outside the code**. Three stores, three jobs:

1. **This repo** — the site itself + the on-site, hand-maintained **changelog** (`pages/changelog.html`),
   which is Mark's public learning log. Source of truth for *how the site works*.
2. **The Obsidian wiki** — `C:\Users\dbsst\Notes\wiki\onlyrss\` — the durable reasoning / decision / history
   layer (the *why*). **Start at the hub note `onlyrss.md`.** Obsidian-native: folders + `[[wikilinks]]` +
   YAML frontmatter. Structure: `00-Overview`, `01-Architecture` (architecture, web-components, typography,
   performance, PWA/RSS), `02-Content` (publishing-workflow, content-pillars), `03-Operations` (deployment,
   apps-folder), `04-Decisions` (ADRs), `05-Dev-Log`, `06-Roadmap`.
3. **The Logseq/Tine journal** — `C:\Users\dbsst\Notes\journals\YYYY_MM_DD.md`, tag **`#OnlyRSS`** — Mark's
   dated personal record. Follow the `logseq-journal` skill; **never touch the `#pipeline` block**.

### End-of-task close-out
After finishing a chunk of work, run the **`project-closeout`** skill. In short:
1. **Journal:** add one short `#OnlyRSS` bullet to *today's* journal (above any `#pipeline` block, via the
   `logseq-journal` skill). Include commit hash(es) if code shipped.
2. **Wiki — only if a trigger fires:**
   - Decision made → new ADR in `04-Decisions/` (copy `_templates/adr.md`, number sequentially).
   - Code shipped → note it; but remember the **on-site changelog is the canonical dev-log** — don't duplicate article-by-article history in the wiki. Use `05-Dev-Log/Dev-Log.md` only for wiki-relevant milestones.
   - Phase-level milestone → a line in `00-Overview/Project-History.md`.
   - Mechanics changed (architecture / a technique adopted site-wide / ops) → edit the relevant section note + bump its `updated:` date.
   - None of the above → journal (and the on-site changelog) only; leave the wiki alone.
3. **Discipline:** keep summaries short and `[[wikilinks]]` valid. Under-write the wiki; let the on-site changelog and the journal carry the day-to-day.

## Publishing an article (the hand-made pipeline)

Draft in `markdown/` → build the post HTML from `posts/0-template.html` → add any per-article CSS/JS →
optimise images (inline SVG where possible; set `alt` + `title`) → **update `feed.xml` by hand** (easy to
forget) → add a `pages/changelog.html` entry with the learning note → link from `index.html` → **bump the
versioned stylesheet filename** (`main104.css` → next) if CSS changed → commit to `master` (which publishes).
Full detail: wiki `02-Content/Publishing-Workflow`.

## Key files

- `index.html` — homepage / article index (the most-edited file).
- `posts/` — hand-coded articles (`0-template.html` is the starting point).
- `pages/` — `about.html`, `changelog.html` (the learning log), `subscribe.html`, an infographic.
- `markdown/` — drafts + article source markdown.
- `scripts/web-components-v3.js` — the custom Web Components (nav, TOC, footer, share, image modals). Versioned filename = cache-busting; bump on change.
- `styles/main104.css` — main stylesheet; the number is a manual cache-busting version. Per-article sheets alongside it.
- `feed.xml` — the hand-updated RSS feed.
- `service-worker.js`, `manifest.json`, `pwaicons/` — the PWA shell.
- `.htaccess` — canonical HTTPS/non-www, legacy redirects, CSS cache-control.
- `.github/workflows/deployTocPanel.yml` — proof-html + FTP deploy on push to `master`.
- `apps/` — the vibe-coded mini-apps (separate projects; see wiki `03-Operations/Apps-Folder`).

## Conventions

- Vanilla HTML/CSS/JS only; no framework, no build step, no analytics.
- Hold the performance budget: subset fonts, inline optimised SVG, minimal requests.
- Cache-busting is manual — bump versioned filenames (`main104.css`, `web-components-v3.js`) and update references.

# userEmail
The user's email address is dbs.sticky@gmail.com.
