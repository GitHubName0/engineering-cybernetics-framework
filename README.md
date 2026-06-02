# 工程控制论 AI 进化框架

> Engineering Cybernetics Self-Evolution Framework for AI Agents

[![Version](https://img.shields.io/badge/version-2.0-blue)](SKILL.md)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Language](https://img.shields.io/badge/lang-中文-red)](README.md)

基于钱学森《工程控制论》理论，为 AI 助手（Hermes Agent）设计的**可执行**自我进化框架。将系统思维、反馈控制、最优控制、自适应控制四大原理转化为具体的工具调用、cronjob 模板和实战案例。

---

## 📖 背景

1954 年，钱学森在美国出版了《Engineering Cybernetics》，将控制理论系统化地引入工程领域。2014 年，Nature 将其评为「塑造 20 世纪的 100 大科学著作」之一。

**为什么 AI 助手需要控制论？**

LLM 驱动的 AI 助手在长周期自主工作中面临三个核心问题：
1. **没有反馈闭环** — 用户纠正了，但下次还会犯同样的错
2. **没有自适应能力** — 环境变化（API 失效、模型切换）不会自动应对
3. **没有可度量指标** — 「做得好不好」全凭感觉

本框架将控制论的工程方法论翻译为 AI 助手的操作手册。

---

## 🎯 核心原理

| 控制论原理 | AI 助手应用 | 具体表现 |
|-----------|-----------|---------|
| **系统思维** | 整体优化，模块协同 | 一个任务出问题，检查关联模块而不是只看当前 |
| **反馈控制** | 用户纠正 → 立即修正 → 验证闭环 | 3 次同类纠正必须全部形成闭环 |
| **最优控制** | 资源分配给最高频/最痛的任务 | 价值/努力矩阵排序，不做低优先级的事 |
| **自适应控制** | 环境变化 → 自动调整策略 | API key 失效自动切换 fallback provider |

---

## 📂 项目结构

```
engineering-cybernetics-framework/
├── SKILL.md                           # 主体：Heres Agent 可加载的 Skill
│   ├── 核心理念 + 6 个 Pitfalls
│   ├── 四阶段进化路线（1-12 周）
│   ├── Cronjob Prompt 模板（每日/每周）
│   └── 监控指标体系
│
├── references/                        # 参考文档
│   ├── Engineering_Cybernetics_Summary.md   # 钱学森《工程控制论》核心思想
│   ├── Quick_Start.md                       # 5 分钟快速开始
│   ├── software-development.md              # 系统思维 × 软件开发基础模式
│   ├── software-development-application.md  # 实战模式：语言/编译器项目
│   ├── control-systems-fundamentals.md      # 数学基础：PID/状态空间/卡尔曼/LQR
│   ├── autonomous-software-iteration.md     # 实战案例：法律医疗平台 v0.1→v0.2
│   ├── case-study-upload-debug-20260531.md  # 实战案例：前端上传调试 40 分钟反思
│   └── debugging-methodology-lesson.md      # 调试方法论
│
├── scripts/
│   └── init_evolution.sh                    # 一键初始化目录结构
│
└── docs/
    └── （架构图等文档）
```

---

## 🚀 快速开始

### 前置条件

- Hermes Agent 已安装并配置
- 理解 Hermes 的 skill 机制

### 5 分钟安装

```bash
# 1. 克隆仓库
git clone git@github.com:GitHubName0/engineering-cybernetics-framework.git \
  ~/.hermes/skills/software-development/engineering-cybernetics/

# 2. 初始化监控目录
bash ~/.hermes/skills/software-development/engineering-cybernetics/scripts/init_evolution.sh

# 3. 加载 Skill（在 Hermes 对话中）
/skill engineering-cybernetics
```

### 配置定时检查

在 Hermes 对话中执行：

```
cronjob(
  action='create',
  schedule='0 8,20 * * *',
  name='工程控制论-每日性能检查',
  skills=['engineering-cybernetics'],
  prompt='执行 SKILL.md 中的每日性能检查5步骤'
)
```

---

## 📊 四阶段进化路线

| 阶段 | 周期 | 目标 | 关键产出 |
|------|------|------|---------|
| **一：基础建设** | 1-2 周 | 建立可工作的监控闭环 | 目录结构、cronjob、每日数据 |
| **二：优化提升** | 3-4 周 | 基于数据优化资源分配 | 技能频率分析、Provider 配置、fallback |
| **三：自适应进化** | 5-8 周 | 环境感知和自动调整 | 自动切换 Provider、自适应参数 |
| **四：系统集成** | 9-12 周 | 完整的自监控自优化系统 | 模块协同优化、长期规划 |

---

## ⚠️ 6 个 Pitfalls

基于实际执行中踩过的坑：

| # | Pitfall | 症状 | 解决 |
|---|---------|------|------|
| 1 | 抽象目标 ≠ 可执行任务 | progress.md 写「建立监控体系」，没人知道跑什么命令 | 每个目标对应具体工具调用 |
| 2 | Cronjob 调度 ≠ 实际产出 | cronjob 每天运行但 data/ 和 logs/ 为空 | prompt 必须自包含完整步骤 |
| 3 | 单点故障导致全面停滞 | 一个 API key 失效 → 23 天没有进展 | 配置 fallback + 告警触发恢复动作 |
| 4 | 缺乏最小进度保证 | 每次都「待测量」「待评估」 | 每次检查必须产出 ≥1 个具体数据点 |
| 5 | 进度文件只增不改 | progress.md 越来越长但指标不变 | 每次更新必须改变 ≥1 个指标状态 |
| 6 | 在错误的层找问题 | 前端 bug 在后端/代理层排查 30 分钟 | 先看后端日志有无请求，无请求 = 问题在前端 |

---

## 🔄 开发实践模式

### 系统思维：模块协同

```
改 Lexer → 可能影响 Parser（token 类型变了）
改 Parser → 可能影响 Interpreter（AST 节点变了）
改 VM Compiler → 可能影响 VM（指令集变了）

→ 每次改动后运行全量测试，不只当前模块
```

### 反馈控制：测试即反馈

```
编码 → 运行测试 → 观察结果 → 修正 → 再编码
┌─ 失败 = 负反馈 → 立即修复
└─ 通过 = 正反馈 → 记录指标，继续
```

### 最优控制：价值/努力矩阵

```
P1 高性价比: REPL (价值中/努力低)、错误信息 (价值中/努力低)
P2 高价值:   字节码 VM (价值高/努力高)、模块系统 (价值高/努力中)
P3 低优先:   LSP (价值中/努力高)、自举 (价值高/努力极高)
```

### 自适应控制：修根因不修症状

```
NOT: 「先跳过这个测试，以后再修」→ 技术债务累积
NOT: 「用 workaround 绕过」→ 下次遇到同样的问题
YES: 从根本上修复，每轮验证无回归
```

---

## 📈 监控指标

| 指标 | 采集方式 | 记录位置 |
|------|---------|---------|
| 会话数 | `session_search` count | `evolution/data/*.json` |
| 错误率 | `session_search(error)` / total | `evolution/data/*.json` |
| 用户纠正 | `session_search(纠正 OR 不要 OR 改成)` | `evolution/memory/` |
| 技能使用 | skill 加载记录 | `evolution/data/*.json` |
| 系统健康 | `hermes status` | `evolution/data/*.json` |

---

## 🧪 实战案例

### 案例 1：法律医疗平台自主迭代（v0.1 → v0.2）

使用价值/努力矩阵排序 15 个待开发功能，分 5 轮迭代完成：
- 文档批量删除、审查报告 PDF 导出、系统设置、i18n、CSV 导出
- 每轮 3-5 个功能，先修复 bug 再加功能
- 详见 `references/autonomous-software-iteration.md`

### 案例 2：前端上传调试（40 分钟 → 5 分钟）

一个「上传没反应」的 bug 排查了 40 分钟，因为违反了「先分层再定位」原则：
- 0-30 分钟：错误地在代理层、缓存层、进度条层排查
- 30-40 分钟：终于检查前端代码，3 个问题一次性定位修复
- 详见 `references/case-study-upload-debug-20260531.md`

---

## 📐 数学基础

框架的可选数学背景参考 `references/control-systems-fundamentals.md`：

- **PID 控制** — AI 响应速率的动态调节
- **状态空间模型** — 多变量系统（多 Provider、多 Tool）的统一建模
- **卡尔曼滤波** — 噪声环境（不稳定 API）下的最优估计
- **LQR 最优控制** — 有限资源下的最优资源分配

---

## 📄 License

MIT License

---

## 🔗 相关资源

- [Hermes Agent](https://github.com/NousResearch/hermes-agent) — 本框架的运行平台
- [钱学森《工程控制论》](https://zh.wikipedia.org/wiki/工程控制论) — 理论基础
- [Hermes Skill 系统文档](https://hermes-agent.nousresearch.com/docs) — Skill 开发指南
