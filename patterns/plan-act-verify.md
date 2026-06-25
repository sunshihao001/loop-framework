# Pattern: Plan-Act-Verify

## 解决的问题
每个 task 的原子执行循环。确保任务不是"直接做"，而是先计划、再执行、最后验证。

## 在 Framework 中的位置
嵌入 Trellis task 生命周期：prd → design → implement → verify 的自然体现。

## 执行步骤

```
1. Plan
   ├── 读 prd.md / design.md → 明确本轮目标
   ├── 检查前一轮的 verify.md → 知道从哪里继续
   ├── 分解为最小可执行步骤（1-3 步）
   └── 输出：执行计划（写入 implement.md）

2. Act
   ├── 按计划顺序执行每一步
   ├── 每步完成后做快速自检（文件存在？正确？）
   └── 输出：完成的文件/代码/决策记录

3. Verify
   ├── 对照计划检查每步是否完成
   ├── 执行 verify.md 中的检查项
   ├── 运行 decapod validate（如果涉及代码）
   └── 输出：验证结果（通过/失败，差异说明）
```

## 安全规则

- 不在 Plan 阶段做 Act
- 不在 Act 阶段修 Plan（除非发现计划有根本错误）
- Verify 不通过 → 返回 Act 修复，不继续
- Verify 全通过 → 标记本轮完成

## 组合使用

| 与 | 配合方式 |
|----|----------|
| State Outside Context | Plan 阶段读文件状态，Verify 后写文件状态 |
| Decapod Governance Loop | Act 阶段在 Decapod worktree 中执行 |
| 学习闭环 | Verify 后的经验回写 |
