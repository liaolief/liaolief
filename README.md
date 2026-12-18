# Lief (廖文东) · AI Agent Systems & Full-Stack Engineer

**Shenzhen, China** · Building production AI Agent workflows, LLM Evals, and plugin-based full-stack SaaS.

[Personal Site & Portfolio](https://lief.liaolief.com) · [Live SaaS: 意点 AI](https://ai.liaolief.com)

---

### Featured Live Product

**[意点 AI (ai.liaolief.com)](https://ai.liaolief.com)** — Spatial AI Engineering & E-Commerce Tool Matrix *(Production SaaS, private source)*

```text
Next.js 15 (Cloudflare Pages CDN) ──▶ FastAPI Plugin Engine (Render Docker)
                                        ├── Supabase PostgreSQL (7 tables + full RLS + immutable ledger triggers)
                                        ├── Resend Verified Mailer (noreply@ / support@)
                                        └── GitHub Actions CI + TypeScript AST UX Guardrails
```

- **Plugin Architecture**: Decoupled tool modules (3D parametric packaging dieline CAD/DXF/PDF/GLB, parametric 3D mechanical parts STL, multi-format bid compliance auditor, cross-border e-commerce visual studio) sharing unified auth, wallet/credits ledger, and BYOK per-user Fernet encryption.
- **Production Engineering**: Reduced cloud preview payload by **20×** (`2.80 MB → 54–131 KB` WebP + LRU cache), eliminated cross-region auth waterfalls (`0ms` tool switching via root SWR session), and encoded UX regressions into CI TypeScript AST checks.

---

### Selected Open-Source Projects

| Project | Engineering Focus | Stack | Proof |
| :--- | :--- | :--- | :--- |
| **[ecom-ai-eval-kit](https://github.com/liaolief/ecom-ai-eval-kit)** | Cross-border e-commerce AI evaluation & hybrid routing benchmark (80 bilingual cases, 100% prompt-injection guard, 93% token cost reduction) | Python 3.11 (zero runtime deps), BM25, Evals | CI + Offline Demo |
| **[lief-code](https://github.com/liaolief/lief-code)** | Local-first multi-agent command workspace for Windows — orchestrating Codex, Claude Code, Cursor, Gemini & MCP side by side | TypeScript, Electron, MCP, Git Worktree | Open Source |
| **[familiar](https://github.com/liaolief/familiar)** | Terminal companion CLI for Claude Code with multi-pet leveling & ANSI renderer | TypeScript, Node CLI | [npm: claude-familiar](https://www.npmjs.com/package/claude-familiar) |
| **[lief-ai-standards](https://github.com/liaolief/lief-ai-standards)** | Production AI coding standards, `AGENTS.md` templates, cross-model review rules & engineering guardrails | Python, Markdown, CI | Open Source |
| **[agent-flow-visualizer](https://github.com/liaolief/agent-flow-visualizer)** | Zero-dependency interactive AI Agent workflow visualizer in pure browser | JavaScript, SVG, Canvas 2D | Open Source |
| **[lief-portfolio](https://github.com/liaolief/lief-portfolio)** | 2036 WebGL volumetric fluid spatial portfolio & architecture showcase | WebGL, GLSL, Vanilla JS | [lief.liaolief.com](https://lief.liaolief.com) |

---

### Core Stack

- **AI & Agent Engineering**: Multi-Agent Orchestration, MCP, LLM Evals, Hybrid Routing, Prompt-Injection Guardrails, RAG
- **Backend & Data**: Python, FastAPI, PostgreSQL (RLS / Triggers), SQLAlchemy, Docker, Resend, OAuth 2.0 / JWT
- **Frontend & Desktop**: TypeScript, Next.js, React, Tailwind, WebGL / Three.js, Electron, Cloudflare Pages, GitHub Actions CI/CD
