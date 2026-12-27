# ai-scene-recreation

用 AI Agent（Codex、Antigravity 等）+ Blender MCP + UE5 复刻游戏 / 原画场景的工作流，含 Blender 官方 MCP 环境搭建步骤。

## 核心思路

效果不靠额外 Skill，靠参考图和分析文档的准备质量；连接靠 Blender 官方 Lab 的 MCP 扩展 + 客户端仓库：

0. **环境搭建**：Blender 添加远程存储库 `https://lab.blender.org` 安装 MCP 扩展，启用服务（localhost:9876）；Agent 侧装 uv、拉取官方客户端仓库 `https://projects.blender.org/lab/blender_mcp.git`，写入 mcpServers 配置并启用，以「能列出 Blender 工具」验证连接成功。完整步骤见 SKILL.md。
1. **多视角参考图 + 场景分析文档**：基于目标原画生成主视图、俯视图 / 结构图、广角图，并写清空间结构、物件清单、材质与光影拆解，区分硬表面（建筑结构、梁柱等）与软表面（布幔、垂挂物等）。
2. **关键物件拆解**：关键物件单独生成白底三视图，逐个建模再组装，避免整场景一次性生成时物件糊成一团。
3. **Agent 搭建 + 渲染**：把参考图、分析文档、物件三视图一起交给 Agent，接入 Blender MCP 自主建模；只出图用 Cycles + 降噪，要氛围导入 UE5 做光影优化。
4. **五轮迭代微调**：每轮对照原图列差异、只提微调要求；先补场景完整度，再修光影氛围，软表面单独优化。

## 什么时候用

复刻场景原画、用 AI 建模搭场景、连接 Blender MCP、Blender 场景生成与渲染、UE5 场景渲染优化时。

## 成本与注意

- 极高档位 Agent + 多轮迭代额度消耗大，参考案例约消耗 Plus 一周额度，开工前预留额度。
- 每轮产出先对照原图确认，再进入下一轮，避免额度浪费在错误方向上。
- 模型能力差异明显，选 Agent 时优先用最强档位。

来源与完整工作流见 [SKILL.md](SKILL.md)。
