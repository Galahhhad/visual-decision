# HTML Decision Board Template Specification (Zero-Dependency Single File)
# HTML 决策板模板规范（零依赖单文件）

Follow this skeleton, design tokens, interaction contract, and bilingual output protocol so generated boards render cleanly offline via `file://` across Windows, macOS, and Linux with zero copy failures.

生成决策板时遵循以下页面骨架、设计 Token、交互契约与中英双语协议，确保在 Windows / macOS / Linux 下离线通过 `file://` 打开时排版清晰、交互稳定、复制零失败。

---

## 1. Page Skeleton / 页面骨架

```
Header (顶部标题栏)
  ├── Eyebrow: Project / Topic · Round (e.g., Round 1 · 4 Decisions / 第 1 轮 · 共 4 项决策)
  ├── H1: One-line summary of what this round decides (≤ 12 words / ≤ 20 字)
  ├── Context strip: Confirmed constraints + what unblocks next
  └── Quick actions: Theme Toggle (Light/Dark) · Adopt All AI Recommendations (editable)

Progress Nav (进度导航, shown when ≥ 3 decisions)
  └── Numbered pills (pending / decided / assumption disproved) with smooth scroll

Main Content (<section class="decision-card"> per decision)
  ├── Header: Badge D1 + conclusion-first question + type pill (Single-select / Multi-select)
  ├── Plain-language demystifier (.concept-box): jargon & why this fork matters
  ├── Mechanism diagram (.diagram-stage): inline SVG with data-for option linking + .diagram-caption
  ├── Options grid (.options-grid, 2–3 cols responsive):
  │     └── .option-card: title + tag + actual changes + cost & reversibility chips
  ├── AI Hidden Assumptions (.assumptions-box):
  │     └── 2–3 items, each with a two-state segmented toggle:
  │         EN: [ ✓ Holds | ✕ Disproved ]   ZH: [ ✓ 成立 | ✕ 不成立 ]
  │         (Default: Holds / 成立. NEVER use inverted "check if wrong" checkboxes.)
  └── Optional note input (.note-input): hidden context / custom option / override reason

Sticky Footer Bar (.sticky-bar)
  ├── Left: Progress count (Decided X / N / 已决定 X / N 项) + jump to next pending
  └── Right: Preview Markdown button + Primary "Copy Decision to Agent" button
```

---

## 2. CSS Design Tokens & Core Component Styles

Inline directly inside `<style>`:

```css
:root {
  --bg: #f6f7f9;
  --surface: #ffffff;
  --surface-subtle: #f1f3f6;
  --border: #dfe3ea;
  --border-strong: #b9c2d0;
  --text: #151922;
  --text-dim: #556070;
  --accent: #2563eb;
  --accent-soft: #eff5ff;
  --accent-border: #93bbfd;
  --ok: #15803d;
  --ok-soft: #ecfdf3;
  --warn: #b45309;
  --warn-soft: #fffbeb;
  --risk: #b91c1c;
  --risk-soft: #fef2f2;
  --mono: ui-monospace, "Cascadia Code", "JetBrains Mono", Consolas, monospace;
  --sans: -apple-system, BlinkMacSystemFont, "PingFang SC", "Microsoft YaHei", "Segoe UI", sans-serif;
  --radius: 10px;
}

[data-theme="dark"] {
  --bg: #0e1117;
  --surface: #161b22;
  --surface-subtle: #1c222b;
  --border: #2a323f;
  --border-strong: #445063;
  --text: #e6edf3;
  --text-dim: #8b949e;
  --accent: #58a6ff;
  --accent-soft: #13233a;
  --accent-border: #2d5a9e;
  --ok: #3fb950;
  --ok-soft: #10261a;
  --warn: #d29922;
  --warn-soft: #2b210e;
  --risk: #f85149;
  --risk-soft: #2e1416;
}

/* AI Hidden Assumptions & Two-State Segmented Toggle */
.assumptions-box {
  background: var(--warn-soft);
  border: 1px solid color-mix(in srgb, var(--warn) 32%, var(--border));
  border-radius: 8px;
  padding: 12px 14px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}
.assumption-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 6px 8px;
  border-radius: 6px;
  transition: background .14s ease;
}
.assumption-item.is-disproved {
  background: var(--risk-soft);
}
.assumption-item.is-disproved .assumption-text {
  text-decoration: line-through;
  color: var(--risk);
}
.seg-toggle {
  display: inline-flex;
  border: 1px solid var(--border);
  border-radius: 6px;
  overflow: hidden;
  background: var(--surface);
  flex-shrink: 0;
}
.seg-btn {
  border: 0;
  background: transparent;
  color: var(--text-dim);
  font-size: 12px;
  padding: 4px 10px;
  cursor: pointer;
}
.seg-btn[data-state="holds"].is-active {
  background: var(--ok-soft);
  color: var(--ok);
  font-weight: 600;
}
.seg-btn[data-state="disproved"].is-active {
  background: var(--risk-soft);
  color: var(--risk);
  font-weight: 600;
}
```

