# Lief (廖文东) · AI Agent Systems & Full-Stack Engineer

**Shenzhen, China** · Building production AI Agent workflows, LLM Evals, MCP servers, and plugin-based full-stack SaaS.

[Personal Site & Portfolio](https://lief.liaolief.com) · [Live SaaS: 意点 AI](https://ai.liaolief.com) · [Open-Source MCP: yidianai/yidian-mcp](https://github.com/yidianai/yidian-mcp)

---

### Featured Live Product

**[意点 AI (ai.liaolief.com)](https://ai.liaolief.com)** — Spatial AI Engineering & E-Commerce Tool Matrix *(Production SaaS + Open-Source MCP)*

```text
Next.js 15 (Cloudflare Pages CDN) ──▶ FastAPI Plugin Engine (Render Docker)
Claude / Cursor / Codex (MCP)     ──▶   ├── Streamable HTTP /mcp (?tools= scoped toolsets, 6 deterministic tools)
                                        ├── Supabase PostgreSQL (RLS + immutable ledger + SHA-256 yd_live_ API tokens)
                                        ├── Resend Verified Mailer (noreply@ / support@)
                                        └── GitHub Actions CI + TypeScript AST UX Guardrails
```

- **Plugin Architecture & MCP Ecosystem**: Decoupled tool modules (3D parametric packaging dieline CAD/DXF/PDF/GLB, parametric 3D mechanical parts STL/GLB/OBJ, multi-format bid compliance auditor, cross-border e-commerce visual studio) exposed both via web workspace and open-source **[yidianai/yidian-mcp](https://github.com/yidianai/yidian-mcp)** (`https://api.liaolief.com/mcp`, 0-LLM-cost previews + dual-tier rate limiting + 5 vertical Agent Skills).
- **Production Engineering**: Reduced cloud preview payload by **20×** (`2.80 MB → 54–131 KB` WebP + LRU cache), eliminated cross-region auth waterfalls (`0ms` tool switching via root SWR session), and encoded UX regressions into CI TypeScript AST checks.

---

### Selected Open-Source Projects

| Project | Engineering Focus | Stack | Proof |
| :--- | :--- | :--- | :--- |
| **[yidianai/yidian-mcp](https://github.com/yidianai/yidian-mcp)** | Production Streamable HTTP & stdio MCP Server + 5 vertical Agent Skills for 意点 AI (4 scoped toolsets, 6 zero-LLM deterministic tools, SHA-256 `yd_live_` tokens, dual-tier rate limiting) | TypeScript, FastAPI, MCP SDK, Zod, Docker | [Live `/mcp/health`](https://api.liaolief.com/mcp/health) · CI |
| **[ecom-ai-eval-kit](https://github.com/liaolief/ecom-ai-eval-kit)** | Cross-border e-commerce AI evaluation & hybrid routing benchmark (80 bilingual cases, 100% prompt-injection guard, 93% token cost reduction) | Python 3.11 (zero runtime deps), BM25, Evals | CI + Offline Demo |
| **[lief-code](https://github.com/liaolief/lief-code)** | Local-first multi-agent command workspace for Windows — orchestrating Codex, Claude Code, Cursor, Gemini & MCP side by side | TypeScript, Electron, MCP, Git Worktree | Open Source |
| **[familiar](https://github.com/liaolief/familiar)** | Terminal companion CLI for Claude Code with multi-pet leveling & ANSI renderer | TypeScript, Node CLI | [npm: claude-familiar](https://www.npmjs.com/package/claude-familiar) |
| **[lief-ai-standards](https://github.com/liaolief/lief-ai-standards)** | Production AI coding standards, `AGENTS.md` templates, cross-model review rules & engineering guardrails | Python, Markdown, CI | Open Source |
| **[agent-flow-visualizer](https://github.com/liaolief/agent-flow-visualizer)** | Zero-dependency interactive AI Agent workflow visualizer in pure browser | JavaScript, SVG, Canvas 2D | Open Source |
| **[lief-portfolio](https://github.com/liaolief/lief-portfolio)** | 2036 WebGL volumetric fluid spatial portfolio & architecture showcase | WebGL, GLSL, Vanilla JS | [lief.liaolief.com](https://lief.liaolief.com) |

---

### Core Stack

- **AI & Agent Engineering**: Multi-Agent Orchestration, MCP (Streamable HTTP / stdio), LLM Evals, Hybrid Routing, Prompt-Injection Guardrails, RAG
- **Backend & Data**: Python, FastAPI, PostgreSQL (RLS / Triggers), SQLAlchemy, Docker, Resend, OAuth 2.0 / JWT
- **Frontend & Desktop**: TypeScript, Next.js, React, Tailwind, WebGL / Three.js, Electron, Cloudflare Pages, GitHub Actions CI/CD
