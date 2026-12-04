# visual-decision（交互式方案决策板）

[English](./README.md) | **简体中文**

> 把 AI 对话框里大段的方案对比文字和干瘪纯文字选项，升级为**用完即扔的零依赖单文件交互 HTML 决策板**——自带人话概念扫盲、选项联动 SVG 机制图、AI 隐含假设核对与一键复制结构化 Markdown 回传。

灵感源自 [Andrej Karpathy 关于 LLM 理解阶梯的讨论](https://x.com/karpathy/status/2105819303471976479) 与 [nicobailon/visual-explainer](https://github.com/nicobailon/visual-explainer)。

---

## 为什么需要 `visual-decision`？

用 AI Coding Agent（Cursor、Claude Code、Codex、OpenClaw 等）做方案设计或架构选型时，纯文字对话常遇到 3 个卡点：

1. **术语密度高、理解成本大**：看到“跨范围权限裁剪”“双口径拼接”这类方案，往往得来回追问好几轮才明白到底改了什么。
2. **容易盲从「AI 推荐」**：AI 很少主动摊开推荐背后的默认前提（数据量级、真实使用频次、反悔改造成本）。
3. **多决策耦合时缺乏全局视角**：纯文字弹窗把相互关联的选项拆散了，点到后面忘了前面。

`visual-decision` 处于 Karpathy 理解阶梯的 **Level 3（一次性交互 HTML）**——兼顾交互联动与极低生成成本：让 Agent 现场生成一个单文件 HTML 页面并在浏览器打开，点选完一键复制极简 Markdown 粘回对话框即可驱动下一步开发。

---

## 核心特性

每个决策点强制包含 4 块结构：

1. **先说人话 · 概念扫盲**：用 1~3 句短句主动语态（遵循 80% ASD-STE100 风格）把核心约束讲透，不堆砌“赋能/优雅/无缝”等空话。
2. **选项联动 SVG 机制图**：画出真实数据流、权限层与模块增删；点击不同选项时，对应链路高亮，移除模块实时淡化。
3. **成本 / 可逆性对比 + AI 隐含假设核对（防盲选核心）**：显式列出 AI 推荐背后的 2~3 条默认前提，并提供无歧义双向切换器 **`[ ✓ 成立 | ✕ 不成立 ]`**（默认 `✓ 成立`，与业务不符时点 `✕ 不成立` 即标红划线并写入回传结果）。
4. **零依赖离线可用 + 一键回传**：纯内联 CSS / SVG / JS，支持暗黑模式切换，自带 `file://` 剪贴板降级方案。

---

## 本地交互示例

下载后直接双击用浏览器打开即可体验：

- 中文完整示例：[`examples/platform-analytics-zh.html`](./examples/platform-analytics-zh.html)
- 英文完整示例：[`examples/platform-analytics-en.html`](./examples/platform-analytics-en.html)

---

## 安装方式

### 方式一：通过 `skills` CLI 一键安装（推荐）

```bash
npx skills add Galahhhad/visual-decision
```

### 方式二：手动安装

将本仓库目录复制到对应 Agent 的 Skill 目录即可：

- **跨 Agent 共享目录**（Cursor / Codex 等通用）：`~/.agents/skills/visual-decision/`
- **Claude Code**：`~/.claude/skills/visual-decision/`
- **仅 Cursor**：`~/.cursor/skills/visual-decision/`

---

## 推荐配置：让 Agent 自动触发（Rule）

光装 Skill，Agent 在设计阶段有时仍会习惯性直接弹出纯文字提问。建议为你常用的 AI Coding Agent 配置下面这条 Rule——以 Cursor 为例，可添加到 **User Rules**（其他 Agent 可写入 `CLAUDE.md` 或项目根目录 `AGENTS.md`）：

```markdown
## 复杂方案决策可视化（visual-decision）

在功能设计、架构选型、数据口径确认或重构规划阶段，当需要用户拍板且满足以下任一条件时，**不要**在对话里堆砌大段文字对比或直接抛纯文字提问弹窗（如 `AskQuestion`）：
1. 一次涉及 **≥ 2 个关联决策点**；
2. 涉及非直观的技术机制、架构分叉、数据流/权限差异或隐含业务假设。

此时必须先读取并严格遵循 `~/.agents/skills/visual-decision/SKILL.md`：生成一张零依赖单文件交互 HTML 决策板（含人话概念扫盲、SVG 机制联动图、成本/可逆性对比、AI 推荐的隐含假设核对、一键复制决策结果）并用浏览器打开，然后在对话中仅发 3 行以内交接并等待用户粘贴决策结果。

例外：简单是非确认（如“是否开始写代码”“是否保留文档”）仍直接在对话或提问弹窗中快速确认。
```

---

## 仓库结构

```text
visual-decision/
├── SKILL.md                         # 中英双语 Skill 核心指令（v1.1.0）
├── references/
│   └── template-spec.md             # 模板规范：页面骨架、CSS Token、SVG 联动契约、双语复制协议
├── examples/
│   ├── platform-analytics-zh.html   # 中文交互式示例（可离线直接打开）
│   └── platform-analytics-en.html   # 英文交互式示例（可离线直接打开）
├── README.md                        # 英文说明文档
├── README.zh-CN.md                  # 简体中文说明文档
└── LICENSE                          # MIT License
```

---

## 致谢与协议

- 致谢 [Andrej Karpathy (2026-10-02)](https://x.com/karpathy/status/2105819303471976479) 与 [nicobailon/visual-explainer](https://github.com/nicobailon/visual-explainer)。
- 基于 [MIT License](./LICENSE) 开源。
