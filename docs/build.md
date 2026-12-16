# Building the blog

`docker compose up` serves a draft preview at http://localhost:4000/ with LiveReload.
It builds the ten most recent posts incrementally. Use a full build to check older
posts, pagination, tag archives, search or the feed.

## Version choices

- Keep `.ruby-version` and the Compose image on the same Ruby patch release.
  Ruby 3.4.13 includes [security fixes](https://www.ruby-lang.org/en/news/2026/11/18/ruby-3-4-13-released/)
  and ships with Bundler 2.6.9, the version in `Gemfile.lock`.
  [Cloudflare Pages](https://developers.cloudflare.com/pages/configuration/build-image/)
  supports `.ruby-version`; check the deployment log for an overriding `RUBY_VERSION`.
- Jekyll 4.4.1 uses Liquid 4, not Liquid 5. Keep `bigdecimal` in the Gemfile:
  Liquid 4.0.4 requires it but does not declare it. Jekyll now declares `base64`,
  `csv` and `webrick` itself.
- The theme uses `@use` modules, so it needs `jekyll-sass-converter` 3.1 and Dart Sass
  (`sass-embedded`), not LibSass. Keep the Linux platform in the lockfile for the
  prebuilt gems. Jekyll compiles `css/main.scss` once per build, not once per page.
- The lockfile records the plugin versions. Feed 0.18 uses post descriptions for
  summaries when available. Archives 2.3 generates lower-case tag URLs: avoid tags
  that differ only in case, as they would write to the same path.

## Updates and verification

Compose uses a frozen lockfile. To update a dependency, change its constraint if
needed, then unlock only the gems being reviewed. For example on Linux:

```sh
docker compose run --rm --no-deps --user "$(id -u):$(id -g)" \
  -e HOME=/tmp -e BUNDLE_FROZEN=false --entrypoint bundle jekyll \
  lock --update jekyll-feed --conservative
```

Review the lockfile diff, including platform variants, then run a fresh install
and full production build without changing the running preview's `_site`:

```sh
docker compose run --rm --no-deps -e JEKYLL_ENV=production jekyll \
  jekyll build --disable_disk_cache --destination /tmp/_site
```

The temporary output disappears when the container exits. For comparisons, build
from tracked files only and keep the output under an ignored `.artifacts/`
directory. Check post URLs, archive membership, `search.json`, `feed.xml`,
`sitemap.xml`, and the mobile and desktop layouts. Build timestamps in asset URLs
and the Atom feed change between runs.

After a separately approved push to `master`, verify Cloudflare Pages built that
commit and that the public site serves the new CSS, posts and feed.
