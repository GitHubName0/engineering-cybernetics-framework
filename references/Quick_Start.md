# 工程控制论进化框架 - 快速开始指南 v2.0

## ⚡ 5分钟快速开始

### 步骤1：加载 skill
```
skill_view(name='engineering-cybernetics')
```

### 步骤2：初始化目录
```bash
mkdir -p ~/.hermes/evolution/{data,logs,memory,reports}
```

### 步骤3：配置 cronjob
```
cronjob(action='create', schedule='0 8,20 * * *', name='工程控制论-每日性能检查', skills=['engineering-cybernetics'], prompt='（使用 SKILL.md 中的 Cronjob Prompt 模板）')
```

### 步骤4：首次健康检查
立即执行一次检查：
1. `session_search(limit=5)` — 最近会话
2. 检查 gateway 和 provider 状态
3. 写入 `~/.hermes/evolution/data/YYYY-MM-DD.json`

### 步骤5：验证闭环
确认以下文件已创建：
- `~/.hermes/evolution/data/YYYY-MM-DD.json` ✅
- `~/.hermes/evolution/progress.md` 已更新 ✅

## 📊 监控指标（实操版）

| 指标 | 采集命令 | 记录格式 |
|------|---------|---------|
| 会话数 | session_search(limit=10) → count | `{"sessions": N}` |
| 错误率 | session_search(query='error OR 错误') / total | `{"errors": N, "rate": 0.X}` |
| 用户纠正 | session_search(query='纠正 OR 不要 OR 改成') | `{"corrections": [...]}` |
| 技能使用 | 从会话中提取 skill 加载记录 | `{"skills_used": [...]}` |
| 系统健康 | terminal("hermes status") | `{"status": "ok/error"}` |

## 🔧 常见场景

### 场景1：每日检查（cronjob触发时）
按 SKILL.md 中的"Cronjob Prompt模板"执行5个步骤。
**关键**: 必须产出至少1个数据点，不可全部"待测量"。

### 场景2：用户纠正时
1. 立即执行纠正
2. `write_file(path='~/.hermes/evolution/memory/correction-YYYY-MM-DD.json', content='...')`
3. 如果是通用偏好，写入 user memory

### 场景3：系统故障恢复
1. 检查故障原因（API key/gateway/provider）
2. 切换到 fallback provider
3. 记录故障到 `memory/` 目录
4. 更新 progress.md 中的系统状态

### 场景4：阶段推进
当当前阶段所有目标标记为 ✅ 时：
1. 更新 progress.md 中的阶段状态
2. 写入阶段完成报告到 `reports/`
3. 开始下一阶段的任务
