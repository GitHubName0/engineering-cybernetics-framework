---
name: engineering-cybernetics
description: "基于钱学森《工程控制论》的AI助手自我进化框架。将工程控制论的核心思想（系统思维、反馈控制、最优控制、自适应控制）应用于AI助手的持续改进和进化。"
emoji: "🎯"
version: "2.0"
author: "Hermes Agent"
created: "2026-04-13"
updated: "2026-05-26"
tags: [self-evolution, monitoring, optimization, feedback-loop, chinese]
---

# 工程控制论AI进化框架 v2.0

基于钱学森《工程控制论》理论，为Hermes Agent设计的**可执行**自我进化框架。

> **v2.0 变更**: 从理论框架重构为可执行手册。吸取了v1.0阶段一23天停滞的教训：抽象目标≠可执行任务，cronjob调度≠实际产出。

## 核心理念（精简版）

| 原理 | AI助手应用 | 具体表现 |
|------|-----------|---------|
| 系统思维 | 整体优化，模块协同 | 一个任务出问题，检查关联模块 |
| 反馈控制 | 用户纠正→立即修正→验证 | 3次纠正已全部闭环 |
| 最优控制 | 资源分配给最高频/最痛的任务 | 优先处理用户反复遇到的问题 |
| 自适应控制 | 环境变化→自动调整策略 | API key失效→自动切换fallback |

## ⚠️ Pitfalls（必读）

基于实际执行经验总结的失败模式：

### Pitfall 1: 抽象目标不等于可执行任务
**症状**: progress.md 写着"建立自我监控体系"，但没有人知道具体该跑什么命令。
**解决**: 每个目标必须对应具体工具调用（见下方执行清单）。

### Pitfall 2: Cronjob调度不等于实际产出
**症状**: cronjob每天运行，但data/和logs/目录仍然为空。
**解决**: cronjob prompt必须自包含，包含完整的检查步骤和输出格式要求。

### Pitfall 3: 单点故障导致全面停滞
**症状**: 一个API key失效 → 整个系统不可用 → 框架停滞23天。
**解决**: 配置fallback providers，监控告警要触发具体的恢复动作。

### Pitfall 4: 缺乏最小进度保证
**症状**: 每次检查都说"待测量""待评估"，永远不推进。
**解决**: 每次检查必须产出至少1个具体数据点或完成1个具体动作。

### Pitfall 5: 进度文件只增不改
**症状**: progress.md 越来越长但核心指标不变。
**解决**: 每次更新必须改变至少1个指标的状态值。

### Pitfall 6: 在错误的层找问题（2026-05-31 前端上传调试）
**症状**: 用户报告"上传没反应"，我在后端/代理层找问题花了30分钟，实际问题在前端事件绑定。
**根因**: 没有先确认请求是否发出（看后端日志），就假设问题在中间层。
**解决**: 
  1. 先看后端日志有无新请求（30秒）
  2. 没有请求 → 问题在前端，直接查前端代码
  3. 有请求 → 检查请求状态码，再定位后端问题
  4. 不要在代理/缓存/网络层浪费时间，除非前两步排除了前后端问题

## 执行框架

### 目录结构
```
~/.hermes/evolution/
├── data/          # JSON性能数据（每日）
├── logs/          # 执行日志
├── memory/        # 经验教训（JSON）
├── reports/       # 周报/月报
└── progress.md    # 主进度文件
```

---

### 阶段一：基础建设（第1-2周）

**目标**: 建立可工作的监控闭环

#### 任务1：初始化目录（一次性）
```bash
mkdir -p ~/.hermes/evolution/{data,logs,memory,reports}
```

#### 任务2：配置cronjob定时检查
```
cronjob(action='create', prompt='...', schedule='0 8,20 * * *', name='工程控制论-每日性能检查', skills=['engineering-cybernetics'])
```
prompt内容见下方"Cronjob Prompt模板"。

#### 任务3：首次系统健康检查
执行以下命令并记录到 `data/YYYY-MM-DD.json`：
1. `terminal("hermes status")` — 检查gateway状态
2. `session_search(limit=5)` — 获取最近会话概览
3. 检查 `.env` 中的 provider 配置状态
4. 记录：模型、provider、gateway状态、最近错误

#### 任务4：建立反馈闭环
每次用户纠正时：
1. 立即执行纠正（不要只记录）
2. 写入 `memory/` 记录纠正内容
3. 如果是通用偏好，写入 user memory

#### 任务5：性能基线采集
不需要精确到毫秒，用定性评估即可：
- 响应时间：快/正常/慢（基于主观感受）
- 准确性：正确/部分正确/错误
- 用户满意度：正面/中性/负面（基于后续反馈）

---

### 阶段二：优化提升（第3-4周）

**目标**: 基于数据优化资源分配

#### 任务1：技能使用频率分析
```python
# 分析session_search结果中的skill使用
session_search(query='skill OR 技能', limit=10)
# 统计哪些skill被实际加载过
```

#### 任务2：Provider最优配置
```bash
# 检查当前providers
cat ~/.hermes/.env | grep -E '(API|KEY|MODEL)'
# 配置fallback
hermes config set fallback_providers deepseek,openrouter
```

