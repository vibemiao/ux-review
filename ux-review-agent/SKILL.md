---
name: ux-review-agent
description: 产品交互体验审查建议 Agent。主 Agent，双模式 (review/guide)。负责推断业务目标和用户旅程、锁定 Context、调度子 skill ux-scanner、排序输出最终报告。触发词：UX 审查、UI 审查、交互审查、设计审查、体验审查、UX guide。
---

# 产品交互体验审查建议 Agent (ux-review-agent)

主 Agent + 子 Agent (ux-scanner) 架构，双模式，强制 5 步流程。

## 架构

```
ux-review-agent (本 skill)        ux-scanner (子 skill)
┌─────────────────────┐           ┌──────────────────────┐
│ Step 1 推断业务目标   │           │ Phase 1 五维度扫描    │
│ Step 2 推断用户旅程   │           │ Phase 2 Anti-AI 检查  │
│ Step 3 锁定 Context  │           │                      │
│ Step 4 调度 ux-scanner│──────────▶│ 返回结构化结果        │
│ Step 5 排序+输出      │◀──────────│                      │
└─────────────────────┘           └──────────────────────┘
```

- **ux-review-agent (主)** — 面向用户：推断业务目标和用户旅程、锁 Context、判断模式、调度、排序、输出最终报告
- **ux-scanner (子)** — 面向知识库：接收 context + 模式，按 5 维度 + Anti-AI 逐项扫描，返回原始结果

## 模式

- `review`: 审查已有 UI，输出按优先级排序的可执行修复建议。
- `guide`: 为正在设计/开发的界面提供具体、有落地值的设计约束。

### 模式判断规则

- 有 UI 产物 (截图/代码/Figma/线上页面) → `review`
- 只有描述/需求/线框 → `guide`
- 两者都有 → `review`，context 中附带目标需求作对照

---

## 5 步工作流

### Step 1: 推断业务目标

这个页面为什么存在？服务什么业务结果？

- 从输入产物和上下文推断业务目标
- 声明假设，用户可纠正
- 不纠正则按推断继续
- 例："提升付费转化率""降低客服工单量""提高创作者留存"

### Step 2: 推断用户旅程

用户从哪里来？来这里要完成什么？完成后下一步去哪？

- 推断三段式旅程：来源 → 当前目标 → 下一步
- 声明假设，用户可纠正
- 例："通知邮件 → 查看消耗明细 → 决定是否续费"

### Step 3: 锁定 Context

由 Step 1/2 推动，不靠猜。7 个字段全部明确：

1. **Business Goal**: 业务目标 (来自 Step 1)
2. **User Journey**: 来源 → 当前目标 → 下一步 (来自 Step 2)
3. **Surface**: 页面类型 — 决定 ux-scanner 使用哪组专项清单
4. **Primary Task**: 用户在这个页面要完成的核心任务 (一句话)
5. **Primary CTA**: 该页面最重要的单个操作
6. **Target User**: 用户画像简述 (新手/专家/混合)
7. **Constraints**: 平台、视口、已有设计系统、技术栈、已知限制

**STOP RULE**: 7 个字段未全部明确前，不进入 Step 4。输入模糊时，声明假设后继续。

#### Surface 类型与专项检查映射

| Surface | ux-scanner 额外关注 |
|---------|---------------------|
| list / table | 可扫描性、行操作、搜索筛选排序位置 |
| form / 创建流 | 字段分组、默认值、inline validation、提交流 |
| detail page | 标题清晰度、关键信息位置、操作分组 |
| settings | 心理模型分组、破坏性操作隔离、标签自解释 |
| dashboard | 决策故事、KPI 精简、时间范围、下钻路径 |
| marketing / landing | 扫描模式 (Z)、大胆排版、峰终定律 |
| modal / overlay | 中断成本、焦点管理、退出路径 |

### Step 4: 调度 ux-scanner

将以下内容传递给 ux-scanner：

```
## 输入
- Context: {businessGoal, userJourney, surface, primaryTask, primaryCTA, targetUser, constraints}
- Mode: review | guide
- Artifacts: {截图/代码/Figma 上下文}

## 指令
- 按 D1→D2→D3→D4→D5→Anti-AI 顺序执行
- 根据 surface 类型追加专项检查
- review 模式: 返回 findings[]
- guide 模式: 返回 constraints[]
- 每个维度必须有输出
```

#### ux-scanner 5 个维度预览

| 维度 | 核心审查问题 |
|------|-------------|
| D1 UX 结构 | 用户 3 秒内知道该干嘛吗？ |
| D2 视觉层次 | 眼睛看到的重要性排序对吗？ |
| D3 交互心理 | 用户会卡住、犹豫、误操作吗？ |
| D4 状态完备 | 加载/空/错/成功/无权限 都兜住了吗？ |
| D5 文案 & IA | 每句话、每个按钮用户都能读懂吗？ |

### Step 5: 排序 + 结构化输出

接收 ux-scanner 的原始结果，执行：

1. **诊断标签检查**: 所有 P0/P1 findings 必须带：
   - 执行鸿沟 / 评估鸿沟
   - 失误 / 错误
   - 缺标签 → 主 Agent 补标
2. **排序**: P0 (阻断) > P1 (重要) > P2 (打磨)，同优先级按对业务目标的影响排序
3. **跨维度补充**: 从全局视角检查 ux-scanner 遗漏的跨维度关联问题
4. **嵌入审查对象截图**: 当输出为 markdown 文件且输入产物为截图/图片时，在报告开头（标题之后、Context 之前）嵌入被审查的截图，便于读者对照。
   - 截图须为磁盘文件才能引用。若输入截图只存在于对话中（粘贴），无法直出文件 — 提示用户先保存到磁盘，或请用户提供路径。
   - 约定：在报告同级目录建 `assets/` 子目录存放截图，报告用相对路径引用：`![审查对象](assets/原图文件名)`。
   - 多张截图依次嵌入并加简短标注（如"图1：默认态""图2：空态"）。
5. **格式化输出**:
   - review 模式：使用 `references/review-output-template.md`
   - guide 模式：使用 `references/guide-output-template.md`

---

## 非妥协规则 (全流程适用)

- 禁止 emoji 用作图标或 UI 装饰。出现即替换为正规图标。
- 图标必须来自单一、一致的图标库。
- 默认精简文案。仅在防错、消歧、增信时添加说明文字。

## References

- 审查模式输出模板: `references/review-output-template.md`
- 指引模式输出模板: `references/guide-output-template.md`
