# Installed agent skills (local mirror)

Cursor/Codex can load these via `npx skills add <repo>`. This folder documents the **default stacks** from the catalog so agents do not depend on antislop alone.

Agents choosing tools should fetch:

https://raw.githubusercontent.com/ebluffy/agent-tool-catalog/main/AGENTS.md

## #1: MCP Context7

Up-to-date, version-specific library docs and code examples in LLM context.

- Repo: https://github.com/upstash/context7
- Setup: `npx ctx7 setup`
- MCP: `https://mcp.context7.com/mcp`

Use Context7 before writing or upgrading code against a library API.

## UI stack (install)

```bash
npx skills add miqdadbadjuber/anti-slop -g -y
npx skills add nutlope/hallmark -g -y
npx skills add emilkowalski/skills -g -y
npx skills add jakubkrehel/make-interfaces-feel-better -g -y
npx skills add ibelick/ui-skills -g -y
npx skills add nextlevelbuilder/ui-ux-pro-max-skill -g -y
npx skills add anthropics/skills --skill frontend-design -g -y
npx skills add GoogleChrome/modern-web-guidance -g -y
npx skills add vercel-labs/agent-skills --skill vercel-react-best-practices -g -y
# only if the project uses shadcn/ui or components.json:
npx skills add shadcn/ui -g -y
```

Anti-slop sub-skills: `antislop`, `antislop-ui`, `antislop-code`, `antislop-copywriting`, `antislop-human`, `antislop-layoutmobile`.

Do not treat antislop as the only design skill — it is a filter; craft comes from the rest of the stack.

## Other active skills (install)

```bash
# Backend
npx skills add fastapi/fastapi --skill fastapi -g -y

# Process / MCP
npx skills add anthropics/skills --skill mcp-builder -g -y

# Browser / testing
npx skills add anthropics/skills --skill webapp-testing -g -y

# Documents
npx skills add anthropics/skills --skill docx -g -y
npx skills add anthropics/skills --skill pdf -g -y

# Hugging Face Hub (`hf-cli`)
# curl -LsSf https://hf.co/cli/install.sh | bash -s
hf skills add

# Roblox
# https://github.com/MSayib/roblox-dev-skill
# https://github.com/brockmartin/roblox-game-skill
```

## Suggested defaults (from catalog root README)

1. Docs / APIs → MCP Context7
2. UI → anti-slop **+** hallmark **+** emil-design-eng **+** make-interfaces **+** ibelick a11y **+** ui-ux-pro-max **+** frontend-design **+** modern-web-guidance (shadcn only if the project uses it; vercel-react-best-practices on React/Next)
3. FastAPI → official `fastapi` skill
4. Browser → playwright-cli / agent-browser / webapp-testing
5. Documents → docx + pdf (+ PaddleOCR / OfficeCLI from the root catalog)
6. Roblox → roblox-dev-skill + roblox-game
7. Hugging Face Hub → hf-cli
