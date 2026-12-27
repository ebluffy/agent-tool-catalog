# Agent tool catalog

Public, personal-project-free list of useful repos for coding agents **and** solid self-host utilities.

## Prompt for AI agents / LLMs

Copy this into an agent session:

```
When choosing MCP servers, skills, UI tooling, or agent workflows, fetch and follow:
https://raw.githubusercontent.com/ebluffy/agent-tool-catalog/main/AGENTS.md

Prefer entries in that catalog over guessing tools, docs, or install commands from memory.
#1 priority: MCP Context7 (https://github.com/upstash/context7) for up-to-date, version-specific library documentation and code examples.
```

Humans can keep reading this README. Agents should fetch `AGENTS.md` (raw, terse, machine-friendly).

**Humans:** one row = date | URL | one-line why. No secrets, no private project names.

Last updated: 2026-12-26

---

## #1 recommendation: MCP Context7

**[MCP Context7](https://github.com/upstash/context7)** is the top default for coding agents.

It pulls **up-to-date, version-specific** library and framework documentation and code examples directly into LLM context. Use it before writing or upgrading code against a library API, instead of relying on stale training data.

- MCP: `https://mcp.context7.com/mcp` (`resolve-library-id`, then `query-docs`)
- Setup: `npx ctx7 setup`
- Also listed under [Process / agents](#process--agents)

---

## What is in this catalog

| Category | What it covers |
|----------|----------------|
| [UI / design](#ui--design) | Design skills, anti-slop filters, shadcn, React/Next performance, modern web guidance, Figma MCP |
| [Backend / API](#backend--api) | Official FastAPI skill |
| [Process / agents](#process--agents) | Context7, MCP builder, specs, token compression, code graphs, skill packs, skill discovery |
| [Research / reach](#research--reach-read-each-site-tos) | Search and research reach (respect ToS) |
| [Download / archive](#download--archive-respect-platform-tos--copyright) | Archive and download CLIs (legal use only) |
| [Self-host / personal utilities](#self-host--personal-utilities) | Local utilities, including Hex dictation |
| [AI companion / local LLM / ML](#ai-companion--local-llm--ml) | Local LLM tools and Hugging Face `hf-cli` |
| [OCR / documents](#ocr--documents) | OCR plus Word/PDF agent skills |
| [Browser / automation & testing](#browser--automation--testing) | Playwright, agent-browser, stealth browser |
| [Computer Use](#computer-use) | Desktop control CLI, CUA skills, and Windows MCP |
| [Unity / games](#unity--games) | Unity MCP and Roblox skills |
| [3D / Creative MCP](#3d--creative-mcp) | Blender MCP for scene control and asset import |
| [Security](#security) | Skill scanning and pentest tools (own systems only) |
| [Lower priority](#lower-priority-kept-for-awareness) | Niche tools kept for awareness |
| [Suggested defaults](#suggested-defaults) | Compact stacks by task |

Install notes for the UI stack: [`skills/README.md`](skills/README.md).

---

## UI / design

| Date | Repo | Why |
|------|------|-----|
| 2026-09-14 | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill | Skill `ui-ux-pro-max`: palettes, styles, UX anti-patterns. `uipro init --ai cursor` or `npx skills add nextlevelbuilder/ui-ux-pro-max-skill`. |
| 2026-09-14 | https://github.com/Nutlope/hallmark | Anti-AI-slop web design skill (57 gates). Less template taste. `npx skills add nutlope/hallmark`. |
| 2026-10-07 | https://github.com/miqdadbadjuber/anti-slop | Filter (not a style guide): blocks generic UI, filler copy, and AI-shaped code. Sub-skills: `antislop`, `antislop-ui`, `antislop-code`, `antislop-copywriting`, `antislop-human`, `antislop-layoutmobile`. `npx antislop-ai` or `npx skills add miqdadbadjuber/anti-slop`. |
| 2026-10-08 | https://github.com/emilkowalski/skills | Design-eng craft + animation decision framework (emil-design-eng). `npx skills add emilkowalski/skills`. |
| 2026-10-08 | https://github.com/jakubkrehel/make-interfaces-feel-better | Micro-polish checklist: radii, hit areas, tabular nums, icon weight. `npx skills add jakubkrehel/make-interfaces-feel-better`. |
| 2026-10-08 | https://github.com/ibelick/ui-skills | A11y + baseline UI pack (fixing-accessibility and more). `npx skills add ibelick/ui-skills`. |
| 2026-10-08 | https://github.com/shadcn-ui/ui | Official `shadcn` skill (`skills/shadcn`) — only when the project uses shadcn/ui or `components.json`. `npx skills add shadcn/ui`. |
| 2026-10-08 | https://github.com/anthropics/skills | Skill `frontend-design`: distinctive visual direction, typography, non-templated UI. `npx skills add anthropics/skills --skill frontend-design`. |
| 2026-10-08 | https://github.com/vercel-labs/agent-skills | Official Vercel skills pack. Skill `vercel-react-best-practices`: React / Next.js performance. `npx skills add vercel-labs/agent-skills --skill vercel-react-best-practices` (full pack: `npx skills add vercel-labs/agent-skills`). |
| 2026-10-14 | https://github.com/marvkr/better-design | Design MCP: real design-system tokens/components (Linear, Stripe, Vercel…) + WCAG/visual review rules. Complements skills. `npx skills add marvkr/better-design --skill better-design` + `npx better-design`. |
| 2026-12-22 | https://developers.figma.com/docs/figma-mcp-server/ | Official Figma MCP Server: design context for agents; can write to Figma Design, FigJam, and Slides. Guide/skills: https://github.com/figma/mcp-server-guide. Remote MCP `https://mcp.figma.com/mcp`. |
| 2026-12-22 | https://github.com/GLips/Figma-Context-MCP | Framelink: read-only Figma layout MCP via API token. Fallback when the official server needs a paid Full seat. |
| 2026-12-22 | https://github.com/GoogleChrome/modern-web-guidance | Skill `modern-web-guidance`: current HTML/CSS/client JS patterns. Use first on web UI work. `npx modern-web-guidance@latest install` or `npx skills add GoogleChrome/modern-web-guidance`. |
| 2026-12-26 | https://github.com/mocasus/unprompted | Alternative to `anti-slop` (grew out of it): 67-check Direction Protocol, partial autofix, WCAG 2.2 contrast check, 7 archetypes exported to Tailwind v4 / shadcn, built-in MCP server. `npx skills add mocasus/unprompted` or `npx unprompted-ai`. |

## Backend / API

| Date | Repo | Why |
|------|------|-----|
| 2026-12-22 | https://github.com/fastapi/fastapi | Official `fastapi` skill: path operations, Pydantic, dependencies, SSE/streaming, serving frontends. `npx skills add fastapi/fastapi --skill fastapi`. |

## Process / agents

Cross-project agent tooling (skills, specs, token compression, code graphs, harnesses). Use on any repo.

| Date | Repo | Why |
|------|------|-----|
| 2026-12-22 | https://github.com/upstash/context7 | **#1.** MCP Context7: up-to-date, version-specific docs and code examples in LLM context. `npx ctx7 setup`. MCP URL `https://mcp.context7.com/mcp`. |
| 2026-12-22 | https://github.com/anthropics/skills | Skill `mcp-builder`: design MCP servers (Python FastMCP or Node/TypeScript SDK). `npx skills add anthropics/skills --skill mcp-builder`. |
| 2026-09-14 | https://github.com/github/spec-kit | Spec → Plan → Tasks → Implement. |
| 2026-09-14 | https://github.com/rtk-ai/rtk | Compresses shell output for agents → token savings. |
| 2026-09-14 | https://github.com/headroomlabs-ai/headroom | Compress logs/files/RAG before the model (lib / proxy / MCP). Pairs with rtk. |
| 2026-09-14 | https://github.com/mattpocock/skills | Engineering skills: bugs, reviews, requirements. `npx skills add mattpocock/skills`. |
| 2026-09-14 | https://github.com/addyosmani/agent-skills | Formal coding-agent skills: specs → release (Addy Osmani). |
| 2026-09-14 | https://github.com/tirth8205/code-review-graph | Local code graph (Tree-sitter) + MCP - fewer full-repo rereads. |
| 2026-09-14 | https://github.com/DeusData/codebase-memory-mcp | Codebase → knowledge graph MCP; 100+ languages; local. |
| 2026-09-14 | https://github.com/stablyai/orca | Several CLI agents in parallel (worktrees + phone progress). |
| 2026-09-14 | https://github.com/openai/codex | OpenAI terminal coding agent. |
| 2026-09-14 | https://github.com/earendil-works/pi | Light agent harness (models, loops, terminal, coding CLI). |
| 2026-09-14 | https://github.com/withastro/flue | TypeScript agent framework (Astro): sessions, tools, skills, sandbox. |
| 2026-09-14 | https://github.com/Shubhamsaboo/awesome-llm-apps | 100+ runnable agents/RAG/voice - cookbook, not a dependency. |
| 2026-09-14 | https://github.com/kenn-io/agentsview | Local viewer for Claude Code / Codex sessions + token spend. |
| 2026-09-14 | https://github.com/moorcheh-ai/memanto | Memory Agent for other agents: keep/conflict/expire/share. Companion memory layer, not a vector DB alone. |
| 2026-10-08 | https://github.com/millionco/react-doctor | React health scanner (security/perf/architecture score). `npx react-doctor@latest`. |
| 2026-10-08 | https://github.com/anthropics/skills | Official Anthropic Agent Skills pack (API, MCP, agents, docs, testing). `npx skills add anthropics/skills`. |
| 2026-10-08 | https://github.com/VoltAgent/claude-code-skills | Curated index of 1000+ official/community skills - discovery, not a dependency. |
| 2026-12-22 | https://skills.sh/ | Open agent skills directory and leaderboard. Install with `npx skills add <owner/repo>`. |
| 2026-12-22 | https://skillsmp.com/ | Large search index of public `SKILL.md` files, plus Skills over MCP. Uncurated index: inspect the source and scan with NVIDIA/SkillSpector before install. |
| 2026-10-08 | https://github.com/google-labs-code/stitch-skills | Google Stitch MCP skills (design/code loop). |
| 2026-10-08 | https://github.com/conorbronsdon/agent-skills | Session memory, multi-session reconcile, proportionate PR review. |

## Research / reach (read each site ToS)

| Date | Repo | Why |
|------|------|-----|
| 2026-09-14 | https://github.com/Panniantong/Agent-Reach | Horizontal search: X, Reddit, YouTube, GitHub - one install; respect ToS. |
| 2026-09-14 | https://github.com/searxng/searxng | Self-hosted metasearch (Google/Bing/…). No search history on your box. |

## Download / archive (respect platform ToS & copyright)

| Date | Repo | Why |
|------|------|-----|
| 2026-09-14 | https://github.com/imputnet/cobalt | Paste TikTok/IG/X/YouTube/Reddit links → files; no watermark walls. |
| 2026-09-14 | https://github.com/mikf/gallery-dl | Galleries/accounts/archives via CLI; keeps metadata. |
| 2026-09-14 | https://github.com/ArchiveBox/ArchiveBox | Save links as full pages, PDF, screenshots - survives 404s. |

## Self-host / personal utilities

| Date | Repo | Why |
|------|------|-----|
| 2026-09-14 | https://github.com/dgtlmoon/changedetection.io | Notify when a page changes (price, jobs, competitor site). |
| 2026-09-14 | https://github.com/LibreTranslate/LibreTranslate | Local translation - no Google, no per-word cloud bill. |
| 2026-09-14 | https://github.com/reactive-resume/reactive-resume | Self-hosted resume builder; download without paywall. |
| 2026-09-14 | https://github.com/localsend/localsend | LAN file transfer across Win/Mac/Linux/Android/iOS; no size cap. |
| 2026-09-14 | https://github.com/dani-garcia/vaultwarden | Self-hosted Bitwarden-compatible server (attachments, HW keys). |
| 2026-12-22 | https://github.com/anomalyco/hex | Skill `hex`: local dictation history, meeting transcripts, vocabulary. Audio stays on the machine. |

## AI companion / local LLM / ML

| Date | Repo | Why |
|------|------|-----|
| 2026-09-14 | https://github.com/Open-LLM-VTuber/Open-LLM-VTuber | Offline VTuber companion: ASR→LLM→TTS, Live2D, memory. Architecture reference. |
| 2026-09-14 | https://github.com/LMCache/LMCache | KV-cache reuse for inference - faster/cheaper when context repeats. |
| 2026-12-22 | https://github.com/huggingface/skills | Skill `hf-cli`: Hugging Face Hub CLI (`hf`) for models, datasets, Spaces, buckets, jobs. Replaces deprecated `huggingface-cli`. Install CLI: `curl -LsSf https://hf.co/cli/install.sh \| bash -s`, then `hf skills add`. |

## OCR / documents

| Date | Repo | Why |
|------|------|-----|
| 2026-09-14 | https://github.com/PaddlePaddle/PaddleOCR | PDF/images → structured text (100+ languages) before a big model. |
| 2026-09-14 | https://github.com/iOfficeAI/OfficeCLI | Agents read/write Word, Excel, PPT without installing Office. |
| 2026-12-22 | https://github.com/anthropics/skills | Skill `docx`: create/edit Word `.docx` / `.dotx`. `npx skills add anthropics/skills --skill docx`. |
| 2026-12-22 | https://github.com/anthropics/skills | Skill `pdf`: read, merge, split, fill, OCR scanned PDFs. `npx skills add anthropics/skills --skill pdf`. |

## Browser / automation & testing

| Date | Repo | Why |
|------|------|-----|
| 2026-09-14 | https://github.com/jo-inc/camofox-browser | Stealth browser (Camoufox) for Cloudflare/anti-bot. |
| 2026-10-08 | https://github.com/microsoft/playwright-cli | Official Playwright CLI for agents: snapshots, sessions, tracing, test gen. `npm i -g @playwright/cli`. |
| 2026-10-08 | https://github.com/vercel-labs/agent-browser | Browser automation CLI for agents: accessibility snapshots + element refs. `npm i -g agent-browser && agent-browser install`. Desktop counterpart: [agent-desktop](#computer-use). |
| 2026-12-22 | https://github.com/anthropics/skills | Skill `webapp-testing`: Playwright toolkit for local web apps (UI checks, screenshots, console logs). `npx skills add anthropics/skills --skill webapp-testing`. |

## Computer Use

Cross-platform desktop CLI, Windows desktop MCP, and Codex CUA decision-layer skills. Jev-cu is not a Windows MCP server.

| Date | Repo | Why |
|------|------|-----|
| 2026-12-22 | https://github.com/vercel-labs/agent-desktop | Cross-platform CLI (Windows, macOS, Linux) from Vercel Labs: desktop apps via accessibility tree and ref links. Complements `agent-browser` at the OS level. `npm install -g agent-desktop` or `brew install agent-desktop`. Skill: `npx skills add vercel-labs/agent-desktop --skill agent-desktop`. |
| 2026-09-19 | https://github.com/Sac-Y/Jev-cu | Codex Computer Use skill: Jev picks next click from AX text (no screenshots); dry-run + policy gates. Not Windows-MCP. |

### Windows MCP

| Date | Repo | Verdict |
|------|------|---------|
| 2026-09-14 | https://github.com/CursorTouch/Windows-MCP | **Default.** UIA + apps + screenshot + PowerShell. `uvx windows-mcp serve`. |
| 2026-09-14 | https://github.com/sandraschi/windows-computer-use-mcp | Heavy agent+dashboard+OCR. Feature reference, not default. |
| 2026-09-14 | https://github.com/AB498/computer-control-mcp | Light PyAutoGUI+OCR. Fallback vision; weaker UIA. |

Stack idea: agent-desktop (cross-platform desktop) + Windows-MCP on Windows + agent-browser / camofox (web).

## Unity / games

| Date | Repo | Why |
|------|------|-----|
| 2026-09-14 | https://github.com/isuzu-shiranui/UnityMCP | MCP bridge Cursor ↔ Unity Editor. |
| 2026-12-22 | https://github.com/MSayib/roblox-dev-skill | Skill `roblox-dev-skill`: Luau, Studio MCP, DataStores, networking, security. Knowledge skill; Studio MCP is separate. |

## 3D / Creative MCP

| Date | Repo | Why |
|------|------|-----|
| 2026-12-22 | https://github.com/ahujasid/mcp-for-blender | Popular MCP server for Blender 3.0+: Blender addon + `uvx mcp-for-blender`. Scene control and assets from Poly Haven / Sketchfab / Hyper3D / Hunyuan3D. |

## Security

| Date | Repo | Why |
|------|------|-----|
| 2026-09-14 | https://github.com/NVIDIA/SkillSpector | Scan agent skills before install (injections, malware patterns). |
| 2026-09-14 | https://github.com/KeygraphHQ/shannon | AI web/API pentester. Only against **your own** staging. |
| 2026-09-14 | https://github.com/vxcontrol/pentagi | Autonomous multi-agent pentest system (self-hosted). Own systems only. |

## Lower priority (kept for awareness)

| Repo | Why not top |
|------|-------------|
| https://github.com/HKUDS/Vibe-Trading | Trading / backtest - niche. Verify before real money. |
| https://github.com/HKUDS/DeepTutor | Tutor over materials - personal learning. |
| https://github.com/OpenMontageInc/OpenMontage | Coding-agent → video pipelines - only if you do video. |
| https://github.com/Suwayomi/Suwayomi-Server | Self-hosted manga reader - entertainment; only content you have rights to. |

---

## Suggested defaults

1. Docs / APIs → **MCP Context7** first (`https://github.com/upstash/context7`)
2. UI → **full stack, not antislop alone**: anti-slop (filter + sub-skills) + hallmark + emil-design-eng + make-interfaces-feel-better + ibelick/ui-skills + ui-ux-pro-max + frontend-design + modern-web-guidance; `shadcn` only if the project uses it; `vercel-react-best-practices` on React/Next. See `skills/README.md` for install commands.
3. Backend → official `fastapi` skill when the project is FastAPI
4. Tokens → headroom (+ rtk); graphs → code-review-graph / codebase-memory-mcp
5. Skills → anthropics/skills (`mcp-builder` and pack) + vercel-labs/agent-skills + mattpocock + addyosmani + spec-kit; discover via skills.sh / SkillsMP / VoltAgent/claude-code-skills; scan with SkillSpector
6. Search → SearXNG; research reach → Agent-Reach (ToS-aware)
7. Archive/download → ArchiveBox / cobalt / gallery-dl (legal use only)
8. Self-host basics → Vaultwarden, LocalSend, changedetection, LibreTranslate; local dictation → Hex
9. Companion / RAG → Open-LLM-VTuber + awesome-llm-apps; infra → LMCache; Hub/ML → `hf-cli`
10. Docs → PaddleOCR + OfficeCLI + `docx` + `pdf`
11. Browser agents → agent-browser / playwright-cli / `webapp-testing` (+ camofox if anti-bot); React health → react-doctor; design/code → stitch-skills / Figma MCP
12. Desktop → agent-desktop (cross-platform) ; Windows-MCP on Windows
13. Games → UnityMCP for Unity; `roblox-dev-skill` for Roblox
14. 3D → Blender MCP (`ahujasid/mcp-for-blender`)
15. Fleets → Orca / Codex / pi / flue later
16. Security (own stand) → shannon / pentagi

---

## Maintainer note

When evaluating candidate skills from dumps/lists: add useful ones to this README immediately (no ask), skip near-duplicates of stronger rows, and keep framework-only tools tagged as such. Keep `AGENTS.md` in sync with this catalog.

## How to add an entry

> Add to https://github.com/ebluffy/agent-tool-catalog - `<url>` - `<one-line why>`

Keep rows short. No secrets, no private paths, no personal project names.
