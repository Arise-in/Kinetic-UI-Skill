<div align="center">

# Kinetic UI Skill

**Precision UI/UX Design, Computational Motion Physics, High-Velocity Scroll, Optical Materials & Low-Memory Engineering Skill**

*A modular, token-efficient agent skill where designing or shipping UI without reading the matching theory and platform references is a critical violation.*

<p>
  <a href="https://github.com/Arise-in/kinetic-ui-skill/stargazers">
    <img src="https://img.shields.io/github/stars/Arise-in/kinetic-ui-skill?style=flat-square&color=111827" alt="GitHub Stars" />
  </a>
  <a href="https://github.com/Arise-in/kinetic-ui-skill/network/members">
    <img src="https://img.shields.io/github/forks/Arise-in/kinetic-ui-skill?style=flat-square&color=1f2937" alt="GitHub Forks" />
  </a>
  <a href="https://github.com/Arise-in/kinetic-ui-skill/commits/main">
    <img src="https://img.shields.io/github/last-commit/Arise-in/kinetic-ui-skill?style=flat-square&color=0f766e" alt="Last Commit" />
  </a>
  <a href="https://github.com/Arise-in/kinetic-ui-skill">
    <img src="https://hits.seeyoufarm.com/api/count/incr/badge.svg?url=https%3A%2F%2Fgithub.com%2FArise-in%2Fkinetic-ui-skill&count_bg=%230F172A&title_bg=%23334155&title=HITS&edge_flat=true" alt="Hit Counter" />
  </a>
</p>

</div>

---

## The Concept: Design as Physics, Not Vibe Prompts

Most design skills fail for two predictable reasons:
- **Monolithic prompt bloat:** Dumping 10,000 lines of rules into one giant file burns context tokens and causes agents to skim or ignore the rules that actually matter.
- **Vague aesthetic fluff:** Telling an agent *"make it clean, modern, and smooth"* produces generic templates—`1px` wireframe borders slapped onto flat frosted glass, jarring shimmer loaders, frame-dependent Euler jitter, and 30 FPS fling jank on constrained hardware.

**Kinetic UI Skill** replaces vague taste prompts with a **three-layer modular execution system**:

1. **The Gatekeeper Law (`SKILL.md`):** Designing, reviewing, or writing UI, motion, gesture, scroll, or loading code without first loading the matching reference modules is a hard violation.
2. **3-Line Lazy Disclosure (Low-Token Architecture):** Every module in `theory/` opens with an exact 3-line header (`# Title`, `> **Summary:**`, `> **Load when:**`). The agent inspects the Fast Routing Table (or lines 1–3 only) and loads **just the 4–8 files** required for the active task—never the entire repository.
3. **Strict Conflict-Precedence & Evidence Discipline:** Every rule separates verified platform specs (Apple `pt`, Android `dp`, WCAG 2.2 `px`), real physical/optical math (analytical springs, Snell/Fresnel glass optics, Weber-Fechner perceptual curves), and design heuristics. Hard laws (**Accessibility**, **No Shimmer**, **No 1px Glass Borders**, **Continuous-Time Physics**) automatically override generic web defaults.

### Agentic Execution Flow

```mermaid
flowchart TD
    A["User Request (Design / Audit / Motion / Scroll / Player)"] --> B["Read SKILL.md (Mandatory Gatekeeper)"]
    B --> C["Scan Fast Routing Table & 3-Line File Headers"]
    C --> D["Load Only 4-8 Relevant Modules (Low Token Cost)"]

    D --> E1["Core Theory (theory/00-17)"]
    D --> E2["Apple HIG Subset (references/core, craft, components)"]

    E1 --> F["Phase Zero Audit & Baseline (Release/Profile Only)"]
    E2 --> F

    F --> G["Apply Conflict-Precedence Law"]
    G --> G1["1. Accessibility & Hard DON'Ts (14-anti-slop, 07-no-shimmer)"]
    G --> G2["2. Continuous-Time Physics & Low-Memory (01-06)"]
    G --> G3["3. Spatial, Optical Materials & 58 UX Laws (09-13, 15-17)"]

    G1 --> H["Build Real Code or Concrete Framework Fixes"]
    G2 --> H
    G3 --> H

    H --> I{"Pre-Ship Gate (08-validation & 14-anti-slop)"}
    I -- "Any Critical / Grade F" --> J["Fix Violations (Zero Shimmer, Contrast, Physics, Leaks)"]
    J --> I
    I -- "Verified Pass (Grade A / B)" --> K["Deliver Code + Exact 4-Bullet Measured Report"]
```

