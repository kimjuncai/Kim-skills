# Kim-skills

用于沉淀 Agent skills、Codex skills 与面向 Figma 的工作流。

## Audit + Fix Design System Combo

这个仓库当前包含两份彼此相关的 Codex skill，用于 Figma 设计系统审计与修复工作：

- `audit-design-system`
- `fix-design-system-finding`

目前，fix 工作流默认使用 Bee design system guidance。也就是说，这个 combo 可以被描述为一个通用的设计系统审计与修复流程，但当前实际的 fix 判断与修复标准，默认是以 Bee 为 source of truth。

整体流程如下：

1. 根据设计系统预期检查 Figma 页面或组件
2. 输出清晰、可排序的 findings，并附上证据与优先级
3. 对已确认的 findings 执行定向修复
4. 在需要时进行复查

## How To Use

### Prompt Format

使用下面这条 prompt format：

`Use Audit Design System [audit-design-system] and Fix Design System Finding on this Figma link: <FIGMA_URL>`

这条 prompt 的目标是：先根据目标设计系统对 Figma 进行审计，输出高信号的 findings，再在不扩展成无关 redesign 的前提下，修复被批准的 findings。

你也可以拆成两步来用：

1. `Audit this Figma link with [audit-design-system]: <FIGMA_URL>`
2. `Fix the approved findings with [fix-design-system-finding]: <FIGMA_URL>`

### 输入内容

建议提供：

- Figma link
- 目标 screen、frame 或 node（如果有）
- 已知的 design system source of truth
- 可选的关注点，例如 spacing、typography、component usage、accessibility 或 mobile layout

### 输出预期

对于 audit：

- 简洁总结
- 按优先级排序的 findings
- 与具体 node 或模式关联的证据
- 推荐的下一步动作

对于 fix：

- 修改了什么
- 解决了哪些 findings
- 还有哪些内容尚未关闭

## What These Skills Target

这个 combo 适合以下场景：

- 需要遵循某个既有设计系统的 Figma 页面
- 涉及共享 library、tokens 与 component usage rules 的工作
- 设计与工程之间的 audit-and-repair 协作流程

它尤其适合从 Figma URL 出发、目标不是泛泛“看一下设计”，而是要把 review 变成可执行、可修复结果的任务。

## Included Skills

### `audit-design-system`

这个 skill 用于检查 Figma screen、flow 或 component 与目标设计系统之间的偏差，例如：

- 应该使用 library instances 的地方却出现 detached 或 local-only components
- color、spacing、radius 或 typography 上的 token drift
- layout structure 不一致
- 缺失状态、可访问性问题或层级问题

主要输出：

- 结构化 findings 列表
- severity、impact 与 evidence
- 推荐的修复路径

### `fix-design-system-finding`

这个 skill 用于在 audit 之后，对选定 findings 进行修复，或者为后续实现生成 fix plan。

当前默认作用域：

- fix 步骤默认使用 Bee design system guidance
- 修复会依据 Bee 的 patterns、constraints 与 expected structure 来判断
- 除非显式替换 guidance layer，否则应将其视为 Bee-guided workflow

主要输出：

- 按 finding 分组的修复结果
- 更贴近设计系统的更新后结构
- 仍需人工确认的 tradeoff、blocker 或未决事项

## Fix Constraints

fix 步骤的范围是刻意收窄的。默认情况下，它不应扩展成无关的 redesign 或 design-system authoring 工作。

除非被明确要求，否则以下内容不在范围内：

- 创建全新的 design-system components 或 component sets
- 重新定义 source library architecture
- 发明新的 tokens、命名方案或治理规则
- 对整个页面进行大范围视觉 redesign
- 与 findings 无关的产品需求变更
- 仅为了风格统一而重写原本健康的区域

另外，当前 fix scope 也不应负责定义或发明超出 Bee guidance 本身的新系统标准。如果某个 finding 的解决方式需要反过来修改 Bee 本身，那么这应该被视为 design-system authoring work，而不是常规 fix pass。

## Repository Layout

```text
README.md
skills/
  audit-design-system/
    SKILL.md
  fix-design-system-finding/
    SKILL.md
docs/
  combo-overview.md
  figma-workflow.md
```

## Notes

- 这些 skills 在配合 Figma-aware tooling 时效果最好。
- Audit 与 fix 应该聚焦于真实的设计系统问题，而不是个人审美偏好。
- 当目标 library、tokens 与预期 component set 已知时，这个 combo 会更稳定。
- `fix-design-system-finding` 当前默认以 Bee guidance 作为修复标准。
