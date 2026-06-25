# 实例：meme-foundation-lock

## meme 项目的 Instance 配置

这是一个真实项目实例，展示了 Framework/Pattern/Axes 在 Solana Meme Paper-Only 决策工作流 OS 上的具体选择。

### Framework 选择

| Framework | 选择 | 理由 |
|-----------|------|------|
| **Trellis** | ✅ | task 生命周期管理，meme 的 Phase 0-5 分解 |
| **Hermes** | ✅ | 宿主调度、cron 循环、用户交互 |
| **Decapod** | ⬜ 待启用 | 需要为代码修改启用治理门禁 |
| **Codex** | ⬜ 待定 | 仅在需要代码实现时启用 |
| **dbskill** | ❌ | meme 不需要商业诊断 |
| **Science Superpowers** | ❌ | meme 不需要研究方法论门禁 |

### Pattern 选择

| Pattern | 选择 | 理由 |
|---------|------|------|
| **Plan-Act-Verify** | ✅ | 必需，每轮执行的基础 |
| **State Outside Context** | ✅ | 状态写入 `.trellis/tasks/` 文件 |
| **Clean-Context Continuation** | ✅ | 跨 cron 多 session 执行 |
| **Loop Engineering** | ✅ | cron 驱动的持续循环 |
| **Decapod Governance Loop** | ⬜ | 待接入 |
| **学习闭环** | ✅ | 每轮结束后经验回写 |
| **Planner/Evaluator Split** | ❌ | 单 Agent 当前够用 |
| **Progressive Disclosure** | ✅ | 按需加载 skill |
| **Approval Checkpoints** | ✅ | 关键步骤需用户审批 |

### Design Axes 选择

| Axis | M选择的 | 说明 |
|------|---------|------|
| **topology** | `single` | 单 Agent（Hermes） |
| **coordination** | `orchestration` | Hermes 主导 |
| **session_span** | `multi-session` | 跨 cron 多次执行 |
| **control_loop** | `Plan-Execute` | 先读 prd → 判阶段 → 执行 |
| **autonomy** | `approval-required` | 关键步骤人工审批 |
| **execution_isolation** | `worktree` | 待启用 Decapod worktree |
| **memory** | `long-term (file)` | `.trellis/tasks/` + `docs/` |
| **verification** | `computational` | 文件存在性 + lint + read-back |
| **compaction** | `sliding-window` | 每轮读 prd.md 重启 |
| **tool_type** | `env + verify` | 文件 + 命令验证 |

### 边界条件

- **Paper-Only**：不写自动交易、不接实盘
- **No Auto-Trading**：系统只做决策，不执行交易
- **No Live Money**：纯纸面设计

### 项目结构

```
meme-repo/
├── .trellis/
│   ├── spec/          ← 全局规则
│   └── tasks/
│       └── meme-foundation-lock/
│           ├── task.json   ← Framework/Pattern/Axes 记录
│           ├── prd.md      ← Phase 0 需求
│           ├── design.md   ← 架构设计
│           ├── implement.md ← 执行步骤
│           └── verify.md   ← 验证清单
├── docs/
│   ├── 07_NEXT_ROADMAP.md
│   └── ...
└── README.md
```