---

## Agentic Installation

This repo ships with native entry points for every major agent (`SKILL.md`, `AGENTS.md`, `GEMINI.md`, `CLAUDE.md`, and `.cursorrules`) right at the root.

### Option 1: Skills CLI (Fastest)

Works across Claude Code, Cursor, Codex, Antigravity, Windsurf, and OpenCode:

```bash
npx skills add Arise-in/kinetic-ui-skill
```

Agent-specific variants:

```bash
npx skills add Arise-in/kinetic-ui-skill -a claude-code   # Claude Code
npx skills add Arise-in/kinetic-ui-skill -a cursor        # Cursor
npx skills add Arise-in/kinetic-ui-skill -a antigravity   # Antigravity / Gemini
npx skills add Arise-in/kinetic-ui-skill -g               # User-wide install
```

### Option 2: Autonomous Agent Bootstrap Prompt

Paste this directly into **Claude Code, Cursor, Codex, Windsurf, or Antigravity** so the agent installs and registers the skill automatically:

```text
Clone https://github.com/Arise-in/kinetic-ui-skill.git into my project's skills folder (e.g., .claude/skills/kinetic-ui or .agents/skills/kinetic-ui). Register SKILL.md in my project rules file (.cursorrules, CLAUDE.md, AGENTS.md, or GEMINI.md) with a mandatory gatekeeper rule: before designing, reviewing, or modifying any UI, layout, surface, animation, gesture, scrolling list, video player interaction, or loading state, always read SKILL.md first, load only the 4–8 relevant files from theory/ and references/ using their 3-line headers, and never violate theory/14-anti-slop-and-design-donts.md.
```

### Option 3: Manual Setup by Agent

- **Claude Code:**
  ```bash
  git clone https://github.com/Arise-in/kinetic-ui-skill.git ~/.claude/skills/kinetic-ui
  ```
- **Cursor:**
  ```bash
  git clone https://github.com/Arise-in/kinetic-ui-skill.git .cursor/skills/kinetic-ui
  ```
  Keep or include its `.cursorrules` in your project root.
- **Gemini CLI / Antigravity:**
  ```bash
  git clone https://github.com/Arise-in/kinetic-ui-skill.git .agents/skills/kinetic-ui
  ```
  Keep or reference its `GEMINI.md` in your workspace rules.
- **Codex / Windsurf / Other Agents:**
  ```bash
  git submodule add https://github.com/Arise-in/kinetic-ui-skill.git .design-skills/kinetic-ui
  ```
  Point `AGENTS.md`, `.windsurfrules`, or `.ai-rules` to `.design-skills/kinetic-ui/SKILL.md`.

---

## Repository Structure

