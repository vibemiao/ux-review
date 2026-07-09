# UX Review Skills

产品交互体验审查 skill 套件。Main + Sub 双 Agent 架构，双模式 (review / guide)。

## 包含两个 skill

| Skill | 角色 | 职责 |
|-------|------|------|
| [`ux-review-agent`](./skills/ux-review-agent) | 主 Agent | 推断业务目标和用户旅程、锁定 Context、调度 ux-scanner、排序输出最终报告 |
| [`ux-scanner`](./skills/ux-scanner) | 子 Agent | 接收 context + 模式，按 5 维度 + Anti-AI 逐项扫描，返回结构化原始结果 |

## 架构

```
ux-review-agent (主)              ux-scanner (子)
┌─────────────────────┐           ┌──────────────────────┐
│ Step 1 推断业务目标   │           │ Phase 1 五维度扫描    │
│ Step 2 推断用户旅程   │           │ Phase 2 Anti-AI 检查  │
│ Step 3 锁定 Context  │           │                      │
│ Step 4 调度 ux-scanner│──────────▶│ 返回结构化结果        │
│ Step 5 排序+输出      │◀──────────│                      │
└─────────────────────┘           └──────────────────────┘
```

## 5 个审查维度

| 维度 | 核心问题 |
|------|---------|
| D1 UX 结构 | 用户 3 秒内知道该干嘛吗？ |
| D2 视觉层次 | 眼睛看到的重要性排序对吗？ |
| D3 交互心理 | 用户会卡住、犹豫、误操作吗？ |
| D4 状态完备 | 加载/空/错/成功/无权限 都兜住了吗？ |
| D5 文案 & IA | 每句话、每个按钮用户都能读懂吗？ |

## 两种模式

- **review**: 有 UI 产物 (截图/代码/Figma/线上页面) → 输出问题 + 改进建议 (表格)
- **guide**: 只有描述/需求/线框 → 输出带具体值的设计约束 (表格)

## 安装

把两个 skill 目录放入你的 skill 加载路径：

```bash
# Claude Code (用户级)
cp -r skills/ux-review-agent skills/ux-scanner ~/.claude/skills/

# 或项目级
cp -r skills/ux-review-agent skills/ux-scanner <项目>/.claude/skills/
```

安装后重启会话，即可通过 `/ux-review-agent` 调用主 skill。

## 使用

```
/ux-review-agent
<贴入截图 / 代码 / Figma 链接 / 需求描述>
```

主 Agent 会自动判断 review / guide 模式，跑完 5 维度 + Anti-AI 扫描，输出审查结果表。

## 目录结构

```
ux-review-skills/
├── README.md
├── agents/
│   └── openai.yaml                     OpenAI/Codex agent 配置
└── skills/
    ├── ux-review-agent/                主 Agent
    │   ├── SKILL.md
    │   └── references/
    │       ├── review-output-template.md   审查模式输出模板 (表格)
    │       └── guide-output-template.md    指引模式输出模板 (表格)
    └── ux-scanner/                     子 Agent
        ├── SKILL.md
        └── references/
            ├── d1-ux-structure.md          维度1：UX 结构
            ├── d2-visual-hierarchy.md      维度2：视觉层次
            ├── d3-interaction-psychology.md 维度3：交互心理
            ├── d4-state-completeness.md    维度4：状态完备
            ├── d5-copy-and-ia.md           维度5：文案与信息架构
            ├── surface-checklists.md       按页面类型的专项清单
            ├── diagnosis-framework.md      诊断框架
            └── anti-ai-pass.md             Anti-AI 强制检查
```

## 输出格式

review 模式主输出为表格：

| 位置 | 优先级 | 维度 | 问题 | 参考设计原则 | 改进建议 |
|------|--------|------|------|------------|---------|

guide 模式主输出为设计建议表 + 状态矩阵。
