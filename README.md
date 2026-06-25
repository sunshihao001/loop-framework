# Loop Framework · AI Agent 工作流机制工程

> Protocol = Concept + Framework + Gate  
> 每个层必须有能自动流转的 Framework 承载、有明确可执行的门禁 Gate 验证。

**Loop Engineering Framework** —— 不再是"8 层概念 + 工具分配"，而是 **Framework / Pattern / Instance 三层协议**。

---

## 核心理念

| 层 | 回答 | 示例 |
|---|------|------|
| **Framework** | 能做什么 | Trellis（task 生命周期）、Decapod（治理 loop）、Hermes（宿主调度） |
| **Pattern** | 怎么做 | Plan-Act-Verify、Decapod Governance Loop、学习闭环 |
| **Design Axes** | 坐标系 | 10 个设计轴显式选择，不给默认值 |
| **Instance** | 我的项目选了什么 | task.json 记录 Framework/Pattern/Axes 选择 |

工作流的职责不是"选工具"，而是 **选 Framework → 选 Pattern → 配 Instance**。

---

## 快速开始

```bash
# 1. 选 Framework
# 工程项目 → Trellis
# 需治理门禁 → +Decapod
# 需宿主调度 → +Hermes
# 需代码执行 → +Codex

# 2. 选 Pattern（按需组合）
# Plan-Act-Verify（必需）
# State Outside Context（必需）
# Decapod Governance Loop（代码修改必需）
# 学习闭环（重要决策后必需）

# 3. 配 Design Axes（10 轴显式选择，不靠默认）

# 4. 初始化 Instance
# trellis init
# decapod init --proof
# 创建 task 目录
# 写入 task.json
```

---

## 目录结构

```
loop-framework/
├── README.md
├── docs/
│   ├── protocol.md           # 完整三层协议
│   ├── stage0-intent.md      # Stage 0 意图发现协议
│   └── governance-gates.md   # 验证门禁定义
├── patterns/
│   ├── plan-act-verify.md
│   ├── decapod-governance-loop.md
│   └── learning-closed-loop.md
├── templates/
│   ├── task.json              # Instance 配置模板
│   ├── prd.md                 # 需求文档模板
│   └── verify.md              # 验证清单模板
├── examples/
│   └── meme-foundation-lock/  # 真实项目实例
└── tools/
    └── loop-inspector.md      # 工作流审计工具
```

---

## Framework 选择规则

1. 任何工程项目 → 至少选一个 task 生命周期 Framework（**Trellis**）
2. 涉及 Agent 执行、用户交互、会话管理 → 必须配 **Hermes**
3. 涉及代码修改 → 必须配 **Codex**（执行）+ **Decapod**（治理门禁）
4. 涉及商业诊断/模糊目标 → 按需用 **dbskill**
5. 涉及数据分析/统计验证 → 按需用 **Science Superpowers**
6. **没有 Decapod 的代码执行 = 没有门禁的裸执行（禁止）**

---

## Pattern 选择规则

1. 每轮 task 必须包含 **Plan-Act-Verify**
2. 状态必须走 **State Outside Context**（写入文件，不靠内存）
3. 超过 2 轮的工作流 → 启用 **Clean-Context Continuation**
4. 持续运行的工作流 → 启用 **Loop Engineering（cron）**
5. 涉及代码修改 → 启用 **Decapod Governance Loop**
6. 涉及数据分析 → 启用 **Science Superpowers Preregister→Verify**
7. 涉及重要决策 → 启用 **学习闭环**（错误+修正回写）

---

## 设计轴（10 Axes）

| Axis | 含义 | 可选值 |
|------|------|--------|
| topology | 拓扑 | single / multi |
| coordination | 协调 | orchestration / cooperation |
| session_span | 会话跨度 | single-session / multi-session |
| control_loop | 控制循环 | ReAct / Plan-Execute / Tree Search |
| autonomy | 自主度 | fully-autonomous / approval-required / supervised |
| execution_isolation | 执行隔离 | none / worktree / sandbox / full VM |
| memory | 记忆 | working / long-term / shared |
| verification | 验证 | computational / inferential |
| compaction | 压缩 | summarization / sliding-window |
| tool_type | 工具类型 | function / env / verify / workflow |

---

## 验证门禁

| 门禁 | 检查项 | 执行者 |
|------|--------|--------|
| ✅ 文件完整性 | 目标文件存在且内容完整 | Hermes read-back |
| ✅ Pattern 合规 | 按 prd.md 的 Pattern 规则执行 | Hermes + verify.md |
| ✅ 边界合规 | 是否违反项目边界（Paper-Only 等） | Hermes 越界检测 |
| ✅ 代码验证 | decapod validate 通过 | Decapod |
| ✅ 学习回写 | 重要错误/修正已回写 | Hermes |
| ✅ 用户批准 | 关键步骤已通知并获确认 | Hermes cron deliver |

---

## 相关资源

- [三层协议全文](docs/protocol.md)
- [Stage 0 意图发现协议](docs/stage0-intent.md)
- [Decapod 治理 Loop 模式](patterns/decapod-governance-loop.md)
- [学习闭环模式](patterns/learning-closed-loop.md)

---

> **免责声明**：本框架是一个概念性 / 方法论框架，旨在为 AI Agent 工作流提供结构化指导。其中引用的工具（Trellis、Decapod、Hermes、Codex 等）均属于各自原作者/项目，本仓库仅为用户对这些工具的策略性使用提供参考。
