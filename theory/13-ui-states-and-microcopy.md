# UI States Architecture, Microcopy & Feedback Craft
> **Summary:** Mandatory 6-state component/screen coverage (Default, Hover/Focus, Pressed, Breathing Loading, Actionable Empty, Recoverable Error), verb-specific microcopy laws, platform capitalization, and non-disruptive feedback rules.
> **Load when:** Designing or reviewing complete screen flows, interactive controls, forms, empty states, error messages, alerts, or UI button/label copy.

## 1. The 6 Mandatory States (No "Happy-Path-Only" Designs)

Every interactive control and data-backed screen must explicitly account for all six states before shipping:

| State | Requirement |
| --- | --- |
| **1. Default / Rest** | Clear hierarchy, verified contrast, stable hit target (`09-spatial-design-and-layout.md`). |
| **2. Hover & Keyboard Focus** | Distinct hover feedback on pointer devices; **high-contrast visible focus ring** ($\geq 3:1$) for keyboard/remote navigation. Never remove `:focus-visible` outlines without a stronger replacement. |
| **3. Pressed / Active** | Immediate tactile response on pointer-down (subtle opacity/scale/surface shift) so the user knows input registered on frame 0. |
| **4. Loading** | Content-matched **Breathing Skeleton** (`07-breathing-skeleton-system.md`, strictly NO shimmer, ~120 ms anti-flash delay) or determinate progress when duration is known. Never freeze the UI blank. |
| **5. Empty** | Never show a dead blank void. State clearly what belongs here and offer **one concrete next action** (e.g., "No saved shows yet — Browse catalog"). |
| **6. Error** | State plainly **what went wrong** and **how to recover** (e.g., "Couldn't load episodes — Check connection and retry" with a Retry button). Preserve user input on form errors. |

*(Plus **Disabled** where applicable: clearly visually distinct, non-focusable or clearly announced to screen readers, and never used to silently hide why an action is blocked when inline explanation helps.)*

---

## 2. Microcopy Laws (Clear, Direct, Action-First)

1. **Every Label Says What Happens:** Use specific verbs ("Save Changes", "Delete Episode", "Download HD")—never vague generic labels ("Submit", "OK", "Proceed", "Click Here").
2. **Terminology Consistency Across Flows:** Keep the exact action verb consistent from trigger to confirmation to feedback ("Publish" button -> "Publishing..." -> "Published").
3. **Platform-Correct Capitalization (Never Mix on One Screen):**
   - **Apple (iOS/macOS):** Title Case for buttons, menu items, navigation titles, and tabs; Sentence case for body copy, descriptions, and alerts (`references/craft/writing.md`).
   - **Android / Material / Modern Web:** Sentence case consistently across buttons, labels, and headings.
   - Mixing Title Case and Sentence case randomly across sibling buttons on the same screen is a High/Medium finding.
4. **Zero Robotic Apologies & Zero Jargon:** Ban "Oops!", "Uh oh!", "Something went wrong (Error 500)", "Invalid input", or internal database/API field names. Speak in what the user controls and recognizes.
5. **One Job Per Element:** Never cram two unrelated ideas into one badge, button, or helper string.

---

## 3. Feedback, Modality & Destructive Action Restraint

- **Inline Feedback Over Modal Alerts:** Show confirmations, validation, and status inline inside the interface or via a brief non-blocking toast/pill. Reserve blocking modal alerts strictly for **critical, irreversible, or destructive decisions** (`references/components/alerts.md`, `references/craft/modality.md`).
- **Never Alert on Launch:** Never interrupt app launch with promo modals, rating nags, or out-of-context permission prompts (`references/craft/onboarding.md`).
- **Destructive Actions:** Always pair irreversible destructive actions with an explicit warning naming what will be lost, a clearly styled destructive verb ("Delete Playlist", not "Yes"), and a safe `Cancel` path. For reversible actions, prefer immediate execution + **Undo** instead of an annoying confirmation dialog.
- **Dynamic Form Validation:** Validate inline after field blur or correction—never blast red error text while the user is still typing the first character, and never prepopulate or expose passwords.
