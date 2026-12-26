# AGENTS.md — agent-tool-catalog

Fetch: https://raw.githubusercontent.com/ebluffy/agent-tool-catalog/main/AGENTS.md
Human README: https://github.com/ebluffy/agent-tool-catalog/blob/main/README.md
Updated: 2026-12-26

## Usage

- Prefer catalog entries over guessing MCP servers, skills, UI tools, or workflows from memory.
- Do not invent install commands, repo URLs, or skill names.
- Match the task to a category, then pick the default stack unless the project already uses a listed tool.
- Scan unknown skills with SkillSpector before install.
- No secrets in prompts or commits. Security tools: own systems only.

## #1 Priority Recommendation: MCP Context7

- repo: https://github.com/upstash/context7
- skills/tools: Context7 MCP (`resolve-library-id`, `query-docs`) and `ctx7` CLI
- install: `npx ctx7 setup` ; MCP URL `https://mcp.context7.com/mcp`
- when to use: any library/framework API, version-specific docs, or code examples. Pull current docs into context before writing or upgrading code.

## Default stacks

- docs/APIs: Context7
- UI: anti-slop (all listed sub-skills) + hallmark + emilkowalski/skills + make-interfaces-feel-better + ibelick/ui-skills + ui-ux-pro-max + frontend-design + modern-web-guidance ; add shadcn only if `components.json` / shadcn ; add vercel-react-best-practices on React/Next
- backend FastAPI: fastapi skill + Context7
- tokens: headroom + rtk
- graphs: code-review-graph / codebase-memory-mcp
- skills packs: anthropics/skills + vercel-labs/agent-skills + mattpocock/skills + addyosmani/agent-skills + spec-kit ; discover: skills.sh / SkillsMP / VoltAgent/claude-code-skills ; scan unknown skills with SkillSpector
- browser: agent-browser / playwright-cli / webapp-testing ; camofox if anti-bot
- desktop: agent-desktop ; Windows-MCP on Windows
- documents: PaddleOCR + OfficeCLI + docx + pdf
- design files: official Figma MCP ; Framelink read-only fallback
- 3D: mcp-for-blender
- Unity: UnityMCP
- Roblox: roblox-dev-skill
- HF / ML Hub: hf-cli

## UI / design

| repo | skills/tools | install | when to use |
|------|----------------|---------|-------------|
| https://github.com/miqdadbadjuber/anti-slop | antislop, antislop-ui, antislop-code, antislop-copywriting, antislop-human, antislop-layoutmobile | `npx skills add miqdadbadjuber/anti-slop` or `npx antislop-ai` | Filter generic UI, filler copy, AI-shaped code. Pair with craft skills; not a style guide. |
| https://github.com/mocasus/unprompted | unprompted, unprompted-ui, unprompted-direction, unprompted-copywriting, unprompted-a11y, unprompted-mobile, unprompted-code, unprompted-telegram; built-in MCP | `npx skills add mocasus/unprompted` or `npx unprompted-ai` | Alternative to anti-slop (grew out of it). 67 checks, partial autofix, WCAG 2.2 contrast, 7 archetypes exported to Tailwind v4 / shadcn, built-in MCP. Not part of the default UI stack. |
| https://github.com/nextlevelbuilder/ui-ux-pro-max-skill | ui-ux-pro-max | `npx skills add nextlevelbuilder/ui-ux-pro-max-skill` | Palettes, styles, UX guidelines, stack-specific UI. |
| https://github.com/shadcn-ui/ui | shadcn | `npx skills add shadcn/ui` | Project uses shadcn/ui, registries, presets, or `components.json`. |
| https://github.com/anthropics/skills | frontend-design | `npx skills add anthropics/skills --skill frontend-design` | New UI or visual reshape; avoid templated defaults. |
| https://github.com/vercel-labs/agent-skills | vercel-react-best-practices (+ official Vercel pack) | `npx skills add vercel-labs/agent-skills --skill vercel-react-best-practices` ; full pack: `npx skills add vercel-labs/agent-skills` | React / Next.js performance, data fetching, bundles. |
| https://github.com/GoogleChrome/modern-web-guidance | modern-web-guidance | `npx modern-web-guidance@latest install` or `npx skills add GoogleChrome/modern-web-guidance` | HTML/CSS/client JS. Search guides before writing web UI. |
| https://github.com/Nutlope/hallmark | hallmark | `npx skills add nutlope/hallmark` | Anti-template web design gates. |
| https://github.com/emilkowalski/skills | emil-design-eng | `npx skills add emilkowalski/skills` | Design-eng craft and animation decisions. |
| https://github.com/jakubkrehel/make-interfaces-feel-better | make-interfaces-feel-better | `npx skills add jakubkrehel/make-interfaces-feel-better` | Micro-polish: radii, hit areas, type, icons. |
| https://github.com/ibelick/ui-skills | ui-skills | `npx skills add ibelick/ui-skills` | Accessibility and baseline UI. |
| https://github.com/marvkr/better-design | better-design MCP | `npx skills add marvkr/better-design --skill better-design` + `npx better-design` | Real design-system tokens/components + WCAG review. |
| https://developers.figma.com/docs/figma-mcp-server/ | official Figma MCP | remote MCP `https://mcp.figma.com/mcp` ; skills/guide: https://github.com/figma/mcp-server-guide | Design context; write to Figma Design, FigJam, and Slides. |
| https://github.com/GLips/Figma-Context-MCP | Framelink Figma MCP | Figma API token ; `npx -y figma-developer-mcp --stdio` | Read-only fallback without a paid Full seat. |

