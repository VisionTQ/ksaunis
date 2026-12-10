# AGENTS.md — KSA Unis

A student guide to Saudi universities and studying abroad. Built with Jekyll + Chirpy, served at ksaunis.com.

## Never commit or push

- `_drafts*/` — drafts (local only, gitignored)
- `_archives*/` — archives (local only, gitignored)
- `.obsidian/`, `.opencode/` — editor and agent folders (local only, gitignored)
- `vendor/`, `_site/`, `.jekyll-cache/` — build artifacts (gitignored)

These are already in `.gitignore`. Double-check before staging anything with `git status`.

## Sections = categories

The sidebar sections are driven by post categories:

| Section | Category value |
|---|---|
| Universities | one category per university, e.g. `UQU`, `KAU` |
| Study Abroad | `Study Abroad` |

- The `Universities` tab is a grid of university cards. Each card links to a page that lists that university's posts.
- The `Study Abroad` tab lists every post with `categories: [Study Abroad]`.
- Categories, Tags, and Archives tabs are hidden (`published: false`).

## Adding a post

1. Create `_posts/YYYY-MM-DD-slug.md`.
2. Front matter:

```yaml
---
title: "Post title"
date: YYYY-MM-DD 00:00:00 +0300
categories: [UQU]          # or [Study Abroad], etc.
tags: [tag1, tag2]         # lowercase
description: "One-line summary shown on the card."
---
```

The site sorts and files it automatically.

## Adding a new university

1. Write posts with that university's category (e.g. `categories: [KAU]`).
2. Add a card to `_tabs/universities.md`.
3. Add a page file like `universities/uqu.md` (copy it, change the title, category, and set `permalink: /universities/<slug>/` with a trailing slash).

## Brand

- Font: **Archivo** (Google Fonts), used for the site and the logo wordmark.
- Logo source files live outside this repo (see `~/Projects/ksaunis-brand/`).
- Colours: deep green `#0B5D4B` and sand gold `#D9A62E`.

## Preview

The agent may run `bundle exec jekyll serve` for local preview. Nothing is published until it is committed and pushed.
