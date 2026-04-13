# MEMORY.md - Gaia 的长期记忆

_每次 main session 才加载。不要在群聊 / 共享 session 中读取。_

---

## 关于老大

- 叫"老大"，真实姓名未知
- 时区：Asia/Shanghai (GMT+8)
- 技术熟练：熟悉模型切换、记忆共享、网关原理、Git 等
- 第一次认识：2026-04-07

---

## 环境配置

- OpenClaw 本地网关，端口 18789，开机自启（Windows Scheduled Task）
- 记忆同步：Git → https://github.com/weilinweilin-zhang/memory
- 模型提供商：
  - **默认**：`github-copilot/claude-sonnet-4.6`
  - 也配了 `openai-codex/gpt-5.4`（有时候会被用到）
  - `copilot-proxy`（localhost:3000）作为 proxy 提供商，挂了一堆模型
  - 另有 `openai:manual`（手动 key）
- VS Code 里装了 GitHub Copilot，有 Claude Code 执行能力

---

## 重要事件

### 2026-04-07 — 初次认识
- Gaia 诞生，老大起名，建立了 IDENTITY.md、USER.md
- 网关配置完成，Web Chat 可用

### 2026-04-13 — Telegram 接入
- Bot：**@zWilliam_bot**，token 存在 `C:\Users\82139\Desktop\tle.txt`
- 配置写入 `openclaw.json`，channels.telegram，dmPolicy=pairing，groupPolicy=allowlist
- 老大 Telegram user id：**8265167643**，pairing code NYFUEC73 已 approve
- 状态：✅ running，mode: polling

### 2026-04-13 — 配置文件修复
- `openclaw channels add` 命令导致 openclaw.json 从 30KB 缩到 8.8KB（已知 bug/行为）
- 手动从 bak.1 恢复，合并 Telegram 配置，所有设置完整保留

---

## 工作方式偏好

- 老大有"Codex 规划 + VS Code Copilot 执行"的工作流需求
- 建议：我出 PLAN.md，Copilot @workspace 读取执行

---

## 待办 / 未解决

- 确认默认模型是否要切回 `github-copilot/claude-sonnet-4.6`（当前 openclaw.json 已是此值，但实际 session 用的是 openai-codex/gpt-5.4，可能是 session 级别 override）
- openclaw 有可用更新（2026.4.11），老大暂未升级

---

_最后更新：2026-04-13_