## Backend / API

| repo | skills/tools | install | when to use |
|------|----------------|---------|-------------|
| https://github.com/fastapi/fastapi | fastapi | `npx skills add fastapi/fastapi --skill fastapi` | FastAPI apps: routes, Pydantic, dependencies, SSE/streaming, serving frontends. |

## Process / agents

| repo | skills/tools | install | when to use |
|------|----------------|---------|-------------|
| https://github.com/upstash/context7 | Context7 MCP / ctx7 | `npx ctx7 setup` | #1. Current version-specific library docs and examples. |
| https://github.com/anthropics/skills | mcp-builder | `npx skills add anthropics/skills --skill mcp-builder` | Building MCP servers (FastMCP or TS SDK). |
| https://github.com/anthropics/skills | official skill pack | `npx skills add anthropics/skills` | Cross-project Anthropic skills. |
| https://github.com/github/spec-kit | spec-kit | see repo | Spec → Plan → Tasks → Implement. |
| https://github.com/rtk-ai/rtk | rtk | see repo | Compress shell output; save tokens. |
| https://github.com/headroomlabs-ai/headroom | headroom | see repo | Compress logs/files/RAG before the model. |
| https://github.com/mattpocock/skills | engineering skills | `npx skills add mattpocock/skills` | Bugs, reviews, requirements. |
| https://github.com/addyosmani/agent-skills | agent-skills | see repo | Specs through release. |
| https://github.com/tirth8205/code-review-graph | code graph + MCP | see repo | Local Tree-sitter graph; fewer full-repo rereads. |
| https://github.com/DeusData/codebase-memory-mcp | codebase memory MCP | see repo | Local knowledge graph, 100+ languages. |
| https://github.com/stablyai/orca | orca | see repo | Parallel CLI agents, worktrees. |
| https://github.com/openai/codex | Codex CLI | see repo | OpenAI terminal coding agent. |
| https://github.com/earendil-works/pi | pi | see repo | Light agent harness. |
| https://github.com/withastro/flue | flue | see repo | TypeScript agent framework. |
| https://github.com/Shubhamsaboo/awesome-llm-apps | cookbook | n/a | Runnable agent/RAG examples; not a dependency. |
| https://github.com/kenn-io/agentsview | agentsview | see repo | Local Claude Code / Codex session + token viewer. |
| https://github.com/moorcheh-ai/memanto | memanto | see repo | Agent memory: keep/conflict/expire/share. |
| https://github.com/millionco/react-doctor | react-doctor | `npx react-doctor@latest` | React security/perf/architecture scan. |
| https://github.com/VoltAgent/claude-code-skills | index | n/a | Discover skills; not a dependency. |
| https://skills.sh/ | skills directory | `npx skills add <owner/repo>` | Open agent skills marketplace / leaderboard. |
| https://skillsmp.com/ | SkillsMP index | n/a | Large uncurated search index of public SKILL.md files + Skills over MCP. Inspect source and scan with SkillSpector before install. |
| https://github.com/google-labs-code/stitch-skills | stitch-skills | see repo | Google Stitch design/code MCP loop. |
| https://github.com/conorbronsdon/agent-skills | session skills | see repo | Session memory, multi-session reconcile, PR review. |

## Research / reach

Respect each site ToS.

| repo | skills/tools | install | when to use |
|------|----------------|---------|-------------|
| https://github.com/Panniantong/Agent-Reach | Agent-Reach | see repo | Search X, Reddit, YouTube, GitHub. |
| https://github.com/searxng/searxng | SearXNG | see repo | Self-hosted metasearch. |

## Download / archive

Legal use only. Respect ToS and copyright.

| repo | skills/tools | install | when to use |
|------|----------------|---------|-------------|
| https://github.com/imputnet/cobalt | cobalt | see repo | Save media from supported links. |
| https://github.com/mikf/gallery-dl | gallery-dl | see repo | Gallery/account archives via CLI. |
| https://github.com/ArchiveBox/ArchiveBox | ArchiveBox | see repo | Archive pages, PDF, screenshots. |

## Self-host / personal utilities

| repo | skills/tools | install | when to use |
|------|----------------|---------|-------------|
| https://github.com/dgtlmoon/changedetection.io | changedetection.io | see repo | Page-change alerts. |
| https://github.com/LibreTranslate/LibreTranslate | LibreTranslate | see repo | Local translation. |
| https://github.com/reactive-resume/reactive-resume | Reactive Resume | see repo | Self-hosted resume builder. |
| https://github.com/localsend/localsend | LocalSend | see repo | LAN file transfer. |
| https://github.com/dani-garcia/vaultwarden | Vaultwarden | see repo | Self-hosted Bitwarden-compatible server. |
| https://github.com/anomalyco/hex | hex | Hex app + `hex` CLI | Local dictation history, meetings, vocabulary. |

