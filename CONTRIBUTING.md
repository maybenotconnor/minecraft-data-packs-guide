# Contributing

Thanks for helping finish this book. The text is complete — 47 chapters and 7 appendices — and the
two things it needs most are **screenshots** and **error reports** from people actually playing.

## The big one: screenshots

There are 71 figures still to capture, marked in the text as callouts like:

> **Figure (to be captured).** the chat box open with /time set day typed in, ready to press Enter

Every missing figure is tracked in an issue labeled
[`screenshot`](../../issues?q=is%3Aissue+is%3Aopen+label%3Ascreenshot) — one issue per chapter,
listing exactly what each shot should show. Comment on an issue to claim it so two people don't
capture the same chapter.

### Capture settings

The goal is shots that look like the game everyone plays:

- **Java Edition, current version** (the book targets 26.2 or later). Note the version you used.
- **Vanilla only** — no shaders, no mods, no custom resource packs, default textures. (The only
  exception is figures that are explicitly *about* a custom resource pack.)
- **Fullscreen at 1920×1080** if you can; PNG format (Minecraft's F2 screenshots are already PNG).
- **GUI Scale 3** so text in chat, tooltips, and menus is readable when the image is scaled down.
- Most figures need the HUD, chat, or a menu visible — the figure description says what to show.
  Only hide the HUD (F1) if the description is purely about the world.
- Daylight and clear weather unless the description says otherwise (`/time set day`,
  `/weather clear`).

### Submitting

Preferred: a pull request.

1. Add the image as `src/images/chNN-fig-M.png` (chapter number, figure number within the chapter —
   the issue lists them in order).
2. In the chapter file, replace the callout line with the image plus a caption:

   ```markdown
   ![the chat box open with /time set day typed in](images/ch01-fig-1.png)
   *The chat box open with `/time set day` typed in, ready to press Enter.*
   ```

3. One PR per chapter keeps review easy.

If PRs aren't your thing, just attach the image(s) to the chapter's issue with a note about which
figure each one is, and it'll get wired in.

## Errors in the text

If something in the book doesn't match what the game actually does, open an issue with the
**Content error** template: which chapter, a quote of the wrong bit, what happens in-game, and your
game version. Commands and JSON in this book were checked against current Java Edition, but the
game moves fast and mistakes are possible — reports with a reproduction are gold.

## Prose changes

Small fixes (typos, broken cross-references) — PR straight away. Larger rewrites — open an issue
first so we agree on direction before you spend the time. Match the tone of the surrounding text:
plain language, second person, no jargon without an introduction.

## Building the book locally

Install [mdBook](https://rust-lang.github.io/mdBook/guide/installation.html), then from the repo
root:

```sh
mdbook serve --open
```

Every push to `main` deploys the site automatically.