```text
kinetic-ui-skill/
├── README.md
├── LICENSE                                      # MIT License (with Apple HIG attribution note)
├── SKILL.md                                     # Master gatekeeper law, precedence rules & lazy-load router
├── AGENTS.md                                    # Universal entry point (Codex, OpenCode, Windsurf, contributors)
├── GEMINI.md                                    # Gemini CLI & Antigravity entry point
├── CLAUDE.md                                    # Claude Code entry point
├── .cursorrules                                 # Cursor entry point
├── APPLE-HIG-COPY-MAP.md                        # Exact source -> destination map for the 31 Apple HIG files
├── COMPANION-TOOLS.md                           # 5 optional external companion tools & MCPs
├── theory/                                      # 18 modular, evidence-labeled theory & engineering files
│   ├── 00-architectural-laws-and-audit.md       # Architectural restrictions, Phase Zero audit & execution order
│   ├── 01-precision-motion-engine.md            # Continuous-time 2nd-order spring, 3rd-order prefilter & handoff
│   ├── 02-fling-physics-and-rubberbanding.md    # Exponential fling decay, continuous projection & tanh overscroll
│   ├── 03-hysteresis-predictive-touch.md        # Hysteresis FSM, WLS velocity, <=8ms prediction, Weber-Fechner
│   ├── 04-video-player-gesture-suite.md         # 28dp edge guard, power-law vertical-gear scrub, ±10s, 2x, HUD
│   ├── 05-high-velocity-scroll-and-images.md    # Virtualization, P0-P3 image queue, zero rebuilds, A/B/C tests
│   ├── 06-gpu-thermal-and-low-memory.md         # 60/90/120Hz budgets, 450/40 px/s hysteresis, 1GB RAM <=15% cache
│   ├── 07-breathing-skeleton-system.md          # Apple TV-grade breathing opacity (0.92-1.00, 2.8s), NO SHIMMER
│   ├── 08-validation-benchmarks-and-grades.md   # Math tests, noisy gesture sims, Release benchmarks, Grades A-F
│   ├── 09-spatial-design-and-layout.md          # Safe areas, 4pt/8pt scales, concentric radii, targets, grids, ratios
│   ├── 10-materials-frosted-vs-liquid-glass.md  # Frosted blur vs. Apple Liquid Glass Snell/Fresnel optics & DON'Ts
│   ├── 11-color-elevation-and-dark-mode.md      # OKLCH/P3, WCAG 2.2 contrast math, dark luminance elevation, scrims
│   ├── 12-typography-optical-hierarchy.md       # Optical sizing, tracking, mandatory tabular-nums, Dynamic Type
│   ├── 13-ui-states-and-microcopy.md            # 6 mandatory UI states, verb-first copy, capitalization, feedback
│   ├── 14-anti-slop-and-design-donts.md         # Hard DON'T blacklist & pre-ship "Remove One Accessory" test
│   ├── 15-ux-motion-20-principles.md            # 20 UX motion & choreography principles with concrete timings
│   ├── 16-ui-interaction-principles.md          # 19 tactile, feedback, CLS, undo, validation & toast laws
│   └── 17-ux-psychology-and-flow-patterns.md    # 19 psychology & flow laws (Jakob, FLIP, poka-yoke, Postel...)
└── references/                                  # 31 curated upstream Apple HIG reference files
    ├── core/                                    # 7 always-load core HIG + cross-platform translation
    ├── craft/                                   # 12 visual, material, Liquid Glass, writing & heritage guides
    └── components/                              # 12 core UI component HIG pages
```

---

## Signature Laws Enforced

| Domain | Core Standard |
| --- | --- |
| **Motion Physics** | Continuous-time analytical 2nd-order damped springs + exact 3rd-order jerk-smoothing target prefilter ($\tau_f = 0.015\text{ s}$, $a(0)=0$ from rest), monotonic timestamps, velocity handoff ($\lvert v_0\rvert \ge 50\text{ px/s}$), and two-frame unlock stability ($p \ge 0.85$, $\lvert v\rvert \le 80\text{ px/s}$). |
| **Fling & Overscroll** | Continuous exponential decay $v(t) = v_0 e^{-\lambda t}$ with $\lambda = -1000\ln(d)$, continuous landing projection $x_0 + v_0/\lambda$, and hyperbolic rubber-banding $f(x) = D_{max}\tanh(0.55x / D_{max})$. |
| **Touch & Video Player** | Dual-threshold hysteresis FSM ($T_{high} > T_{low}$), timestamp-aware WLS velocity, visual-only prediction ($h \le 8\text{ ms}$), perceptual brightness/volume $B(u) = (100^u - 1)/99$, power-law vertical-gear scrubber with anti-teleport re-anchoring, stackable $\pm 10\text{ s}$ double-tap, $2.0\times$ long-press, phase-plane swipe-down dismissal ($T_{high}=0.45, T_{low}=0.30$), and 3.5 s auto-hide HUD. |
| **Scroll & 1 GB RAM** | Adaptive list virtualization, bounded P0–P3 velocity-aware image pipeline, zero per-frame whole-list rebuilds, 450/40 px/s GPU rendering hysteresis, independent OS thermal signals, image cache $\le 15\%$ heap ceiling, `SurfaceView` preference, playback-aware background suspension, and A/B/C diagnostic isolation. |
| **Breathing Skeletons** | **STRICTLY NO SHIMMER.** Stationary cosine opacity breathing ($\alpha \in [0.92, 1.00]$, $T_{cycle} = 2.8\text{ s}$) on one shared clock, 120 ms anti-flash delay, 120–180 ms fade-in, and automatic static freeze under flings, thermal/memory pressure, or reduced motion. |
| **Materials & Glass** | Separates isotropic **Frosted Glass** from **Apple Liquid Glass** (Snell edge refraction, Schlick Fresnel specular highlights, adaptive legibility). **NO flat `1px` hairline borders on glass**, **NO glass-on-glass**, **NO Liquid Glass on scrolling content cards**. |
| **Spatial, Color & Type** | Keeps Apple `pt`, Android `dp`, and WCAG 2.2 `px` strictly separate; OKLCH perceptual ramps; computed WCAG 2.2 contrast ($\ge 4.5:1$ body, $\ge 3:1$ large/UI); dark-mode luminance stepping; mandatory `tabular-nums` for live timers and scrubbers. |
| **Verification & Grades** | Release/Profile-only benchmarking (never Debug), math unit tests, $\pm 2\text{–}4\text{ px}$ / 8–25 ms noisy gesture sims, Grade A–F rubric, and an exact 4-bullet final report contract. |

