# Minecraft Data Packs: A Complete Guide

Building anything in Java Edition with data packs — from your first command to custom worlds

A complete, beginner-friendly guide to Minecraft **Java Edition** data packs, written for readers
aged 12 and up with no prior programming experience. It starts in the chat box with your first
command and builds, project by project, all the way to custom items, enchantments, structures, and
world generation.

## Read it online

The book is published with [mdBook](https://rust-lang.github.io/mdBook/) to GitHub Pages:

**https://maybenotconnor.github.io/minecraft-data-packs-guide/**

## Building locally

Install [mdBook](https://rust-lang.github.io/mdBook/guide/installation.html), then:

```sh
mdbook serve --open   # live preview at http://localhost:3000
mdbook build          # render static site into ./book
```

The book source lives in `src/`; `src/SUMMARY.md` defines the table of contents.

## Deployment

Pushing to `main` triggers the workflow in `.github/workflows/deploy.yml`, which builds the book and
publishes it to GitHub Pages.
