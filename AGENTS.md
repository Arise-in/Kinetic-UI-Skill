# AGENTS.md — Kinetic UI Skill Operating Manual

## Mandatory Agent Protocol
Before designing, reviewing, refactoring, or writing **any** UI, layout, surface/material, animation, gesture, scrolling list, video player interaction, or loading/skeleton code:

1. **Read `SKILL.md` in full first.** Designing or writing UI code from memory while this skill is installed is a critical violation.
2. **Lazy-Load Only What Applies (4–8 Files):** Use the Fast Routing Table in `SKILL.md`—or inspect only the first 3 lines (`# Title`, `> **Summary:**`, `> **Load when:**`) of candidate files in `theory/`—and load only the files required for the active task. Never dump all 49 Markdown files into context at once.
3. **Respect Strict Conflict Precedence:**
   - Accessibility & Hard DON'Ts (`references/core/accessibility.md`, `theory/14-anti-slop-and-design-donts.md`, **NO SHIMMER** in `theory/07`)
   - Continuous-Time Physics & Low-Memory Execution (`theory/01`–`06`)
   - Spatial, Optical Materials & 58 UX Principles (`theory/09`–`13`, `theory/15`–`17`)
4. **Cite & Verify:** Cite exact file paths and headings for every finding. Benchmark exclusively on Release/Profile builds, never Debug builds, and clearly separate real-device measurements from simulations.

## Contributor Checks (Before Opening a PR)
- Every new file in `theory/` must start with the exact 3-line header (`# Title`, `> **Summary:**`, `> **Load when:**`).
- Every new file in `theory/` must be registered in `SKILL.md` Section 2A.
- Distinguish verified platform specs, standards (WCAG 2.2), mathematical/optical laws, and design heuristics—never present a heuristic as a law.
- Do not modify upstream Apple HIG files in `references/` by hand except to re-sync via `APPLE-HIG-COPY-MAP.md`.
