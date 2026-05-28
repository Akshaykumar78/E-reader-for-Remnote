# E-Reader (Minimal eink) — RemNote Theme

A light, paper-like reading theme that ports the **Obsidian Minimal** theme's
`minimal-eink-light` scheme (by @kepano) onto RemNote.

## Look
- Parchment background (#faf6ef), serif body type (Charter / iA Writer Quattro V
  / Iowan Old Style / Georgia), 15px, line-height 1.45
- Navy heading ladder, burnt-amber accent (#c97b22)
- E-ink structure: ink-tan outlines instead of grey, flat panels (no shadows),
  outlined transparent tags, bold mono inline code
- Mint reader highlights; amber-tint selection

## Install
1. Settings -> Themes -> Build -> Upload theme
2. Select this zip
3. Switch RemNote to Light mode (Settings -> Interface)
Reset: Themes -> Manage (deactivate), or open remnote.com/notes?disableCustomCSS

## What carried over from Minimal — and what could not
Minimal is an Obsidian theme. About 90% of it targets Obsidian's own DOM,
CSS variables (--background-primary, --text-bold, etc.) and features, which do
not exist in RemNote. This theme ports the parts that have a RemNote equivalent:

PORTED (the readable design language):
- eink-light scheme behaviour: ink-coloured outlines, flat/shadowless panels,
  outlined transparent tags, bold mono inline code, internal links un-underlined
- parchment palette, serif stack, accent, headings, tables, blockquotes,
  code, cloze, dividers, selection, queue

NOT PORTABLE (no RemNote equivalent — silently omitted, not broken):
- Obsidian callouts, Style Settings panel, workspace/ribbon/tab/title-bar chrome
- graph view, canvas, properties, image grids/filters, colorful-frame
- plugin styling (Dataview, Kanban, Calendar, Git), mobile-specific rules
- the 14 other Minimal colour schemes (atom, ayu, nord, catppuccin, ...)

## Notes
- Built only on RemNote's documented stable rn-* classes and --rn-clr-* tokens
  (https://plugins.remnote.com/custom-css).
- A few hooks are best-effort: rn-text-heading-* (headings), bold/italic
  (Concept/Descriptor colour), checkbox state. Use the in-app CSS Selector
  Helper to confirm if any element is missed.
