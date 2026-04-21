# Modernize xerial.github.com

## Context

`xerial.github.com` (serving https://xerial.org) is Taro L. Saito's personal academic/engineer home page. It is built on Jekyll-Bootstrap 0.2.13 (circa 2012) with Twitter Bootstrap 2, jQuery, and a `_plugins/debug.rb` custom plugin. Much of this stack is either unsupported by modern GitHub Pages (`markdown: rdiscount`, `auto: true`, `pygments: true`, custom `_plugins/*.rb`) or just legacy baggage (Bootstrap 2 CSS/JS, Facebook SDK, Google+ button, jQuery, `jekyll --auto --server` workflow).

The goal is a clean slate:

- Upgrade to the current GitHub Pages build path (`github-pages` gem + `actions/deploy-pages` workflow).
- Enable the standard GitHub Pages plugins: `jekyll-seo-tag`, `jekyll-sitemap`, `jekyll-feed`.
- Replace the Bootstrap-2-based theme with a small, self-contained custom layout using modern CSS (CSS variables, `prefers-color-scheme` dark mode, responsive without a framework).
- Preserve all existing content pages (`leo`, `leoj`, `software`, `publication`, `genome-science`) and static assets under `image/`, `pub/`, `trac/`.
- Delete dead scaffolding that no longer builds on modern Pages.

Out of scope: the external `http://xerial.org/blog` endpoint — it is linked externally and not part of this repo.

## Approach

### 1. Build / deploy stack

- **Add `Gemfile`** pinning `github-pages` (and `webrick` for local preview on Ruby 3.x). This matches the GitHub Pages managed dependency set and gives reproducible local builds.
- **Add `.github/workflows/pages.yml`** using the current official flow: `actions/configure-pages@v5` → `actions/jekyll-build-pages@v1` → `actions/deploy-pages@v4`, triggered on push to `master`. This replaces implicit legacy Pages building and enables the "Build and deployment: GitHub Actions" source. (The user will need to switch the Pages source in repo settings after merge — call this out in the PR description.)
- **Keep `CNAME`** (`xerial.org`) untouched.

### 2. `_config.yml` rewrite

Replace the 128-line Jekyll-Bootstrap config with a ~25-line modern config:

```yaml
title: xerial.org
tagline: Taro L. Saito — Software Engineer, Ph.D.
description: >-
  Personal site of Taro L. Saito — Senior Principal Software Engineer at
  Treasure Data, PhD in Computer Science from the University of Tokyo.
url: https://xerial.org
author:
  name: Taro L. Saito
  email: leo@xerial.org
permalink: pretty
markdown: kramdown
highlighter: rouge
plugins:
  - jekyll-seo-tag
  - jekyll-sitemap
  - jekyll-feed
exclude:
  - Gemfile
  - Gemfile.lock
  - README.md
  - plans
  - .worktree
```

Social links (GitHub, Mastodon, LinkedIn, X) go under `author.social` for `jekyll-seo-tag` to consume.

### 3. Layouts and includes

Create a small set that replaces all the `_includes/JB/*`, `_includes/themes/twitter/*`, `menubar.html`, `sidenav.html`, `sns_button.html`, `page_header.html`, `post_header.html`, `post_title.html`, `recent_posts.html`:

- `_layouts/default.html` — `<!doctype html>`, `<head>` via include, `<body>` with header / `{{ content }}` / footer. Sets `<html lang>` from `page.lang` defaulting to `en`.
- `_layouts/page.html` — extends `default`, adds a page header with `{{ page.title }}` and optional `page.tagline`.
- `_layouts/post.html` — extends `default`, adds post date + title; retained for completeness even though no `_posts` exist today.
- `_includes/head.html` — charset, viewport, `{% seo %}`, `{% feed_meta %}`, stylesheet link (`/assets/css/style.css`), favicon, `<link rel="me">` for Mastodon verification, preconnect for Google Fonts.
- `_includes/header.html` — site title + nav (Home, About, Software, Publications, Genome Science, GitHub).
- `_includes/footer.html` — small footer with "maintained by …" and a link to the Atom feed.

### 4. Styling (`assets/css/style.scss`)

A single SCSS file compiled by Jekyll's built-in Sass. Characteristics:

- CSS custom properties for colors; dark mode via `@media (prefers-color-scheme: dark)`.
- System font stack (`-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, …`) plus an optional Google-Fonts accent (Inter or Lato) for headings — loaded asynchronously.
- Max content width ~760px, centered, generous line-height (1.65), fluid typography (`clamp()`).
- Responsive nav: horizontal on ≥ 640px, wrapped on mobile. No JS framework required.
- Code blocks: Rouge-generated classes styled to match both themes, rounded corners, horizontal scroll.
- Minimal focus-visible outlines for a11y; `prefers-reduced-motion` guard on transitions.

Reference baseline values to ground the design: background `#fdfdfd` / `#0f1419`, text `#24292e` / `#e6e6e6`, accent `#336699` (kept from the old nav color for continuity), link hover underline.

### 5. Content touch-ups

Minimal edits — we keep all authored prose.

- `index.md` — rewrite as a short welcome + pointer to `/leo` and the external blog. Keep the "Recent Updates" section but refresh.
- `leo.md`, `leoj.md` — replace `{{SITE_URL}}` and `{{BASE_PATH}}` with `{{ '…' | relative_url }}` (or just absolute-from-root `/…` since `baseurl` is empty under a custom domain). Keep all facts.
- `software.md`, `publication.md`, `genome-science.md` — no content changes; just ensure they render under the new `page` layout.
- `404.html` — rewrite as a Jekyll page with `layout: default` instead of a hand-rolled Bootstrap HTML file.
- `archive.html`, `tags.html`, `atom.xml` — **delete.** They reference `JB/*` includes that we are removing, and `jekyll-feed` replaces `atom.xml`. There are no `_posts` in this repo, so the archive and tag indexes were empty anyway.

### 6. Deletions (legacy scaffolding)

- `_includes/JB/` (the entire Jekyll-Bootstrap helper tree — `setup`, `analytics`, `tags_list`, `pages_list`, `posts_collate`, `comments`, `sharing`, `liquid_raw`, plus provider subdirs)
- `_includes/themes/twitter/` and `_includes/menubar.html`, `sidenav.html`, `sns_button.html`, `page_header.html`, `post_header.html`, `post_title.html`, `recent_posts.html`
- `assets/themes/twitter/` (Bootstrap theme bundle)
- `assets/css/bootstrap.css`, `bootstrap.min.css`, `bootstrap-responsive.css`, `docs.css`
- `assets/js/` (all `bootstrap-*.js`, `jquery.js`, `application.js`, `google-code-prettify/`, `README.md`)
- `_plugins/debug.rb` (GH Pages does not execute custom Ruby plugins)
- `style/style.css` (replaced by `assets/css/style.scss`)
- `Rakefile` (Jekyll-Bootstrap scaffold helpers — `rake post`, `rake page`, theme packager; not used today)

Kept: `image/`, `pub/`, `trac/`, `favicon.ico`, `CNAME`, `.github/dependabot.yml`.

## Critical files to modify / add

| Path | Action |
|------|--------|
| `_config.yml` | rewrite |
| `Gemfile` | add |
| `.github/workflows/pages.yml` | add |
| `_layouts/default.html` | rewrite |
| `_layouts/page.html` | rewrite |
| `_layouts/post.html` | rewrite |
| `_layouts/blog.html` | delete (unused) |
| `_includes/head.html` | add |
| `_includes/header.html` | add |
| `_includes/footer.html` | add |
| `assets/css/style.scss` | add |
| `index.md` | rewrite |
| `leo.md`, `leoj.md` | edit (path helpers) |
| `404.html` | rewrite |
| `archive.html`, `tags.html`, `atom.xml` | delete |
| `_includes/JB/**`, `_includes/themes/**`, other legacy includes | delete |
| `assets/themes/**`, `assets/css/bootstrap*.css`, `assets/css/docs.css` | delete |
| `assets/js/**` | delete |
| `_plugins/debug.rb`, `style/style.css`, `Rakefile` | delete |

## Verification

1. **Local build** (in the worktree):
   ```
   bundle install
   bundle exec jekyll build --trace
   bundle exec jekyll serve --host 127.0.0.1 --port 4000
   ```
   - `_site/` must contain: `index.html`, `leo/index.html`, `leoj/index.html`, `software/index.html`, `publication/index.html`, `genome-science/index.html`, `404.html`, `sitemap.xml`, `feed.xml`, `assets/css/style.css`, `CNAME`.
   - No build warnings about missing includes / deprecated config.
2. **Visual spot-check** in a browser:
   - Home, About (`/leo`), Japanese About (`/leoj`), Software, Publication, Genome Science.
   - Toggle OS dark mode → colors flip correctly; no unreadable contrast.
   - Resize to 375px → nav wraps, content readable, no horizontal scroll.
   - Click a few outbound links (GitHub, LinkedIn, Mastodon) to confirm they still resolve.
3. **HTML sanity**: grep `_site` for leftover `{{ … }}` Liquid or broken `BASE_PATH` references — there should be none.
4. **SEO / feed / sitemap**: `curl -s http://127.0.0.1:4000/sitemap.xml`, `/feed.xml`, and `view-source` on `/` to confirm `<meta name="description">`, Open Graph tags, and `<link rel="alternate" type="application/atom+xml">`.
5. **CI**: after pushing, watch `gh pr checks --watch` for the Pages workflow. If the user enables "Build and deployment: GitHub Actions" in repo settings, the deploy step will publish to `xerial.org`.

## Follow-ups noted for the PR description

- Repo Pages setting may need to be switched to "GitHub Actions" source (one-time manual step by @xerial) before the new workflow can actually deploy.
- Old `atom.xml` URL (`https://xerial.org/atom.xml`) will return 404 after this change; `jekyll-feed` publishes to `/feed.xml`. If feed-URL continuity matters, we can add a thin `atom.xml` that uses `{% feed_meta %}`-style redirect or keep a generated alias — flag for the user.

## Design evolution during the PR cycle

What shipped went well beyond the minimal "clean slate" the plan originally proposed:

- **Typography pairing.** Inter (400/500/600/700) for body/UI, Fraunces variable serif (500/600) for display headings — both via Google Fonts with `<link rel="preconnect">`. Heading hierarchy uses tightened letter-spacing (`-0.015em` to `-0.025em`) for a refined feel. Body size tuned smaller after feedback: `clamp(14px, calc(0.85rem + 0.18vw), 15.5px)`.
- **Palette.** GitHub-flavored neutrals with a calm blue accent (`#0969da` light / `#58a6ff` dark). Avoids the "vanilla Jekyll theme" look while staying restrained.
- **Component system in the stylesheet.** Added reusable classes: `.hero`, `.hero-avatar` (circular, shadow, border), `.social-row` + `.social-link`, `.card` + `.card-grid` + `.card-minimal` + `.card-featured` (gradient highlight, full-width), `.section` + `.section-header`, `.link-arrow`, sticky header with `backdrop-filter`, active nav underbar via `aria-current`.
- **Inline SVG social icons** in `_includes/social.html` (GitHub, LinkedIn, Mastodon, X, Medium) — zero JS, zero extra network hops.
- **Content refresh.** `index.md`, `software.md`, and `leo.md` rewritten against live GitHub activity (checked via `gh` CLI): Wvlet featured as current primary work; Airframe, `uni`, Runi added; stale projects (Silk, sbt-jcheckstyle) dropped. Location updated to Cupertino, CA. DBLP link updated to modern URL.
- **New Books section** on `publication.md` crediting Leo as 監訳 (supervising translator) for the Japanese edition of Kleppmann's *Designing Data-Intensive Applications* (O'Reilly Japan, 2019).
- **Nav pared down.** Genome Science dropped from top nav (still linked from home cards + About page).

