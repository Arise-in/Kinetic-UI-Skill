# Apple Design Skill Copy Map (Source -> Destination)
> **Summary:** Exact file-by-file mapping of the 31 high-leverage Markdown files to copy from `dickwu/apple-design-skill` into `premium/references/`, plus what to skip.
> **Load when:** Setting up, syncing, or updating the `references/` directory inside the `premium` skill repository.

## Source Repository
- Repository: `https://github.com/dickwu/apple-design-skill`
- License note: The skill wrapper, curated guides (`liquid-glass.md`), `cross-platform.md`, and `heritage.md` are MIT-licensed; files inside `references/hig/` reproduce Apple's public Human Interface Guidelines text with source attribution at the top of each file.

---

## Exact Copy Table (31 Files Total)

### 1. Always-Load Core -> `premium/references/core/` (7 Files)
Copy these first. They govern every UI/UX design or review.

| # | Exact Source Path in `dickwu/apple-design-skill` | Exact Destination Path in `premium/` |
| --- | --- | --- |
| 1 | `references/hig/design-principles.md` | `references/core/design-principles.md` |
| 2 | `references/hig/accessibility.md` | `references/core/accessibility.md` |
| 3 | `references/hig/layout.md` | `references/core/layout.md` |
| 4 | `references/hig/typography.md` | `references/core/typography.md` |
| 5 | `references/hig/color.md` | `references/core/color.md` |
| 6 | `references/hig/dark-mode.md` | `references/core/dark-mode.md` |
| 7 | `references/cross-platform.md` | `references/core/cross-platform.md` |

### 2. Visual & Interaction Craft -> `premium/references/craft/` (12 Files)
Copy these for visual restraint, materials, copy, states, and anti-template craft.

| # | Exact Source Path in `dickwu/apple-design-skill` | Exact Destination Path in `premium/` |
| --- | --- | --- |
| 8 | `references/hig/materials.md` | `references/craft/materials.md` |
| 9 | `references/hig/liquid-glass.md` | `references/craft/liquid-glass.md` |
| 10 | `references/hig/motion.md` | `references/craft/motion.md` |
| 11 | `references/hig/branding.md` | `references/craft/branding.md` |
| 12 | `references/hig/icons.md` | `references/craft/icons.md` |
| 13 | `references/hig/app-icons.md` | `references/craft/app-icons.md` |
| 14 | `references/hig/writing.md` | `references/craft/writing.md` |
| 15 | `references/hig/feedback.md` | `references/craft/feedback.md` |
| 16 | `references/hig/loading.md` | `references/craft/loading.md` |
| 17 | `references/hig/modality.md` | `references/craft/modality.md` |
| 18 | `references/hig/onboarding.md` | `references/craft/onboarding.md` |
| 19 | `references/heritage.md` | `references/craft/heritage.md` |

### 3. Core UI Components -> `premium/references/components/` (12 Files)
Copy these for standard navigation, actions, overlays, forms, and lists.

| # | Exact Source Path in `dickwu/apple-design-skill` | Exact Destination Path in `premium/` |
| --- | --- | --- |
| 20 | `references/hig/buttons.md` | `references/components/buttons.md` |
| 21 | `references/hig/menus.md` | `references/components/menus.md` |
| 22 | `references/hig/tab-bars.md` | `references/components/tab-bars.md` |
| 23 | `references/hig/sidebars.md` | `references/components/sidebars.md` |
| 24 | `references/hig/toolbars.md` | `references/components/toolbars.md` |
| 25 | `references/hig/search-fields.md` | `references/components/search-fields.md` |
| 26 | `references/hig/sheets.md` | `references/components/sheets.md` |
| 27 | `references/hig/alerts.md` | `references/components/alerts.md` |
| 28 | `references/hig/popovers.md` | `references/components/popovers.md` |
| 29 | `references/hig/entering-data.md` | `references/components/entering-data.md` |
| 30 | `references/hig/text-fields.md` | `references/components/text-fields.md` |
| 31 | `references/hig/lists-and-tables.md` | `references/components/lists-and-tables.md` |

### Optional Add-Ons (Copy Only If Your App Uses Them)
- **Dashboards / Analytics:** `references/hig/charts.md`, `references/hig/charting-data.md` -> `references/components/`
- **AI Features:** `references/hig/generative-ai.md`, `references/hig/machine-learning.md` -> `references/craft/`
- **iOS / macOS Platform Specifics:** `references/hig/designing-for-ios.md`, `references/hig/designing-for-macos.md` -> `references/core/`

---

## What NOT to Copy (~95+ Files)
- **Root wrappers replaced by your `premium/SKILL.md`:** `SKILL.md`, `README.md`, `AGENTS.md`, `.cursorrules`, `GEMINI.md`, `scripts/pull-hig.mjs`, `references/hig-lookup.md`, `references/code-audit.md`.
- **Niche / Apple-hardware-only HIG files:** `designing-for-iphone-duo.md`, `designing-for-games.md`, `airplay.md`, `app-clips.md`, `apple-in-app-purchase.md`, `apple-pay.md`, `apple-pencil-and-scribble.md`, `augmented-reality.md`, `dock-menus.md`, `game-controls.md`, `gyro-and-accelerometer.md`, `live-viewing-apps.md`, `nfc.md`, `printing.md`, `sign-in-with-apple.md`, `siri.md`, `snippets.md`, `widgets.md`, `live-activities.md`, etc.

---

## Tip: Add the 3-Line Header When Copying
If you want maximum token efficiency on copied files, prepend the 3-line summary header to each copied file:
```markdown
# <Title>
> **Summary:** <1-sentence summary of the rules in this file.>
> **Load when:** <Exact UI element or review trigger.>
```
