# visual-decision

**English** | [简体中文](./README.zh-CN.md)

> Turn walls of AI comparison text and bare multi-choice prompts into **ephemeral, single-file interactive HTML decision boards** — complete with plain-language concept demystifiers, option-linked SVG mechanism diagrams, explicit AI assumption audits, and one-click structured Markdown copy back to your coding agent.

Inspired by [Andrej Karpathy's post on LLM comprehension ladders](https://x.com/karpathy/status/2105819303471976479) and [nicobailon/visual-explainer](https://github.com/nicobailon/visual-explainer).

---

## Why `visual-decision`?

When designing features or architectures with an AI coding agent (Cursor, Claude Code, Codex, OpenClaw, etc.), complex forks often break down in plain chat:

1. **Text walls & jargon overload** — You end up asking 3–4 follow-up rounds just to understand what an option actually changes under the hood.
2. **Blind trust in "AI Recommended"** — Agents rarely surface the implicit assumptions behind their default recommendation (traffic scale, user workflows, reversibility).
3. **High friction across coupled choices** — Native text dialogs lose context once 2+ decisions interact with each other.

Instead of reading linear prose, `visual-decision` has the agent generate a **zero-dependency, disposable single-file HTML board** (Level 3 of Karpathy's comprehension ladder: high visual + interactive clarity at tiny generation cost), open it in your browser, and hand you back a clean Markdown block in one click.

---

## Key Features

Each decision card enforces a 4-block structure:

1. **Plain-Language Context** — Explains domain jargon and underlying constraints in 1–3 direct sentences (80% ASD-STE100 style: active voice, concrete numbers, zero buzzwords).
2. **Option-Linked Inline SVG Mechanism Diagram** — Draws actual data flows and permission layers (`reads raw table`, `nightly rollup`). Clicking an option highlights its path and dims removed modules.
3. **Cost & Reversibility Comparison + AI Hidden Assumptions** — Surfaces build effort, maintenance, reversibility, and 2–3 implicit assumptions with an unambiguous two-state toggle:
   - `[ ✓ Holds | ✕ Disproved ]` (or `[ ✓ 成立 | ✕ 不成立 ]` in Chinese) — defaults to `Holds`; flip to `Disproved` to strike through and include corrections in the copied output.
4. **Zero-Dependency `file://` Copy Back** — Works offline via `file://` with a `textarea` clipboard fallback, exporting concise structured Markdown to paste straight back into your agent chat.

---

## Live Examples (Open Locally in Browser)

- English Demo: [`examples/platform-analytics-en.html`](./examples/platform-analytics-en.html)
- Chinese Demo: [`examples/platform-analytics-zh.html`](./examples/platform-analytics-zh.html)

---

## Installation

### Option 1: Install via `skills` CLI (Recommended)

```bash
npx skills add Galahhhad/visual-decision
```

### Option 2: Manual Install

Clone or copy this folder into your agent's skills directory:

- **Shared cross-agent directory** (Cursor, Codex, etc.): `~/.agents/skills/visual-decision/`
- **Claude Code**: `~/.claude/skills/visual-decision/`
- **Cursor only**: `~/.cursor/skills/visual-decision/`

---

## Recommended Auto-Trigger Rule

Installing the skill makes it available on demand, but coding agents often default to native text dialogs during planning. Add this short rule to your **Cursor User Rules**, **`CLAUDE.md`**, or project **`AGENTS.md`**:

```markdown
## Complex Decision Visualization (visual-decision)

During feature design, architecture selection, data-modeling, or refactoring planning, whenever user sign-off is required and ANY of the following holds, **do NOT** dump long text comparisons or bare text-only option prompts:
1. **≥ 2 coupled decisions** are involved at once; OR
2. Non-obvious technical mechanisms, architecture forks, data-flow/permission differences, or hidden assumptions are involved.

Instead, read and follow `~/.agents/skills/visual-decision/SKILL.md`: generate a zero-dependency single-file interactive HTML decision board (plain-language context, linked SVG mechanism diagrams, cost/reversibility cards, `[ ✓ Holds | ✕ Disproved ]` AI assumption checks, one-click Markdown copy) and open it in the browser. Send ≤ 3 lines in chat and wait for the pasted result.

Exception: Simple binary confirmations (e.g., "Start coding?", "Keep docs?") stay in chat.
```

---

## Repository Structure

```text
visual-decision/
├── SKILL.md                         # Core bilingual Agent Skill instructions (v1.1.0)
├── references/
│   └── template-spec.md             # HTML skeleton, CSS tokens, SVG contract, EN/ZH copy protocols
├── examples/
│   ├── platform-analytics-en.html   # Interactive English example
│   └── platform-analytics-zh.html   # Interactive Chinese example
├── README.md                        # English documentation
├── README.zh-CN.md                  # Simplified Chinese documentation
└── LICENSE                          # MIT License
```

---

## Credits & License

- Inspired by [Andrej Karpathy on X (2026-10-02)](https://x.com/karpathy/status/2105819303471976479) and [nicobailon/visual-explainer](https://github.com/nicobailon/visual-explainer).
- Licensed under the [MIT License](./LICENSE).
