---
url: /AIGC/AI应用开发/05.OpenClaw/0_OpenClaw是什么.md
---

# OpenClaw 是什么？

> OpenClaw 是一款**可自托管的 AI 网关**：把你日常使用的聊天软件连接到具备工具调用能力的 AI Agent，让你的 AI 助手常驻在自己的电脑或服务器上，随时通过消息应用指挥它干活。
>
> 官方口号：*The AI that really does things. Any OS. Any Platform. The lobster way. 🦞*

## 一、一句话理解

官方文档给出的定义是：

> OpenClaw is a self-hosted gateway that connects your favorite chat apps — Discord, Google Chat, iMessage, Matrix, Microsoft Teams, Signal, Slack, Telegram, WhatsApp, Zalo, and more via channel plugins — to AI coding agents.

拆开来看有三个关键词：

* **自托管（Self-hosted）**：程序跑在你自己的机器或服务器上，数据、会话、API Key 都由自己掌控，不依赖某个托管服务。
* **多渠道网关（Gateway）**：一个常驻进程同时接入 Discord、Telegram、WhatsApp、Slack、Signal、iMessage、飞书 / 飞书 Lark、Google Chat、Microsoft Teams 等聊天工具，也可以通过插件扩展更多渠道。
* **Agent 原生**：连接的不是只会聊天的模型，而是能读写文件、执行命令、操作浏览器、调用工具的 AI Agent，具备会话、记忆与多 Agent 路由能力。

因此，OpenClaw 更像是「把 AI 助手装进你已有的聊天软件，并让它真正能在你的电脑上执行任务」，而不是又一个只能打开网页对话的 ChatBot。

## 二、核心能力

| 能力 | 说明 |
| --- | --- |
| 多渠道接入 | 一个 Gateway 进程同时服务多个聊天渠道，手机、电脑随处发消息指挥 Agent |
| 工具调用 | 读写文件、执行 Shell 命令、浏览器自动化、收发图片/音频/文档，可配合沙箱隔离 |
| 多 Agent 路由 | 按 Agent、工作区、发送者隔离会话，支持多个专家 Agent 并行与委派 |
| 记忆与会话 | 持久化记忆、会话管理/搜索/裁剪、上下文压缩与分支 |
| 多模型支持 | 通过 `provider/model` 指定模型，支持 OpenAI、Anthropic、DeepSeek、通义千问、Ollama 本地模型等数十家提供商，并支持故障转移 |
| Skills 与插件 | 按需加载可复用技能（Bundled / Managed / Workspace），社区市场 ClawHub 提供丰富技能，也可基于插件 SDK 自写渠道/模型/工具插件 |
| 自动化 | cron 定时任务、hooks、webhooks，把定时执行结果直接推送到聊天窗口 |
| Web 控制面板 | 浏览器仪表盘管理聊天、配置、会话与节点，默认地址 `http://127.0.0.1:18789/` |
| 移动节点 | 配对 iOS/Android 设备，让 Agent 调用摄像头、录屏、定位和语音能力 |

## 三、工作原理

OpenClaw 的架构围绕**一个 Gateway 进程**展开：

```text
聊天应用 / 渠道插件       CLI / macOS 应用 / Web Control UI / 自动化
        │                                  │
        └────────────── WebSocket ──────────┘
                           │
                      Gateway（127.0.0.1:18789）
                     会话 · 路由 · 渠道连接 · 设备配对
                           │
                   OpenClaw Agent 运行时
                  工具调用 · 记忆 · 模型切换
                           │
                     LLM 提供商 / 本地模型
```

* **Gateway**：每台主机运行一个常驻进程，是渠道连接、模型连接、会话和路由的唯一事实来源；默认通过 WebSocket 监听 `ws://127.0.0.1:18789`，同时在该端口提供 Control UI 与托管组件。
* **Clients**：CLI、macOS 应用、Web Control UI 和自动化任务，通过 WebSocket 连接 Gateway。
* **Nodes**：macOS / iOS / Android 等设备以 `role: node` 接入，提供摄像头、录屏、定位等本机能力。
* **安全与配对**：客户端与节点连接时携带设备身份，新设备需要配对批准并获得设备令牌；远程访问推荐使用 Tailscale/VPN 或 SSH 隧道，不建议把无认证的 Gateway 暴露到公网。
* **配置文件**：默认位于 `~/.openclaw/openclaw.json`。未做额外配置时，私聊共享 Agent 主会话、群聊各自独立；可通过 `allowFrom`、`requireMention` 等限制谁能指挥 Agent。

## 四、和 ChatGPT 这类对话 AI 有什么区别？

| 对比项 | 网页对话式 AI | OpenClaw |
| --- | --- | --- |
| 运行位置 | 厂商云端 | 自己的电脑或服务器 |
| 交互入口 | 固定网页/App | 微信之外的各类聊天软件、Web UI、CLI、移动端 |
| 能力边界 | 主要生成文本、建议 | 能操作本机文件、命令、浏览器，执行真实任务 |
| 数据与模型 | 由平台决定 | 自持数据，可自由切换云端或本地模型 |

简单说：**ChatGPT 负责「给建议」，OpenClaw 负责「把事做完」**。

## 五、名字的由来与开源背景

OpenClaw 由奥地利开发者 Peter Steinberger 发起，最初是 2025 年 11 月的一个周末项目「WhatsApp Relay」，随后演变为 **Clawdbot**（"Claude" + "Claw" 的谐音）。因商标原因，项目先后更名为 **Moltbot**（取龙虾蜕壳成长之意，吉祥物「太空龙虾 Molty」也诞生于此），最终于 2026 年 1 月定名 **OpenClaw**：

* **Open**：开源、开放、社区驱动；
* **Claw**：延续龙虾吉祥物的传统。

项目采用 **MIT 协议**开源，现由非营利组织 **OpenClaw Foundation** 托管，承诺保持开源独立、不做付费墙、默认无遥测。

## 六、适合谁使用？

适合希望「随时随地用消息指挥 AI，同时保留数据控制权」的开发者、极客与团队，典型场景包括：

* 在手机上通过 Telegram / 飞书给家里的电脑派活，跑脚本、查资料、整理文件；
* 让 AI 定时抓取信息、生成报告并推送到群聊；
* 把多个模型与多个专家 Agent 组合起来，完成编码、运维、资料整理等自动化流程。

由于 Agent 具备系统级操作权限，部署时建议遵循最小权限原则：限制可访问的白名单、谨慎安装第三方技能、及时更新版本，并参考官方文档的安全加固建议。

## 七、开始使用

本专栏已提供配套实操文档，按顺序阅读即可：

1. [OpenClaw 安装【Windows版】](/aigc/development/open-claw/install-windows)
2. [OpenClaw 安装【Mac版】](/aigc/development/open-claw/install-mac)
3. [OpenClaw 接入飞书](/aigc/development/open-claw/feishu)
4. [OpenClaw 配置修改](/aigc/development/open-claw/config)

官方资源：

* 官网：https://openclaw.ai
* 官方文档：https://docs.openclaw.ai
* GitHub 仓库：https://github.com/openclaw/openclaw
