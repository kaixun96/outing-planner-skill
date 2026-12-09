# 团建仙人（outing-planner）Agent Skill

端到端规划团队建设、半日/多日出游、转机行程与团队投票的通用 Agent Skill（兼容 GitHub Copilot CLI、Claude Code、Codex 等支持 `SKILL.md` 的 AI Agent）。

## 核心能力
- **先收硬约束再规划**：锁定时间、天气/日落、起终点、容量门槛、预算口径与场景排除项
- **双源放量实查**：高德 POI 坐标 + 大众点评已登录浏览器防风控读取团购价与中差评避坑
- **单文件交互地图 HTML**：高德 GCJ-02 精确转 WGS84 + Leaflet/OSM 地图 + 实时预算测算器 + 多版本路径隔离发布
- **一键建多选投票**：Microsoft Forms REST API 防重复记名投票（可选）
- **严守边界**：未经确认不订票、不付款、不代发消息、不绕过验证码

## 安装方法

将 `outing-planner/SKILL.md` 放到你的 Agent Skills 目录即可：

- **Copilot CLI**：`~/.copilot/skills/outing-planner/SKILL.md`
- **Claude Code**：`~/.claude/skills/outing-planner/SKILL.md`

一行下载（PowerShell / macOS / Linux）：
```bash
mkdir -p ~/.copilot/skills/outing-planner
curl -fsSL https://raw.githubusercontent.com/kaixun96/outing-planner-skill/main/outing-planner/SKILL.md -o ~/.copilot/skills/outing-planner/SKILL.md
```