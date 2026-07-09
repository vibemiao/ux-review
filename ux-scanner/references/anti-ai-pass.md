# Anti-AI 强制检查

逐项检查。任何违反项自动标记 P1 或更高。不可跳过检查项。
每个类别报告违反项或 "Pass"。

## 字体检查

- **禁止**: Inter, Roboto, Arial, Open Sans, system-ui
- **推荐**: Plus Jakarta Sans, Outfit, Manrope, DM Sans, Geist
- 违反 = P1

## 颜色检查

- **禁止**:
  - 纯黑 `#000`、纯白 `#fff`、纯灰 `#888`
  - 彩色背景上使用灰色文字
  - purple-to-blue 渐变、cyan-on-dark
  - `#6366f1` (generic indigo)
- **要求**:
  - Tinted neutrals：所有灰色带品牌色调 (例：品牌色 `#0066cc` → 灰色用 `#1a2a3a` 而非 `#333`)
  - 推荐 OKLCH 色彩空间替代 HSL
  - 深色模式需要更高对比度和彩度，不是简单反转
- 违反 = P1

## 布局检查

- **禁止**:
  - 所有内容包在卡片里
  - 卡片嵌套卡片
  - 千篇一律的 3 列卡片网格
  - 圆角 >12px 的 pill 风格
- **要求**:
  - 用留白和排版建立层次，而非边框/卡片
  - 卡片仅用于真正需要分组的内容
  - 响应式网格：`grid-template-columns: repeat(auto-fit, minmax(240px, 1fr))`
- 违反 = P1

## 动效检查

- **禁止**: bounce/elastic easing、入场动画过多、持续装饰性动画
- **要求**: fade → translate+fade → scale+fade (仅覆盖层)
- 违反 = P1

## 图标检查

- **禁止**: emoji 用作图标、混合多种图标风格
- **要求**: Lucide / Phosphor / Heroicons 等 (选一套，不混用)
- 违反 = P1

## Post-Pass Self-Check (生成后必查)

- **渐变克制**: 装饰性渐变每页最多 1 个。背景 + 按钮 + 边框同时用渐变 = P1。
- **No emoji as UI**: 检查 section icons、状态指示、按钮标签是否混入 emoji。
- **文案必要性**: 删除这段文字后，用户能通过布局/图标/位置理解吗？能 → 删除。
- **装饰正当性**: 每个视觉特效 (blur/glow/动画) 必须回答 "帮助用户理解什么？" 无答案 → 删除。
- **字体复查**: 是否使用了 Inter/Roboto？替换为 Plus Jakarta Sans/Outfit/Manrope。
- **颜色复查**: 是否有纯黑纯白纯灰？是否在彩色背景上用灰色文字？添加色调。
