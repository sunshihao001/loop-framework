# AI Agent 工作流协议

> 完整版：Framework · Pattern · Instance 三层协议  
> 更新日期：2026-06-25  
> 状态：active  
> 取代：旧 8 层概念协议（工作流架构修正_意图发现到治理证明）

---

**前提共识**：Agent = Model + Harness。Harness 分三层：**Framework**（机制层，提供能力）、**Pattern**（可复用设计模式）、**Instance**（具体项目的配置和决策）。工作流的职责不是"选工具"，而是"选 Framework → 选 Pattern → 配 Instance"。

---

## 第一章：Framework（机制层）

Framework 回答 **"能做什么"**，不回答"该怎么做"。每种 Framework 提供不同的原生能力集。

### 1.1 当前 Framework 清单

| Framework | 版本 | 原生能力 | 适合场景 |
|-----------|------|----------|----------|
| **Trellis** | 0.6.3 | task 生命周期 (prd→design→implement→verify), spec 系统, mem 跨会话记忆, channel multi-agent | 工程项目的需求→设计→实现→验证 |
| **Decapod** | 0.60.2 | todo + claim + infer orientation + workspace ensure (git worktree) + validate + proof gate + constitution + session | Agent 自驱治理 loop，每个生命节点的意图锁定与验证门禁 |
| **Hermes** | — | Agent 运行时、cron 调度、skill 系统、memory、gateway、平台桥接 | Agent 宿主、宏观调度、跨会话上下文 |
| **Codex** | — | 代码执行、文件修改、长任务 | 实现层 |
| **dbskill** | v2.14.2 | 21 个商业/内容/决策诊断工具 | 快速路由、商业诊断 |
| **Science Superpowers** | — | 15 个研究 skill：framing/prior-work/design/preregister/execute/verify/red-team | 深度方法论门禁（数据分析和 claim 前验证） |

### 1.2 Framework 选择规则

```
1. 任何工程项目 → 至少选一个 task 生命周期 Framework（Trellis）
2. 涉及 Agent 执行、用户交互、会话管理 → 必须配 Hermes
3. 涉及代码修改 → 必须配 Codex（执行）+ Decapod（治理门禁）
4. 涉及商业诊断/模糊目标 → 用 dbskill（按需）
5. 涉及数据分析/统计验证 → 用 Science Superpowers（按需）
6. 没有 Decapod 的代码执行 = 没有门禁的裸执行（禁止）
```

---

## 第二章：Pattern（可复用设计模式）

Pattern 回答 **"怎么做"**。每种 Pattern 解决一个特定问题。Pattern 嵌入在 Framework 的 task 生命周期中。

### 2.1 已确认 Pattern 清单

| Pattern | 解决的问题 | 在 Framework 中的位置 |
|---------|------------|----------------------|
| **Plan-Act-Verify** | 每个 task 的基础循环 | 嵌入 Trellis task 生命周期 |
| **State Outside Context** | 状态不依赖 Agent 上下文记忆，持久化到文件 | 嵌入 Framework 的 memory 机制 |
| **Clean-Context Continuation** | 长任务中定期重置上下文，从文件重启 | 嵌入 Hermes cron + Trellis task 文件 |
| **Loop Engineering (Self-triggering)** | 系统自动触发 Agent 工作，不用人推 | 嵌入 Hermes cron + loop pattern |
| **Decapod Governance Loop** | 每个 Task 内的意图锁定 + 隔离 worktree + 验证门禁 | 嵌入 Decapod todo→orientation→workspace→validate |
| **Preregister → Verify (Science Superpowers)** | 分析前固定假设，不先看结果 | 嵌入 Science Superpowers skill 链 |
| **学习闭环** | 任务结束后回写经验到技能/规则 | 嵌入 Trellis spec + Hermes skill |
| **Planner/Evaluator Split** | 执行和审查分离，不自检 | Subagent 或 Agent 间分工 |
| **Progressive Disclosure** | 按需加载 skill，不一次性塞入上下文 | Hermes skill 系统 |
| **Approval Checkpoints** | 关键操作需人工审批 | Hermes cron deliver + terminal confirm |

### 2.2 Pattern 选择规则

```
1. 每轮 task 必须包含 Plan-Act-Verify
2. 状态必须走 State Outside Context（写入文件，不靠内存）
3. 超过 2 轮的工作流 → 必须启用 Clean-Context Continuation
4. 持续运行的工作流 → 必须启用 Loop Engineering（cron）
5. 涉及代码修改 → 必须启用 Decapod Governance Loop
6. 涉及数据分析 → 必须启用 Science Superpowers Preregister→Verify
7. 涉及重要决策 → 必须启用学习闭环（错误回流）
8. Pattern 不是全部启用，是按需组合
```

---

## 第三章：Design Axes（设计坐标系）

每个项目或 task 在启动时，必须先显式选择 10 个设计轴的值。不能靠默认。

