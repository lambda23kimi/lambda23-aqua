# Lambda23 Aqua

English | [简体中文](README.zh.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [Español](README.es.md)

I missed the old Mac OS X look — the Tiger-era Aqua interface, all pinstripes
and crystal buttons — so I rebuilt it for Obsidian. Pure CSS, nothing
bundled: no artwork, no fonts, no images, just gradients and shadows doing
the work the way they did in 2005.

![Aqua in light mode](screenshots/main.png)

This isn't Tahoe or Liquid Glass, and it isn't Apple Notes yellow either —
it's 2005, Tiger, the crystal era.

The idea I kept coming back to while making it: a theme should feel native
and stay out of your way. If you notice the theme while you're writing,
it's probably doing something wrong. So the chrome is unmistakably Aqua,
but the note itself stays quiet — a white page on a grey desk, Lucida-style
type, and nothing competing with your text.

## What's in it

- **Pinstriped window chrome** on title bars, toolbars, tab wells, the
  ribbon, status bar, modals and the command palette
- **Crystal push buttons** — glossy pills, with the blue glowing default
  button for primary actions, and jelly toggles and slider thumbs
- **Traffic lights** (red / yellow / green, in Mac order, with hover
  glyphs) wherever Obsidian draws its own frame; with the native macOS
  frame you get the real ones
- **Blue jelly scrollbars** on pinstriped tracks, arrow buttons included
- **Finder source-list sidebar** — pale blue-grey, glossy blue selection
  bar, Aqua folder icons in the file explorer, and a plain hierarchy
  list in the tags pane — nested tags indented with a guide line,
  counts quiet on the right
- **Capsule search fields** and inset input wells, the way Aqua fields
  always looked
- **Graphite appearance**, the same Blue-or-Graphite choice Mac OS X
  offered in System Preferences — it re-tints everything, selection,
  scrollbars, tags and all, not just the accent colour
- **A dark mode** classic Aqua never had: graphite windows, crystal
  controls kept readable. It's an interpretation, and I tried to make it
  feel like the one Apple would have shipped. I keep the layers pulled
  apart — page, sidebar, borders — so it stays readable, and code blocks
  (cool inset wells) never blur into blockquotes (warm paper); wide
  tables fade a shadow in at the edge when there's more to scroll to

Every surface is styled, not just the editor: headings, links, tags,
tasks, callouts (all types), blockquotes, tables with Finder list-view
stripes, code blocks and syntax colours, properties in a quiet inset well, Canvas, Bases, graph, settings, menus, notices — and the mobile
interface, with touch-sized crystal controls and source-list drawers.

![Aqua in dark mode](screenshots/aqua-desktop-dark-reading.png)

![Graphite, the other appearance](screenshots/aqua-desktop-graphite-light.png)

![Mobile, same crystal](screenshots/aqua-mobile-light.png)

## Options

Install the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings)
plugin if you want to tweak things:

- **Appearance** — Blue (default) or Graphite. Obsidian's own accent
  colour setting has no effect here; these two are the whole choice,
  exactly as they were in System Preferences
- **Document page** — Sheet (default; white page on a grey desk, like
  Tiger's Preview) or Flat (edge to edge)
- **Pinstripe intensity** — Normal (default), Subtle, or Off
- **Typeface** — Lucida Grande style (default) or your system default.
  Lucida Grande ships with macOS; on Windows/Android the stack falls
  back to system fonts, so it will look a little different from the
  screenshots there
- **Interface font size** — 11–16px (default 13)

Without Style Settings the defaults are complete; you don't need it.

## Install

From the community directory: **Settings → Appearance → Themes → Manage**,
search for **Lambda23 Aqua**, install and use. Listing:
https://community.obsidian.md/themes/lambda23-aqua

Manual install works too: copy `manifest.json` and `theme.css` into
`<your-vault>/.obsidian/themes/Lambda23 Aqua/`, then select **Lambda23 Aqua** under
**Settings → Appearance → Themes**.

Requires Obsidian 1.9.0 or later. Desktop and mobile both work.

## Known limitations

- Editing-mode blockquotes have a square right edge while reading mode is
  rounded. Obsidian's per-line editor DOM has no first/last-line markers,
  and rounding every line looks worse, so I left it.
- White text on the crystal default button doesn't reach WCAG AA contrast.
  That's faithful to the original; everything else I kept readable.
- The traffic lights only appear where Obsidian draws its own window
  frame. On macOS with the native frame, they're Apple's real buttons.

## License & disclaimer

GPL-3.0. Copyright (C) 2026 lambda23kimi.

Lambda23 Aqua is an independent tribute theme, inspired by the classic Mac OS X Aqua interface. It contains no Apple artwork, fonts
or assets — every effect is drawn with CSS. It is not affiliated with or
endorsed by Apple Inc. Mac OS X and Aqua are trademarks of Apple Inc.
