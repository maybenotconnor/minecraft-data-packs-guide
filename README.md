# Minecraft Data Packs: A Complete Guide

**Read it free:** https://maybenotconnor.github.io/minecraft-data-packs-guide/

A complete, beginner-friendly book about Minecraft **Java Edition** data packs — 47 chapters,
7 appendices, ~180,000 words — written for readers aged 12 and up with no prior programming
experience. It teaches the way the game does: you start by typing commands in chat, wire them into
command blocks, then learn to save and share everything as data packs, building project by project
all the way to custom items, enchantments, dialogs, structures, biomes, and whole dimensions.

Current scope: **Java Edition 26.2**.

## What's inside

- **Parts I–III** — commands, command blocks, and your first data pack
- **Parts IV–VII** — scoreboards, storage, tags, recipes, loot tables, predicates, advancements,
  data components, macros
- **Part VIII** — resource packs: models, textures, sounds
- **Part IX** — four full projects, from custom mob drops to a complete content pack
- **Parts X–XI** — advanced: data-driven enchantments, villager trades, dialogs, world generation
- **Part XII + appendices** — versioning, publishing, and quick-reference tables

## Download

Prefer a single file? Grab the **EPUB** (e-readers) or **single-file Markdown** from the
[latest release](../../releases/latest).

## Status — and how you can help

The text is complete. What's missing is **screenshots**: 71 figures are still to be captured, and
each one is described in detail in an issue labeled
[`screenshot`](../../issues?q=is%3Aissue+is%3Aopen+label%3Ascreenshot) — one issue per chapter.
If you play Java Edition, capturing a chapter's figures takes a few minutes and most are great
first contributions.

Spotted something wrong, or something the game does differently? Open a
[content error issue](../../issues/new/choose).

See **[CONTRIBUTING.md](CONTRIBUTING.md)** for capture settings and how to submit.

## Building locally

Install [mdBook](https://rust-lang.github.io/mdBook/guide/installation.html), then:

```sh
mdbook serve --open   # live preview at http://localhost:3000
mdbook build          # render static site into ./book
```

The book source lives in `src/`; `src/SUMMARY.md` defines the table of contents. Pushing to `main`
triggers `.github/workflows/deploy.yml`, which builds and publishes the site to GitHub Pages.