---

## 3. Inline SVG Mechanism Contract / SVG 机制联动规范

1. Every `<svg>` MUST set an explicit `viewBox`, use `<rect rx="8">`, use `var(--sans)` / `var(--mono)`, and explicitly set `fill="var(--text)"` or `fill="var(--text-dim)"` (never leave default black, which breaks dark mode).
2. Tag option-specific SVG groups with `data-for="<optionId>"` (space-separated if shared across multiple options):
   - When nothing is selected yet, show the baseline comparison view;
   - Once an option is selected, keep matching `<g data-for="...">` at `opacity: 1` with accent stroke/highlight, and dim non-matching branches to `opacity: 0.22` (or dashed muted).
3. Update `.diagram-caption` dynamically on every click to state in 1 sentence what structural change the selected option introduces.

---

## 4. Bilingual UI Labels & Markdown Copy Protocol / 双语界面与复制协议

Use the language matching the user's conversation:

| UI Slot | English (`lang="en"`) | 简体中文 (`lang="zh-CN"`) |
|---|---|---|
| Theme toggle | `Dark Mode` / `Light Mode` | `深色模式` / `浅色模式` |
| Adopt AI picks | `Adopt AI Recommendations` | `一键采纳 AI 推荐` |
| Selection type | `Single-select` / `Multi-select` | `单选` / `多选` |
| Concept heading | `Plain-Language Context` | `先说人话 · 核心概念` |
| Assumptions heading | `Verify AI Hidden Assumptions` | `核对 AI 隐含假设` |
| Assumptions hint | `Defaults to Holds; mark Disproved if your reality differs` | `默认均按「成立」推进；与业务不符请点「不成立」` |
| Toggle buttons | `✓ Holds` \| `✕ Disproved` | `✓ 成立` \| `✕ 不成立` |
| Note placeholder | `Add hidden context, custom option, or override reason...` | `补充隐藏业务背景 / 自定义方案 / 推翻理由...` |
| Sticky progress | `Decided X / N` | `已决定 X / N 项` |
| Preview button | `Preview Markdown` | `预览决策文本` |
| Copy button | `Copy Decision to Agent` → `Copied! Paste back in chat` | `一键复制决策给 Agent` → `已复制，可直接粘贴回对话` |

### English Markdown Copy Format

```markdown
### Decision Results: <Topic / Feature Name>

- **D1 · <Decision Title>**: `<Selected Option Title>` (`<optId>`)
  - Disproved AI Assumptions: `<Disproved assumption texts, omit if none>`
  - Notes: `<User note, omit if empty>`
- **D2 · <Decision Title>**: `<Opt 1>` + `<Opt 2>` (Multi-select)

> Global Notes: `<Global note, omit if empty>`
```

### Simplified Chinese Markdown Copy Format

```markdown
### 方案决策结果：<任务/需求名称>

- **D1 · <决策标题>**：`<所选选项标题>` (`<optId>`)
  - 推翻的 AI 假设：`<用户标记为不成立的假设，无则省略>`
  - 补充说明：`<用户输入的备注，无则省略>`
- **D2 · <决策标题>**：`<选项1>` + `<选项2>`（多选）

> 整体补充：<底部全局备注，无则省略>
```

### `file://`-Safe Clipboard Fallback

```js
async function copyTextSafe(text) {
  try {
    if (navigator.clipboard && window.isSecureContext) {
      await navigator.clipboard.writeText(text);
      return true;
    }
  } catch (_) {}
  const ta = document.createElement('textarea');
  ta.value = text;
  ta.style.position = 'fixed';
  ta.style.opacity = '0';
  document.body.appendChild(ta);
  ta.select();
  let ok = false;
  try { ok = document.execCommand('copy'); } catch (_) {}
  document.body.removeChild(ta);
  return ok;
}
```

---

## 5. Data-Driven Wiring Pattern / 数据驱动推荐写法

Keep a single `DECISIONS` config array in `<script>` describing each decision's metadata, options, recommended badge, and hidden assumptions, paired with semantic DOM containers (`data-decision="d1"`, `data-option="opt-a"`):
- Click option card → update `state.selected[decisionId]` → refresh card active states + SVG `data-for` opacity/highlight + `.diagram-caption` + sticky bar progress & Markdown preview;
- Click `[ ✓ Holds | ✕ Disproved ]` (or `[ ✓ 成立 | ✕ 不成立 ]`) → update `state.disproved[decisionId]` → toggle `.is-disproved` class and refresh Markdown preview;
- Input note → update `state.notes[decisionId]`;
- Click "Adopt AI Recommendations" → fill unselected decisions (or reset with confirmation) so users can start from defaults and tweak;
- Click "Copy Decision to Agent" → call `copyTextSafe(buildMarkdown())` and show green confirmation for 2.5s. If any decision is still pending, allow copying while gently highlighting pending pills (never hard-block the user).
