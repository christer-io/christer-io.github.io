# Christer's Docs

A Markdown-first documentation site for GitHub Pages. Jekyll renders the
Markdown pages using a shared HTML layout and stylesheet.

## Add a page

Create a Markdown file with YAML front matter at the top:

```markdown
---
layout: docs
title: Page title
description: A short description for the page.
---

## Section heading

Write the documentation in Markdown.
```

## Preview locally

With Jekyll installed, run `jekyll serve` from the repository root and open
<http://localhost:4000>.

## Publish

In the repository's GitHub Pages settings, choose the branch and `/ (root)` as
the publishing source. GitHub Pages will build the Jekyll site from the
Markdown files. `404.md` includes a permalink so it is published as `/404.html`.