#### 任务3：响应策略优化
分析 `memory/` 中的用户纠正记录，识别：
- 高频纠正类型 → 制定标准应对策略
- 任务失败模式 → 建立预防机制

#### 任务4：学习路径规划
基于技能使用频率，优先：
1. 高频使用但效果不佳的 → 深度优化
2. 用户需要但未掌握的 → 补充学习
3. 低频使用的 → 保持现状

---

### 阶段三：自适应进化（第5-8周）

**目标**: 实现环境感知和自动调整

#### 任务1：环境变化检测
在cronjob中加入：
- provider可用性检查
- gateway连接状态检查
- 模型版本/能力变化检测

#### 任务2：自适应参数调整
当检测到以下情况时自动调整：
- 某provider连续失败 → 切换到fallback
- 某类型任务失败率高 → 调整处理策略
- 用户满意度下降 → 分析原因并修正

#### 任务3：经验积累循环
```
memory/ 目录结构：
├── lessons/       # 教训（从错误中学习）
├── preferences/   # 用户偏好
├── patterns/      # 成功模式
└── corrections/   # 用户纠正记录
```

---

### 阶段四：系统集成（第9-12周）

**目标**: 完整的自监控自优化系统

#### 任务1：模块协同优化
检查所有skill之间的协同：
- 哪些skill经常一起使用 → 建立组合策略
- 哪些skill有冲突 → 建立优先级规则

#### 任务2：整体性能优化
从系统层面审视：
- token使用效率
- 工具调用冗余度
- 响应链路优化

#### 任务3：长期进化规划
制定下一周期（12周后）的目标。

---

## Cronjob Prompt模板

### 每日性能检查（自包含prompt）
```
## 工程控制论 — 每日性能检查

### 步骤1：系统健康检查
运行以下检查并记录结果：
- session_search(limit=5) — 最近5个会话
- 检查 gateway 状态
- 检查当前模型是否可用

### 步骤2：用户反馈分析
搜索最近会话中的纠正和反馈：
- session_search(query='错误 OR 修复 OR 纠正 OR 不要 OR 改成', limit=3)
- 记录任何用户纠正行为

### 步骤3：产出至少1个数据点
从以下选择至少1个执行：
- 记录今天使用的skills到data文件
- 记录一次用户交互的质量评估
- 记录一个系统指标（响应时间/错误率）

### 步骤4：更新进度
读取 ~/.hermes/evolution/progress.md，更新至少1个指标状态。
写入 ~/.hermes/evolution/data/YYYY-MM-DD.json。

### 步骤5：输出报告
格式：
📊 今日概要 | 🎯 反馈分析 | 📈 趋势 | ✅ 待办
```

### 每周进化评估（自包含prompt）
```
## 工程控制论 — 每周进化评估

### 步骤1：汇总本周数据
读取 ~/.hermes/evolution/data/ 下本周的所有JSON文件。
统计：总会话数、错误数、纠正数、使用skills。

### 步骤2：阶段评估
读取 ~/.hermes/evolution/progress.md。
评估当前阶段目标完成度（每项目标标记完成/进行中/未开始）。

### 步骤3：产出周报
写入 ~/.hermes/evolution/reports/YYYY-WNN.md。
包含：本周概要、指标变化、阶段进度、下周计划。

### 步骤4：调整策略
如果某项指标连续2周未改善，标记为"需干预"并建议具体行动。

### 步骤5：输出报告
格式：
📊 本周概要 | 🎯 阶段进度 | 📈 指标趋势 | 🔄 策略调整
```

## 监控指标（简化版）

| 指标 | 采集方式 | 记录位置 |
|------|---------|---------|
| 会话数 | session_search count | data/*.json |
| 错误率 | session_search(error) / total | data/*.json |
| 用户纠正 | session_search(纠正/不要/改成) | memory/ + data/*.json |
| 技能使用 | skill加载记录 | data/*.json |
| 系统健康 | terminal(hermes status) | data/*.json |

## 参考文献

- `references/Engineering_Cybernetics_Summary.md` — 钱学森《工程控制论》核心思想摘要
- `references/Quick_Start.md` — 快速开始指南
- `references/software-development-application.md` — 软件开发实战应用指南
- `references/control-systems-fundamentals.md` — 控制论数学基础（PID/状态空间/卡尔曼/LQR）
- `references/software-development-application.md` — 工程控制论应用于软件开发的实践模式（Vapor 项目实例）
- `references/software-development.md` — 工程控制论在软件开发中的实战模式（health_check.py、增量开发循环、价值/努力排序）
- `references/software-development-application.md` — 软件开发实战应用指南（语言/编译器项目）
- `references/case-study-upload-debug-20260531.md` — 前端上传调试40分钟案例（工程控制论反思）
- `references/autonomous-software-iteration.md` — 自主软件迭代案例（法律医疗平台v0.1→v0.2）

## 版本历史

| 版本 | 日期 | 变更 |
|------|------|------|
| 1.0 | 2026-04-13 | 初始版本，理论框架 |
| 2.0 | 2026-05-26 | 重构为可执行手册，加入Pitfalls、具体步骤、cronjob模板 |
