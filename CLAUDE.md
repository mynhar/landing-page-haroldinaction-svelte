# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Directory Is

This is a **design system reference**, not a runnable project. It contains no package.json, no build tools, and no source code. Its sole purpose is to document the visual language of the Svelte website so it can be faithfully reproduced when implementing the `haroldinaction` landing page.

The authoritative source is [DESIGN.md](DESIGN.md). The [assets/](assets/) folder holds profile photos, a CV PDF, and SVG/PNG logos for the tech stack section.

## Design System Summary

**Concept:** Editorial broadsheet — serif voice, pure white canvas, single ember accent, no shadows.

### Color Tokens
| Token | Value | Use |
|---|---|---|
| `--color-svelte-ember` | `#d43008` | Only accent — brand wordmark, in-text links, arrow CTAs |
| `--color-ink` | `#262626` | Primary body text, nav, button labels |
| `--color-carbon` | `#141414` | Headlines and display copy |
| `--color-paper` | `#ffffff` | Page canvas everywhere |
| `--color-fog` | `#f2f2f2` | Input fields, hover washes |
| `--color-slate` | `#666666` | Secondary/muted text |
| `--color-obsidian` | `#000000` | Input borders, focus states |

### Typography
Three font families with strict role separation:
- **EB Garamond** (`--font-eb-garamond`) — body copy at 22px / line-height 1.5
- **Fira Sans** (`--font-fira-sans`) — all UI chrome (nav, buttons, tags, inputs) at 10–20px
- **DM Serif Display** (`--font-dm-serif-display`) — display headlines only at 54px / line-height 1.2, used sparingly (≤4 times per page)

### Layout
- Max-width: 1200px, single centered column
- Section gap: 40px; card padding: 48px; major section vertical padding: 100px
- Hero: two-column (left = headline + CTA, right = illustration)
- No sidebars, no modals, single uninterrupted scroll

### Component Rules
- **CTAs:** Uppercase text links with trailing `→`, never boxed buttons with fills
- **Border radius:** 4px for all content elements; 56px reserved exclusively for the nav/search pill
- **Shadows/elevation:** None — hierarchy comes from type size and whitespace only
- **Svelte Ember:** Never use as a button fill or card background; only for wordmark, links, and arrow CTAs

## CSS / Tailwind Setup

Copy the full `@theme` block from [DESIGN.md](DESIGN.md#L281) into Tailwind v4 config, or use the `:root` CSS custom properties block from [DESIGN.md](DESIGN.md#L212).

Google Fonts to load: `EB Garamond` (400), `Fira Sans` (400), `DM Serif Display` (500).
