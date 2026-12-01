# Companion Design & Performance Tools (Optional External Stack)
> **Summary:** Five optional external open-source tools/MCPs that complement the `premium` skill for anti-slop web audits, design-system cloning, responsive bug fixing, Chrome DevTools performance profiling, and 3D assets.
> **Load when:** Setting up an AI coding environment (Claude Code, Cursor, Codex, Antigravity) or choosing external auditing/profiling tools alongside `premium`.

These tools are **external companions**—they do not replace `premium/theory/` or `premium/references/`.

| # | Tool / Repo | What It Does | Quick Install / Usage |
| --- | --- | --- | --- |
| 1 | **impeccable** (`github.com/pbakaus/impeccable`) | Strips generic AI-default visual tropes from web designs. | `npx impeccable install` |
| 2 | **awesome-design-md** (`github.com/VoltAgent/awesome-design-md`) | Supplies curated `DESIGN.md` design-system specs (fonts, colors, spacing) to match established visual languages. | Copy a site's `DESIGN.md` from `getdesign.md` into your project. |
| 3 | **web-design-guidelines** (`github.com/vercel-labs/agent-skills`) | Audits and fixes broken buttons, forms, accessibility, and mobile web layouts. | `npx skills add vercel-labs/agent-skills --skill web-design-guidelines` |
| 4 | **chrome-devtools-mcp** (`github.com/ChromeDevTools/chrome-devtools-mcp`) | Live Chrome DevTools MCP for measuring real load speed, layout shifts (CLS), frame traces, and network bottlenecks. | `claude mcp add chrome-devtools -- npx chrome-devtools-mcp@latest` |
| 5 | **img2threejs** (`github.com/img2threejs/img2threejs`) | Converts a static photo into an interactive 3D Three.js object. | `npx --yes img2threejs@latest install` |

## Integration Rule
If any external tool suggests **shimmer skeletons**, **flat 1px borders on glass**, **Euler spring integration**, or **debug-build benchmarks**, `premium/theory/14-anti-slop-and-design-donts.md` and `premium/theory/01`–`08` strictly override it.