## Learnings worth keeping

- `jekyll-sass-converter` 1.x (shipped with `github-pages`) is libsass-backed and can't evaluate `clamp()` arithmetic like `0.95rem + 0.2vw` — it interprets the `+` as Sass arithmetic and errors on `vw + rem`. Workaround: wrap the inner expression in `calc()` (`clamp(15px, calc(0.95rem + 0.2vw), 17px)`), which libsass passes through verbatim.
- Old `_plugins/*.rb` is dead weight on GitHub Pages — the managed build only runs a curated plugin set. Custom Ruby plugins are silently ignored.
- The `github-pages` meta-gem already pulls `jekyll-seo-tag`, `jekyll-sitemap`, and `jekyll-feed` transitively. Re-listing them in the `Gemfile` is a Bundler footgun (pins floating versions and can conflict). Activate via `plugins:` in `_config.yml` only.
- `actions/configure-pages@v5` output `base_path` is only useful for project pages (user sites on a custom domain like xerial.org don't need it at all). Don't pass `--baseurl` unless you've given the step an `id:` and actually need it.
- Test built output, not just the server. `bundle exec jekyll build` + grep the emitted `_site/` for leftover `{{ BASE_PATH }}` / `JB/` tokens catches silent Liquid failures the preview server glosses over.
