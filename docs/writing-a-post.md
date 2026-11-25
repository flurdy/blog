# Writing a post

From idea to published post. Each step is done with the author; agents never publish or push
unasked.

## 1. Idea and spine

- Brainstorm the idea, the one-line spine and a rough outline.
- Check sibling posts in `_posts/`: link to them for context rather than re-arguing them.
- Keep planning notes out of post files, for example in an ignored `.artifacts/` file or a
  session handoff. HTML comments (`<!-- -->`) are still shipped in the page source.

## 2. Draft

Create `_drafts/slug-title.md` (no date prefix):

```yaml
---
layout: post
title: "Post Title Here"
slug: slug-title
description: "One or two sentences for meta tags and previews"
date: 'YYYY-MM-DDTHH:MM:SS.000Z'
author: flurdy
image: /posts/YYYY/MM/name-small.png
image-large: /posts/YYYY/MM/name.png
image-alt: "Descriptive alt text"
image-attribution: "Photo by Creator Name"   # or: AI-generated with Recraft
image-attribution-link: https://source.url    # stock photos only
image-attribution-license: "Unsplash License" # or: Licensed under CC-BY 4.0.
tags:
- tag1
- tag2
---
```

Add the image fields once the image exists (step 5). Reuse existing tags where possible; each new
tag creates a new archive page.

## 3. Second-opinion quorum — before and often

Run `/second-opinion ask "…" --agent quorum` (premium panel) on the outline, and again after
each significant redraft.

- Give the panel the draft, the author's feedback so far and specific questions: structure,
  voice, cuts, factual claims, links.
- Local routes (Claude, Codex) can read `_posts/` to compare voice. OpenRouter routes are metered
  and see only the prompt.
- Treat the answers as input, not a verdict: apply what holds up, flag facts only the author can
  confirm, and let the author decide.

## 4. Refine with the author

- The author's voice: first person, plain short sentences, British English, no hype.
- Cut AI tells: summary punchlines, "not X, but Y" constructions, balanced triads, repeated
  hedges such as "sometimes".
- Check every factual claim with the author, and anything that could identify clients or colleagues.

## 5. Images

One main image in the front matter, plus one to three inline images through the post.

| Source | How | Credit |
|---|---|---|
| AI-generated | `/image-studio` (Recraft first) from a short scene brief | Front matter `AI-generated with Recraft` and `Licensed under CC-BY 4.0.` |
| Stock photo | Pixabay, Unsplash, Freepik and similar; check the licence allows reuse | Photographer, source link and licence in the front matter or caption |

Save both sizes under `img/posts/YYYY/MM/`, with descriptive names:

| Use | Large | Small |
|---|---|---|
| Main (header) | about 1600 × 800 (2:1) | `-small`, about 600 wide |
| Inline | about 1264 × 848 (3:2) | `-small`, about 600 wide |

```bash
magick name.png -resize 600x name-small.png
```

Inline image with caption:

```markdown
[![Descriptive alt text]({{site.baseurl}}/img/posts/YYYY/MM/name-small.png)]({{site.baseurl}}/img/posts/YYYY/MM/name.png)
{:.post-photo-narrow}

_AI generated image with Recraft. CC-by_
{:.post-photo-license}
```

For a stock photo, the caption links the source: `_[Photo by Creator Name](https://source.url)_`.

## 6. Preview

```bash
docker compose up -d
docker compose logs -f jekyll   # wait for "Server running"
```

Open `http://localhost:4000/YYYY/MM/slug-title.html`; drafts are included and LiveReload
refreshes on save. Only the 10 newest posts are built locally. Stop with `docker compose down`.

## 7. Build check

One-off build in the Compose image, without touching `_site/`:

```bash
docker compose run --rm --no-deps jekyll jekyll build --drafts --limit_posts 10 --destination /tmp/_site
```

## 8. Publish

1. Set the final `date` in the front matter.
2. `git mv _drafts/slug-title.md _posts/YYYY-MM-DD-slug-title.md`
3. Check nothing private remains: `grep -n '<!--' _posts/YYYY-MM-DD-slug-title.md`
4. Repeat the build check without `--drafts`.

## 9. Commit and deploy

- Commit the post and its images by name, with a conventional message.
- Push to `master` only after explicit confirmation. CircleCI builds the site and deploys it;
  check the pipeline and the live page afterwards.
