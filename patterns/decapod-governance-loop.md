# Pattern: Decapod Governance Loop

## 解决的问题
即使在一个 Task 内部，也要有明确的意图锁定、上下文隔离、验证门禁。防止 Agent 在代码执行中越界、做未授权的修改、或降低验证标准。

## 在 Framework 中的位置
嵌入 Decapod：todo → infer orientation → workspace ensure → implement → validate → proof gate。

## 执行步骤

```
1. Decapod todo add + claim
   ├── 注册一个治理 todo 项
   └── 当前 Agent claim 这个 todo

2. Decapod infer orientation --format text
   ├── 把模糊的 task 拆解成明确 scope
   ├── 输出：什么能做、什么不能做、proof 要求
   └── 回写 orientation 到 task 文件

3. Decapod workspace ensure
   ├── 创建 git worktree 隔离工作区
   ├── 在隔离分支上工作
   └── 不污染主分支

4. 在隔离 worktree 中执行（Act）
   ├── 按 orientation 限定的 scope 执行
   ├── 不越界
   └── 受保护路径自动防修改

5. Decapod validate
   ├── 176 项验证
   └── 46 道 proof gate
   └── 全部通过才算完成

6. Decapod todo done --validated
   ├── 标记 todo 为已完成（已验证）
   └── 清理 worktree
```

## 关键约束

- **没有 Decapod 的代码执行 = 没有门禁的裸执行（禁止）**
- Decapod 的定位是"推理前 Faculty"，不是"推理后 Validation"
- orientation 必须在 workspace 创建之前执行

## 与 Trellis task 的关系

```
Trellis task 层
├── 读 prd.md → 确定当前 Step
├── 如果涉及代码修改：
│   └── Decapod Governance Loop（完整 6 步）
│        ├── todo add + claim
│        ├── infer orientation
│        ├── workspace ensure
│        ├── 在 worktree 中实现
│        ├── validate
│        └── todo done --validated
└── 继续下一 Step 或完成 task
```

## 安全规则

- code 修改必须在 isolation worktree 中
- 不允许直接在 main/master 分支上修改代码
- orientation 不通过 → 不进入 workspace
- validate 不通过 → 不标记完成
