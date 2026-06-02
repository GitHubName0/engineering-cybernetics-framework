# 前端上传调试案例（2026-05-31）

## 背景
法律/医疗文档分析平台，FastAPI 后端 + React/Ant Design 前端。
用户报告：点击"下一步"按钮后页面一直转圈，无响应。

## 时间线（40分钟）

### 0-10分钟：错误方向 — 代理层
- 用户说"上传没反应"
- 我检查后端日志，发现 422 错误
- **错误假设**：代理服务器不支持 multipart 上传
- **行动**：重写代理服务器（3次）
- **结果**：422 消失，但用户说"还是转圈"

### 10-20分钟：错误方向 — 缓存
- 用户说"页面没变化"
- **错误假设**：浏览器缓存了旧代码
- **行动**：让用户 Ctrl+Shift+R 强制刷新
- **结果**：刷新后还是不工作

### 20-30分钟：错误方向 — 进度条
- 用户说"一直转圈"
- **错误假设**：审查时间太长，需要进度条
- **行动**：添加进度条组件
- **结果**：进度条显示了，但审查不开始

### 30-40分钟：正确方向 — 前端事件绑定
- 用户明确说"点击上传没有反应，我是用浏览器开发者工具看的，Console没有错误"
- **正确行动**：检查前端代码
- **发现**：Form 的 `onFinish` 拦截了 Button 的 `onClick`
- **修复**：删除 Form 的 `onFinish`，Button 用 `onClick` + `htmlType="button"`
- **结果**：按钮点击触发了，但 API 调用挂起
- **再次发现**：axios + FormData 静默挂起
- **修复**：改用 `fetch()` 直接发请求
- **最终结果**：上传成功

## 根因分析

### 问题1：Form 拦截 Button 点击
Ant Design 的 Form 组件会拦截内部 Button 的点击事件。
即使没有 `onFinish`，Button 默认 `htmlType="submit"` 也会触发 Form 提交。

**修复三条件**：
1. Form 没有 `onFinish`
2. Button 有 `htmlType="button"`
3. Button 用 `onClick` 调用处理函数

### 问题2：Upload 不同步 Form
`beforeUpload={() => false}` 的 Upload 组件不会把文件同步到 Form 的值。
`getValueFromEvent` 和 `valuePropName="fileList"` 不可靠。

**修复**：用独立 `useState([])` 管理 fileList。

### 问题3：axios FormData 挂起
axios 带 interceptor 发送 FormData 时可能静默挂起，不报错也不发请求。

**修复**：用原生 `fetch()` 替代。

## 工程控制论反思

### 违反的原则
1. **先分层再定位**：没有先确认请求是否发出，就在代理层找问题
2. **不猜用数据**：假设是缓存/代理问题，没有收集证据
3. **修完立即验证**：让用户"刷新试试"，没有自己验证

### 应该做的
1. 检查后端日志有无 POST 请求（30秒）
2. 没有请求 → 问题在前端
3. 让用户打开浏览器 Console
4. 添加 console.log 到事件处理函数
5. 根据 console 输出定位问题

### 正确流程（5分钟）
```
用户报错 → 检查后端日志 → 没有请求 → 检查前端代码
→ 发现 Form/Upload 绑定问题 → 修复 → 验证 → 完成
```

## 产出
- Skill: `frontend-upload-debugging` — Ant Design Upload + Form 绑定问题排查
- Skill: `systematic-debugging` → `references/frontend-backend-request-not-sent.md` — 决策树
- Memory: 调试教训已记录