---

## Contributing & Pull Requests Welcome

A combination of **new tested theory, real-world scales, framework benchmarks, and sharp refinements** is highly appreciated—please open a Pull Request!

To keep `kinetic-ui-skill` lean, honest, and token-efficient, every PR adding or updating a module should follow four rules:
1. **Modular, Not Monolithic:** One focused domain per `.md` file inside `theory/`—never dump unrelated topics into one giant file.
2. **Strict 3-Line Header:** Start every file with `# <Title>`, `> **Summary:** ...`, and `> **Load when:** ...`, and register one routing row in `SKILL.md`.
3. **Evidence-Labeled:** Clearly distinguish verified platform specs, accessibility standards, physical/mathematical laws, and design heuristics—never present a taste heuristic as a law.
4. **Respect Precedence:** Ensure new rules align with `14-anti-slop-and-design-donts.md` and `07-breathing-skeleton-system.md`.

---

## Credits & Acknowledgments

A huge thank-you to the platform teams, researchers, standards bodies, and open-source maintainers whose public documentation, specifications, and craft made this skill possible:

- **Apple Developer Program & Human Interface Guidelines** — Official [Liquid Glass](https://developer.apple.com/documentation/technologyoverviews/liquid-glass), [Icon Composer](https://developer.apple.com/icon-composer/), Layout, Accessibility, Typography, Materials, and App Icons guidance.
- **[dickwu/apple-design-skill](https://github.com/dickwu/apple-design-skill)** — For the clean, open-source Apple HIG Markdown architecture, cross-platform vocabulary translations, curated Liquid Glass guide, and design-heritage framework.
- **Google / Android Developers & Material Design** — Android accessibility target guidance (`48dp`), window size classes, and Material layout/metrics documentation.
- **Microsoft Fluent 2 & Microsoft Learn** — Global `4px` spacing ramp, proximity/whitespace fundamentals, and adaptive window-size breakpoint guidance.
- **W3C WAI (WCAG 2.2)** — Normative relative luminance contrast math and Target Size Minimum (AA) / Enhanced (AAA) criteria.
- **IBM Carbon, MDN Web Docs, web.dev & Nielsen Norman Group** — Spacing token scales, CSS box model, responsive web foundations, response-time thresholds (`0.1s / 1s / 10s`), and progressive disclosure research.
- **Open-Source Ecosystem & UX Pioneers** — Paul Bakaus ([impeccable](https://github.com/pbakaus/impeccable)), [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md), [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills), [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp), [img2threejs](https://github.com/img2threejs/img2threejs), plus the interaction craft established by Radix, Floating UI, Sonner, Vaul, Don Norman, Ben Kamens, and Larry Tesler.

---

## Star History

<a href="https://www.star-history.com/?repos=arise-in%2Fkinetic-ui-skill&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=arise-in/kinetic-ui-skill&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=arise-in/kinetic-ui-skill&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=arise-in/kinetic-ui-skill&type=date&legend=top-left" />
 </picture>
</a>

---

<div align="center">

**Crafted with precision by [Arise-in](https://github.com/Arise-in)**  
*No shimmer. No 1px glass wireframes. No Euler jitter. Measure everything.*

</div>