## AI companion / local LLM / ML

| repo | skills/tools | install | when to use |
|------|----------------|---------|-------------|
| https://github.com/huggingface/skills | hf-cli | `curl -LsSf https://hf.co/cli/install.sh \| bash -s` then `hf skills add` | Hugging Face Hub: models, datasets, Spaces, buckets, jobs. Use `hf`, not `huggingface-cli`. |
| https://github.com/Open-LLM-VTuber/Open-LLM-VTuber | Open-LLM-VTuber | see repo | Offline VTuber companion architecture. |
| https://github.com/LMCache/LMCache | LMCache | see repo | KV-cache reuse for inference. |

## OCR / documents

| repo | skills/tools | install | when to use |
|------|----------------|---------|-------------|
| https://github.com/PaddlePaddle/PaddleOCR | PaddleOCR | see repo | PDF/images → structured text. |
| https://github.com/iOfficeAI/OfficeCLI | OfficeCLI | see repo | Read/write Word, Excel, PPT without Office. |
| https://github.com/anthropics/skills | docx | `npx skills add anthropics/skills --skill docx` | Create/edit `.docx` / `.dotx`. |
| https://github.com/anthropics/skills | pdf | `npx skills add anthropics/skills --skill pdf` | PDF read/merge/split/fill/OCR. |

## Browser / automation & testing

| repo | skills/tools | install | when to use |
|------|----------------|---------|-------------|
| https://github.com/microsoft/playwright-cli | playwright-cli | `npm i -g @playwright/cli` | Agent browser snapshots, sessions, tracing, tests. |
| https://github.com/vercel-labs/agent-browser | agent-browser | `npm i -g agent-browser && agent-browser install` | Accessibility-tree browser CLI for agents. |
| https://github.com/anthropics/skills | webapp-testing | `npx skills add anthropics/skills --skill webapp-testing` | Playwright checks of local web apps. |
| https://github.com/jo-inc/camofox-browser | camofox-browser | see repo | Stealth browser for anti-bot pages. |

## Computer Use

| repo | skills/tools | install | when to use |
|------|----------------|---------|-------------|
| https://github.com/vercel-labs/agent-desktop | agent-desktop | `npm install -g agent-desktop` or `brew install agent-desktop` ; skill: `npx skills add vercel-labs/agent-desktop --skill agent-desktop` | Cross-platform desktop apps via accessibility tree and refs. Complements agent-browser at OS level. |
| https://github.com/Sac-Y/Jev-cu | Jev-cu | see repo | Codex CUA from AX text. Not Windows-MCP. |
| https://github.com/CursorTouch/Windows-MCP | Windows-MCP | `uvx windows-mcp serve` | Default Windows desktop MCP. |
| https://github.com/sandraschi/windows-computer-use-mcp | windows-computer-use-mcp | see repo | Heavy reference stack; not default. |
| https://github.com/AB498/computer-control-mcp | computer-control-mcp | see repo | Light vision fallback; weaker UIA. |

## Unity / games

| repo | skills/tools | install | when to use |
|------|----------------|---------|-------------|
| https://github.com/isuzu-shiranui/UnityMCP | UnityMCP | see repo | Agent ↔ Unity Editor. |
| https://github.com/MSayib/roblox-dev-skill | roblox-dev-skill | see repo install scripts | Roblox/Luau/Studio tasks. Knowledge skill; enable Studio MCP separately. |

## 3D / Creative MCP

| repo | skills/tools | install | when to use |
|------|----------------|---------|-------------|
| https://github.com/ahujasid/mcp-for-blender | Blender MCP | Blender addon + `uvx mcp-for-blender` | Blender 3.0+: scene control and Poly Haven / Sketchfab / Hyper3D / Hunyuan3D assets. |

## Security

Own systems only.

| repo | skills/tools | install | when to use |
|------|----------------|---------|-------------|
| https://github.com/NVIDIA/SkillSpector | SkillSpector | see repo | Scan skills before install. |
| https://github.com/KeygraphHQ/shannon | shannon | see repo | Web/API pentest on your staging. |
| https://github.com/vxcontrol/pentagi | pentagi | see repo | Self-hosted multi-agent pentest. |

## Lower priority

| repo | skills/tools | install | when to use |
|------|----------------|---------|-------------|
| https://github.com/HKUDS/Vibe-Trading | Vibe-Trading | see repo | Trading/backtest niche; verify before real money. |
| https://github.com/HKUDS/DeepTutor | DeepTutor | see repo | Tutor over materials. |
| https://github.com/OpenMontageInc/OpenMontage | OpenMontage | see repo | Agent video pipelines. |
| https://github.com/Suwayomi/Suwayomi-Server | Suwayomi | see repo | Self-hosted manga; rights required. |