| Axis | 含义 | 可选值 |
|------|------|--------|
| **topology** | single ↔ multi | `single` / `multi` |
| **coordination** | orchestration ↔ cooperation | `orchestration` / `cooperation` |
| **session_span** | single-session ↔ multi-session | `single-session` / `multi-session` |
| **control_loop** | ReAct / Plan-Execute / Tree Search / ... | `ReAct` / `Plan-Execute` / `Tree Search` |
| **autonomy** | fully-autonomous ↔ approval-required ↔ supervised | `fully-autonomous` / `approval-required` / `supervised` |
| **execution_isolation** | none ↔ worktree ↔ sandbox ↔ full VM | `none` / `worktree` / `sandbox` / `full VM` |
| **memory** | working / long-term / shared | `working` / `long-term` / `shared` |
| **verification** | computational ↔ inferential | `computational` / `inferential` |
| **compaction** | summarization / sliding-window / ... | `summarization` / `sliding-window` |
| **tool_type** | function / env / verify / workflow | `function` / `env` / `verify` / `workflow` |

---

## 第四章：Instance（具体配置）

每个项目在 `.trellis/tasks/<task>/` 中记录具体的 Framework、Pattern、Axes 选择。

```
<project>/.trellis/
  spec/           ← 全局规则
  tasks/
    <task-name>/
      task.json   ← 记录 Framework + Pattern + Axes 选择
      prd.md      ← 需求
      design.md   ← 架构 + Axes
      implement.md ← 执行步骤
      verify.md   ← 验证清单
```

---

## 第五章：工作流执行流程

### 5.1 启动流程

```
用户表达需求
  ↓
Stage 0: 意图发现（Hermes 主动引导 + 记忆驱动）
  ↓
Framework 选择（先选底座）
  1. 要不要 task 生命周期？ → Trellis
  2. 要不要 Agent 宿主？   → Hermes
  3. 要不要治理门禁？       → Decapod
  4. 要不要代码执行？       → Codex
  ↓
Pattern 选择（按需组合）
  - Plan-Act-Verify（每轮必需）
  - State Outside Context（必需）
  - Clean-Context Continuation（跨 session 必需）
  - Loop Engineering（持续运行必需）
  - Decapod Governance Loop（代码修改必需）
  - 学习闭环（重要决策后必需）
  ↓
Design Axes 显式选择
  ↓
Instance 初始化
  trellis init
  decapod init --proof（如果需要）
  创建 task 目录
  写入 task.json（含 Framework/Pattern/Axes 记录）
  ↓
进入执行循环
```

### 5.2 执行循环

```
每轮作业：

Trellis task 层
├── 读 prd.md → 确定当前 Phase/Step
├── 执行 Step（Plan）
│   └── 如果涉及代码修改：
│       ├── Decapod todo add + claim
│       ├── Decapod infer orientation → 锁定意图
│       ├── Decapod workspace ensure → 建隔离 worktree
│       └── 在 worktree 中执行（Act）
├── 验证（Verify）
│   ├── 文件完整性检查
│   ├── 命令执行验证
│   └── 如果涉及代码：Decapod validate
├── 沉淀
│   ├── 更新 task 文件
│   ├── 更新 07_NEXT_ROADMAP.md
│   └── 同步 Obsidian
└── 学习闭环
    ├── 记录本轮错误/修正
    └── 回写经验到 skill 或 spec
```

---

## 第六章：验证门禁

| 门禁 | 检查项 | 由谁执行 |
|------|--------|----------|
| ✅ 文件完整性 | 目标文件存在且内容完整 | Hermes read-back |
| ✅ Pattern 合规 | 本轮是否按 prd.md 的 Pattern 规则执行 | Hermes + verify.md |
| ✅ 边界合规 | 是否违反项目边界 | Hermes 越界检测 |
| ✅ 代码验证 | 如果涉及代码：decapod validate 通过 | Decapod |
| ✅ 学习回写 | 重要错误/修正已回写 skill 或 spec | Hermes |
| ✅ 用户批准 | 关键步骤已通知用户并获确认 | Hermes cron deliver |

---

## 第七章：与旧协议的映射

| 旧 8 层概念 | 在新协议中的位置 |
|-------------|-----------------|
| ⓪ 意图发现 | Stage 0（启动流程的入口，不在 Framework/Pattern/Instance 中） |
| ① 快速路由 | Framework 选择 + Pattern 选择 |
| ② 深度方法论 | Science Superpowers Pattern（可选，按需启用） |
| ③ 宏观协调 | Hermes Framework |
| ④ 治理·推理前 | Decapod Framework 的 infer orientation + workspace ensure |
| ⑤ 实现 | Codex Framework + Trellis task implement |
| ⑥ 治理·推理后 | Decapod Framework 的 validate + proof gate |
| ⑦ 沉淀 | Trellis task 文件 + Obsidian |
| ⑧ 学习闭环 | 学习闭环 Pattern |

旧协议的根问题：**把 9 个概念层平铺在一张表上，分配了 9 个工具名，但没说它们是 Framework/Pattern/Instance 中的哪一层。** 这是用分类代替了机制——有了正确的概念，但没有能让 Agent 自动执行的机制。
