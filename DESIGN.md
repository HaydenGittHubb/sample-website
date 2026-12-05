# DESIGN.md — Hayden Woytowicz portfolio

Direction: editorial and restrained. Finance and consulting credibility, with Scandinavian whitespace. One accent colour, serif headlines, sans-serif for everything you read or compare. No gradients, no glass, no skill bars, no emoji icons.

Note: this direction comes from the brief and the brand assets supplied (GAC, Hydro Ottawa, RVezy and EDC logos, headshot). It was not benchmarked against a library of real sites.

## Colour

| Token | Light | Dark | Role |
|---|---|---|---|
| `--bg` | `#FAF9F6` | `#121417` | Page background (warm off-white) |
| `--surface` | `#FFFFFF` | `#1A1D21` | Cards, tiles, nav backdrop base |
| `--text` | `#1A1D20` | `#ECEDEE` | Headings and body text |
| `--text-muted` | `#5A626A` | `#A3ABB3` | Secondary text, dates, captions (5.9:1 on `--bg`) |
| `--border` | `#E5E7EB` | `#2A2F35` | Hairline dividers and card outlines |
| `--accent` | `#1E3A5F` | `#8FB3DC` | Primary buttons, links, focus ring, active nav. Classic navy, chosen over forest green because it sits naturally beside the navy and blue employer logos |
| `--accent-hover` | `#152A45` | `#A9C6E6` | Hover and pressed state of accent |
| `--accent-tint` | `#EEF2F7` | `#1E2A38` | Eyebrow pill and quiet hover backgrounds |
| `--on-accent` | `#FFFFFF` | `#0E1A28` | Text on accent buttons |

No success, warning or error colours are needed (the site has no forms). If a contact form is added later, use `#1F6F43` / `#9A6700` / `#B42318`.

Dark mode follows the visitor's system setting (`prefers-color-scheme`). No toggle.

## Typography

- Display: **Instrument Serif** 400 and italic (the family has no bold) — name, section titles, role and project titles, metric figures.
- Body and data: **Inter** 400, 500, 600 — body, nav, buttons, metrics labels.
- Numbers in metric tiles use Instrument Serif for the figure and Inter for the label.

| Token | Size / line height | Use |
|---|---|---|
| `--fs-display` | clamp(3rem, 8vw, 5.5rem) / 1.0 | Hero name |
| `--fs-h2` | clamp(2.25rem, 4.5vw, 3.25rem) / 1.1 | Section titles |
| `--fs-h3` | 1.5rem / 1.25 | Role titles, project titles |
| `--fs-lead` | 1.25rem / 1.55 | Hero subheadline and intro |
| `--fs-body` | 1rem / 1.65 | Body copy |
| `--fs-small` | 0.875rem / 1.5 | Dates, captions, nav |
| `--fs-eyebrow` | 0.75rem / 1.4, 0.12em tracking, uppercase, 600 | Eyebrow labels |

Body measure capped at 65ch.

## Spacing

8-based scale: `--s-1` 4px, `--s-2` 8px, `--s-3` 16px, `--s-4` 24px, `--s-5` 32px, `--s-6` 48px, `--s-7` 64px, `--s-8` 96px, `--s-9` 128px.

- Content width `--max` 1080px, side padding 24px (16px under 480px).
- Section spacing: `--s-8` vertical on desktop, `--s-7` on mobile.
- Sections are left-aligned. Only the contact block is centred.

## Shape and depth

- Radius: `--r-sm` 6px (tags, logo tiles), `--r-md` 12px (cards, tiles), `--r-pill` 999px (buttons, eyebrow, nav pill).
- Shadows: none at rest. One hover shadow `--shadow-hover: 0 6px 24px rgba(26,29,32,0.06)` on interactive cards only. Depth comes from hairline borders.

## Components

- **Primary button**: pill, `--accent` fill, `--on-accent` text, 600 weight. Hover `--accent-hover`. Focus 2px `--accent` outline, 3px offset. Disabled 40% opacity.
- **Secondary button**: pill, transparent, 1px `--text` border. Hover `--accent-tint` fill.
- **Quiet button / link**: `--accent` text, underline on hover, arrow glyph →.
- **Nav**: sticky, 72px, `--bg` at 80% with backdrop blur, hairline bottom border. Name left, links right, Contact as a small outline pill, Resume as a quiet link with download icon. Under 820px, a two-line hamburger opens a full-width sheet.
- **Metric tile**: white surface, hairline border, figure in serif at 2.5rem, label in small muted Inter.
- **Experience row**: editorial row, not a card stack. Left column (232px) holds a 160×72 logo tile plus dates, term type (Co-op, Part-time) and location. Right column holds title (serif), organisation and bullets with a short accent dash. Rows separated by hairlines. On phones the tile shrinks to 112×56 and sits beside the dates.
- **Project card**: surface, hairline border, `--r-md`, tag line, title, two-line summary, quiet link.
- **Skills**: grouped plain lists in three or four columns with small eyebrow headings. No bars, no percentages.
- **Footer**: hairline top border, name, year, small links.

## Imagery and icons

- Headshot: 4:5 crop, `--r-md`, placed beside the hero text on desktop, above it on mobile. Desaturate nothing.
- Employer logos: shown at true colour inside neutral white tiles (`--logo-tile`, stays light in dark mode) so mixed logo styles sit evenly. Never recoloured. Global Affairs Canada uses a crop of its navy building sign on a matching `#17222E` tile.
- The full GAC building photo is not used. Its sign is cropped for the GAC logo tile.
- Icons: inline SVG, 1.5px stroke, 20px, `currentColor` (download, arrow, mail, LinkedIn). No emoji.

## Motion

Fade up 16px over 600ms on first view via IntersectionObserver. Respect `prefers-reduced-motion` (no motion at all).
