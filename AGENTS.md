# AGENTS.md - AI Agent Instructions for blog.flurdy.com

This is a Jekyll blog repository for [blog.flurdy.com](https://blog.flurdy.com).

## Quick Reference

- **Jekyll 4.4** with Kramdown and Dart Sass
- **Local dev**: `docker compose up` → http://localhost:4000
- **Build checks**: run through Docker Compose with the Ruby version in `.ruby-version`
- **Production**: Cloudflare Pages builds `master` and serves `blog.flurdy.com`

## Repository Structure

```
_posts/          # Published blog posts (markdown)
_drafts/         # Unpublished drafts
docs/            # Repository docs, excluded from the site
_layouts/        # Page templates (post.html, page.html, archive-*.html)
_includes/       # Reusable components (header, footer, sidebar)
_sass/           # ITCSS-organized stylesheets
_pages/          # Static pages (about.html)
img/posts/       # Post images organized by YYYY/MM/
js/              # JavaScript assets
```

## Important Notes

### Local Development Performance

The docker-compose.yml uses `--limit_posts 10` to speed up Jekyll rebuilds by only processing the 10 most recent posts. All posts remain in the repository but aren't rendered during local development.

To process all posts locally (slower), remove the `--limit_posts 10` flag from docker-compose.yml.

Other useful Jekyll flags:
- `--incremental` - Only rebuild changed files (fast after first build)
- `--drafts` - Include posts in `_drafts/` (already enabled)

## Writing Posts

Follow [docs/writing-a-post.md](docs/writing-a-post.md): idea, draft, second-opinion quorums, refinement,
images and attribution, preview, build check and publishing. Never publish or push unasked.

## Build & Deploy

### Local Development

```bash
docker compose up
# Browse http://localhost:4000
# LiveReload on port 35729
```

### Build Check

One-off build in the Compose image, including drafts, without touching `_site/`:

```bash
docker compose run --rm --no-deps jekyll jekyll build --drafts --limit_posts 10 --destination /tmp/_site
```

Omit `--limit_posts 10` when verifying an older post or the full site.

### Production (Cloudflare Pages)

Pages installs the dependencies from `Gemfile.lock` and runs `bundle exec jekyll build` on `master` (output in `_site/`). See [the build toolchain](docs/build.md) for version constraints and production checks. The older CircleCI/Quay workflow does not deploy Pages.

## Theme & Styling

- Based on Galada theme (heavily customized)
- ITCSS architecture in `_sass/`:
  - `0-settings/` - Variables (colors, globals)
  - `1-tools/` - Mixins, grid, utilities
  - `2-base/` - Element defaults
  - `3-modules/` - Components (buttons, sidebar, pagination)
  - `4-layouts/` - Page-specific styles
  - `5-trumps/` - Utility overrides

## Common Tasks

### Update Styles

1. Find the relevant partial in `_sass/` and import its dependencies with `@use`.
2. Register new style modules in `css/main.scss` in cascade order.
3. Jekyll compiles the stylesheet to `/css/main.css` on save.

## Dependencies

- Ruby gems defined in `Gemfile`
- Key plugins: jekyll-feed, jekyll-paginate, jekyll-sitemap, jekyll-archives
- Compose uses a frozen lockfile. Follow [the update procedure](docs/build.md) for gem changes.
