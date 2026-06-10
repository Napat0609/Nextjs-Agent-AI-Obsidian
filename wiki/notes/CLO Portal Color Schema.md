---
type: note
title: CLO Portal Color Schema
created: 2026-06-10
updated: 2026-06-10
tags: [frontend, design-tokens, figma]
sources: 0
status: developing
---

# CLO Portal Color Schema

Color schema for the CLO Portal frontend, extracted from the [napat.s team library Figma file](https://www.figma.com/design/Zc3tOHextu0EneAjTRBFqo/napat.s-s-team-library?node-id=0-1) and wired into the Next.js app (`Nextjs-AI-agent`) as Tailwind v4 `@theme` design tokens in `src/app/globals.css`.

## Tokens

| Token | Hex | Role |
| --- | --- | --- |
| `background` | `#FAFAFA` | App background |
| `foreground` | `#000000` | Primary text |
| `foreground-muted` | `rgba(0,0,0,0.8)` | Secondary text |
| `surface` | `#FFFFFF` | Cards / panels |
| `neutral` | `#C4C4C4` | Borders / placeholders |
| `primary` | `#007BE5` | Brand blue (links, accents) |
| `primary-bright` | `#18A0FB` | Bright accent |
| `primary-strong` | `#208BE8` | Emphasis / active |
| `primary-surface` | `#EDF5FA` | Tinted backgrounds |
| `button` | `#56CCF2` | Default button fill |
| `button-hover` | `#359DD9` | Button hover state |
| `accent` | `#FFEB00` | Highlight / warning accent |

Dark mode overrides `background` (`#0A0A0A`), `foreground` (`#EDEDED`), `surface` (`#171717`), and `primary-surface` (`#0D2436`).

## Usage

Tokens resolve to Tailwind utilities, e.g. `bg-primary`, `text-foreground-muted`, `bg-surface`, `hover:bg-button-hover`.

PR: https://github.com/Napat0609/Nextjs-AI-agent/pull/1
