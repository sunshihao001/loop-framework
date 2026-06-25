# Loop Inspector · 工作流审计工具

## 用途

检查一个项目是否正确应用了 Loop Framework：Framework 选择是否完整、Pattern 是否按规则启用、Design Axes 是否显式选择、Gate 是否可用。

## 检查清单

### 1. Framework 选择检查

```
□ Trellis/task 生命周期 Framework 已选择
  如果否 → ⚠️ 工程项目必须选 task 生命周期 Framework

□ 如果涉及代码修改 → Decapod 已选择
  如果否 → ⚠️ 没有 Decapod 的代码执行 = 没有门禁的裸执行

□ 如果涉及 Agent 交互 → Hermes 已选择
  如果否 → ⚠️ 跨会话上下文需要 Hermes

□ Framework 选择的原因已记录
  如果否 → 建议在 task.json 或设计文档中记录理由
```

### 2. Pattern 选择检查

```
□ Plan-Act-Verify 已启用（必需）
□ State Outside Context 已启用（必需）

□ 如果 >2 轮 → Clean-Context Continuation 已启用
□ 如果持续运行 → Loop Engineering 已启用
□ 如果涉及代码 → Decapod Governance Loop 已启用
□ 如果涉及数据分析 → Science Superpowers Preregister→Verify 已启用
□ 如果涉及重要决策 → 学习闭环已启用
```

### 3. Design Axes 检查

```
10 个轴全部显式选择（不允许默认）：

□ topology      选择值：_______
□ coordination  选择值：_______
□ session_span  选择值：_______
□ control_loop  选择值：_______
□ autonomy      选择值：_______
□ execution_isolation 选择值：_______
□ memory        选择值：_______
□ verification  选择值：_______
□ compaction    选择值：_______
□ tool_type     选择值：_______

如果任意轴未选择 → ⚠️ 设计坐标不完整
```

### 4. Gate 可用性检查

```
□ Gate 1: 文件完整性门禁      执行者确认：_______
□ Gate 2: Pattern 合规门禁    执行者确认：_______
□ Gate 3: 边界合规门禁        执行者确认：_______
□ Gate 4: 代码验证门禁        执行者确认：_______
□ Gate 5: 学习回写门禁        执行者确认：_______
□ Gate 6: 用户批准门禁        执行者确认：_______

如果任意 Gate 的执行者未确认 → ⚠️ 该门禁不可用
```

## 审计报告模板

```markdown
# Loop Inspector 审计报告

## 项目：{项目名称}
## 日期：{审计日期}
## 审计者：{Agent 名称}

### Framework
- 选中的 Framework：{列表}
- 缺失的 Framework：{列表}
- 结论：✅ / ⚠️ / ❌

### Pattern
- 启用的 Pattern：{列表}
- 缺失的 Pattern：{列表}
- 结论：✅ / ⚠️ / ❌

### Design Axes
- 已选择：{10/n}
- 未选择：{列表}
- 结论：✅ / ⚠️ / ❌

### Gates
- 可用：{n/6}
- 缺失：{列表}
- 结论：✅ / ⚠️ / ❌

### 总体评分
[ ] 完整（全部通过）
[ ] 有警告（有非阻断性缺失）
[ ] 不合格（有阻断性缺失）
```
