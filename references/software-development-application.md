# 工程控制论 × 软件开发

## 应用模式

将工程控制论四原理应用于编程语言/系统软件开发。

### 1. 系统思维 — 模块协同

**原则**: 一个组件的改动影响整个系统。

**实践**:
- 改 Lexer → 可能影响 Parser（token 类型变了）
- 改 Parser → 可能影响 Interpreter（AST 节点变了）
- 改 Interpreter → 可能影响 REPL（执行路径变了）
- 改 VM Compiler → 可能影响 VM（指令集变了）

**工具**: 每次改动后运行全量测试（不只是当前模块的测试）

```
health_check.py → 运行所有测试套件 → 100% 通过率
```

### 2. 反馈控制 — 测试即反馈

**原则**: 测试是反馈信号，不是负担。

**实践**:
- 编码 → 运行测试 → 观察结果 → 修正 → 编码
- 失败的测试 = 负反馈信号 → 立即修复
- 通过的测试 = 正反馈 → 记录指标，继续
- 通过率必须 100%，不达标不推进新功能

**工具**: health_check.py 产出可度量数字

```
开发前: health_check() → 基线 (如 106/106)
开发中: 每 5 个改动 → health_check() → 验证无回归
开发后: health_check() → 对比基线 (如 135/135, +29)
```

### 3. 最优控制 — 价值/努力比

**原则**: 资源分配给最高价值任务。

**实践**:
- 列出所有待做任务
- 对每个任务评估：价值 (高/中/低) × 努力 (高/中/低)
- 优先做 高价值/低努力 的任务
- 低价值/高努力 的任务推迟或放弃

**示例**:
```
P1 高性价比: REPL (价值中/努力低), 错误信息 (价值中/努力低)
P2 高价值:   字节码VM (价值高/努力高), 模块系统 (价值高/努力中)
P3 低优先:   LSP (价值中/努力高), 自举 (价值高/努力极高)
```

### 4. 自适应控制 — 修根因不修症状

**原则**: 遇到问题时修复根本原因，而不是绕过。

**实践**:
- Parser 不支持顶层语句 → 修改 Parser（不是在 REPL 里包装代码）
- VM 的 LOAD 机制错误 → 修改 LOAD 实现（不是跳过测试）
- 闭包参数不传递 → 修改 CALL handler（不是标记为已知限制）

**反模式**:
- "先跳过这个测试，以后再修" → 技术债务累积
- "用 workaround 绕过" → 下次遇到同样的问题

### 5. 可度量指标

每个项目都应有 health_check.py：

```python
# 采集
tests_passed, tests_total = run_all_tests()
src_lines = count_source_lines()
test_lines = count_test_lines()
test_ratio = test_lines / src_lines

# 输出
print(f"测试: {tests_passed}/{tests_total} ({pass_rate}%)")
print(f"代码: {src_lines} 行源码, {test_lines} 行测试")
print(f"测试比: {test_ratio}%")

# 对比
delta_tests = tests_total - previous_tests_total
delta_lines = src_lines - previous_src_lines
print(f"较上次: +{delta_tests} 测试, +{delta_lines} 行")
```

### 6. 开发循环模板

```python
# 1. 采集基线
baseline = health_check()  # 如 106/106

# 2. 规划任务
tasks = [("特性A", "高价值/低努力"), ("特性B", "中价值/中努力")]

# 3. 逐项实现
for task_name, priority in tasks:
    implement(task_name)
    result = health_check()
    assert result.pass_rate == 100%  # 质量门禁
    print(f"✓ {task_name}: {result.tests_passed}/{result.tests_total}")

# 4. 最终验证
final = health_check()
print(f"总计: {final.tests_passed}/{final.tests_total}")
```

## Vapor 项目实例

### 指标追踪

```
Session 1: 18/18  (核心解释器)
Session 2: 81/81  (+63 标准库)
Session 3: 106/106 (+25 REPL)
Session 4: 135/135 (+29 VM基础)
Session 5: 149/149 (+14 VM高级: 闭包/match/struct/enum/插值)
Session 6: 155/155 (+6 GC)
Session 7: 163/135 (+8 IO/网络/时间)
```

### 反馈闭环实例

```
问题: VM 测试 0/29 通过
反馈: "Not callable: None" + "Unknown opcode: 0"
诊断: LOAD/STORE 使用栈偏移而非名称查找
修复: 改为 globals 字典名称查找
验证: 17/29 通过
继续: 修复其他问题 → 29/29 → 43/43
```
