# Lyuzhang Li

Jekyll personal site for https://llz3724.github.io/. The about and post layouts
and latest posts include are adapted from [al-folio v0.14.0](https://github.com/alshedivat/al-folio/tree/v0.14.0)
under LICENSE-al-folio. The layout subset is vendored with custom CSS so the
site builds in Jekyll safe mode without additional plugins.

## Preview

With Jekyll 3.9 installed, run `jekyll serve` and visit http://localhost:4000/.
Run `jekyll build --safe` for a static build in `_site/`. GitHub Pages can
build the repository root directly from the main branch.

## Editing

Edit `index.md` for the biography and latest posts settings. Edit `_data/research.yml` for projects on `/research/`. Replace `files/Lyuzhang_Li_CV.pdf` with a public copy to update both CV links.
Contact details live in `_config.yml`. Add a Markdown file such as
`_posts/2026-01-01-example.md` to publish a post.

```markdown
---
title: Example
tags: [Robotics]
lang: en
---

Post body.
```

The original 13 Hexo posts use HTML with pre-rendered KaTeX and explicit
permalinks. Keep their Liquid raw blocks intact. The KaTeX stylesheet and
fonts are bundled under `assets/katex/` with their license. New posts appear
at `/blog/` and on the homepage. Set `unlisted: true` to omit a post from
the homepage only. The original Hexo index at `/blog/legacy/`, archives,
tag pages and search index are historical snapshots.
