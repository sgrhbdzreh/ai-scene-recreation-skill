---
name: ai-scene-recreation
description: 用 AI Agent（Codex、Antigravity 等）+ Blender MCP + UE5 复刻游戏/原画场景的工作流：Blender 官方 MCP 环境搭建、多视角参考图、场景分析文档、关键物件三视图拆解、分轮迭代对照原图微调、Cycles/UE5 渲染。当用户要复刻场景原画、用 AI 建模搭场景、连接 Blender MCP、Blender 场景生成与渲染、UE5 场景渲染优化时使用。
---

# AI 场景复刻（Agent + Blender MCP + UE5）

来源：抖音「多加点醋」《codex 6.3 Astra 影之刃零游戏场景复刻教程》第 3 集（2026-12-25，复刻《影之刃零》悬香大殿）+ 抖音「🥥」《WorkBuddy连接blender渲染教程》（2026-12-25，Blender 官方 MCP 连接步骤，原客户端替换为通用 Agent/Antigravity）。核心结论：效果不靠额外 skill，靠参考图和分析文档的准备质量；连接靠 Blender 官方 Lab 的 MCP 扩展 + 客户端仓库。

## 工具链分工

- **Agent（Codex 极高档位、Antigravity 等）**：理解参考资料、自主建模搭建，全程不使用模型生成工具、不使用现成资产。
- **Blender MCP**：Agent 接入 Blender 执行建模。原理：自然语言提需求 → Agent 生成建模指令/代码 → MCP 客户端按 JSON-RPC 打包 → 经网络套接字送入 Blender 的 MCP 插件 → 插件调用 bpy 接口执行 → 结果与截图回传 Agent 验收。
- **UE5 / Cycles**：UE5 导入后做光影氛围优化与最终渲染；只出图时也可直接用 Blender Cycles 渲染 + 降噪。

## 环境搭建：连接 Blender MCP（开工前先做）

参考环境：Blender 5.2.0 LTS。先确认 MCP 服务在运行，再配置客户端；连接成功以「能列出 Blender 工具」为准，不要只看配置保存成功。

### 1. Blender 安装 MCP 扩展服务器

1. Blender「编辑 → 偏好设置」（Ctrl+,），勾选允许联机访问。
2. 左侧「获取扩展」→ 右上角「存储库」下拉 →「+」→「添加远程存储库」，填入 `https://lab.blender.org`。
3. 在该 Lab 仓库中搜索并安装 MCP 扩展（作者 Blender Lab，版本 1.0.3，面向 LLM 交互的 MCP 服务器插件）。

### 2. Blender 启动 MCP 服务

1. 偏好设置左侧「插件」，勾选启用「MCP」。
2. 展开设置：Host = `localhost`；Port = `9876`；勾选 Auto Start；Auto Start Delay = 1 s；Timer Interval = 250 ms；Timer Interval Idle = 1 s；Idle Delay = 5 s。
3. 确认底部显示 Server is running（按钮变为 Stop MCP Server）。

### 3. Agent 侧配置 MCP 连接器

1. 先让 Agent 安装 Python 的 uv 工具：写入系统环境变量、终端可直接调用，用 `uv --version` 验证；已安装则跳过。
2. 让 Agent 拉取 Blender 官方 Lab 的 MCP 客户端仓库并完成配置：`https://projects.blender.org/lab/blender_mcp.git`。项目要求 Python >= 3.10；系统 Python 过旧时用 Agent 自带的新版 Python 执行 `uv sync`（会在 `blender_mcp/mcp` 下生成 `.venv` 并装依赖），再用 `uv --directory <路径>/blender_mcp/mcp run blender-mcp --help` 验证可启动。无需预先安装 git。
3. 把配置写入 Agent 的 MCP 配置（Antigravity 等客户端的 MCP 配置入口），结构为 `{"mcpServers": {"blender": {...}}}`，核心段：

```json
"blender": {
  "command": "uv",
  "args": ["--directory", "<本机路径>/blender_mcp/mcp", "run", "blender-mcp"]
}
```

路径换成本机绝对路径；Windows 路径的反斜杠在 JSON 里转义为双反斜杠。保存后在客户端里启用/信任该服务器。
4. 回到对话发送验证请求：让 Agent 列出 Blender 可用的工具方法。返回工具列表（参考案例共 26 个工具，含 execute_blender_code 等）即代表连接成功。

### 4. 搭建与渲染的触发方式

- 在 Agent 对话中给参考图 + 需求描述下达建模/渲染任务，由其调用 MCP 工具在 Blender 中执行；场景保存为 .blend 文件。
- 只出图：Cycles 渲染 + 开启降噪（OpenImageDenoise，RGB+Albedo+Normal），可让 Agent 另生成渲染脚本（如 garden_render.py）；提速靠降低采样数、改用 GPU。
- 要氛围与成片质感：按下面五轮流程导入 UE5 做光影优化。

## 工作流（五轮推进）

### 第 1 轮：多视角参考图 + 场景分析文档

不要只丢一张原画给 Agent。先准备：

1. 选定一张目标场景原画。
2. 让 AI 基于原画生成 3 张不同视角的场景图：主视图、俯视图/结构图、广角图。
3. 生成一份详细的场景分析文档（Word/Markdown 均可），写清：空间结构、物件清单、材质、光影拆解。
4. 文档里区分**硬表面**（建筑结构、梁柱、灯笼等，还原较好）与**软表面**（布幔、垂挂物等，短板，需单独优化），提前设定预期。

### 第 2 轮：关键物件拆解

- 把关键物件单独拆出来，逐个生成白底三视图式的物件参考（如灯笼、香炉、神龛构件）。
- 逐个建模再组装，避免整场景一次性生成时物件糊成一团。

### 第 3 轮：Agent 搭建 + UE5 渲染

- 把多视角参考图 + 分析文档 + 物件三视图一起交给 Agent，接入 Blender MCP 自主建模搭建。
- 导入 UE5 做光影、氛围优化与渲染。

### 第 4–5 轮：对照原图迭代微调

- 每轮把成片与原图对照，列出差异（完整度、光影氛围等），只提微调要求，不推倒重来。
- 顺序：先补场景完整度，再修光影氛围收尾；软表面单独安排优化轮次。
- 主动做内容缩减是可接受的取舍，先保证整体构图与氛围接近原画。

## 成本与注意事项

- 极高档位 + 多轮迭代额度消耗大：参考案例约消耗 Plus 一周额度。开工前预留额度，并告知用户预估消耗。
- 广角图等参考图可用同一 Agent 生成，不需要额外接 skill。
- 模型能力差异明显：参考案例中作者称 DeepSeek 目前做不到同等效果，选 Agent 时优先用最强档位。
- 每轮产出后先给用户看对照结果，再进入下一轮，避免额度浪费在错误方向上。
