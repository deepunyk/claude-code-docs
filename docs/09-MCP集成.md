[English](09-MCP-Integration.md)

# 09 MCP 集成

## 1️⃣ MCP 是什么，为什么它很重要

![MCP协议USB类比](../imgs/09-mcp-usb-analogy.png)


要理解 MCP，先回顾一个行业痛点。

2024 年之前，每个 AI Agent 接入外部服务的方式都是**各写各的**。你要让 Agent 调用 Jira？写一套 Jira 适配代码。要调用 Slack？再写一套。要调用数据库？又一套。每个 Agent 框架都在重复造轮子，每个外部服务都要为不同的 Agent 提供不同的对接方式。这就像互联网早期，每个网站都要为不同的浏览器写不同的页面。

**Model Context Protocol，简称 MCP，是 Anthropic 在 2024 年底提出的标准化工具调用协议。** 它的核心理念很简单：定义一套通用的接口规范，让任何 AI Agent 都能调用任何实现了 MCP 协议的外部服务。只要服务端按 MCP 标准暴露功能，客户端按 MCP 标准调用，两边就能无缝配合。

这和 USB 的思路一致。在 USB 之前，每个外设都有自己的接口标准。USB 统一了接口，任何设备都可以即插即用。MCP 要做的就是 AI Agent 生态的 USB。

3 月源码快照中的 MCP 子系统位于 `src/services/mcp/` 目录，包含 **24 个文件、12,000+ 行代码**。这些数量属于历史记录，因为当前实现并未公开。

## 2️⃣ 三种 MCP 安装作用域

当前 Claude Code 公开文档描述了三种 CLI 安装作用域。管理策略、插件和 claude.ai 连接器是额外的配置来源，不应算作 CLI 作用域。

| 作用域 | 配置位置 | 典型使用场景 | 优先级 |
|--------|---------|-------------|--------|
| **local** | `~/.claude.json` 中当前项目的配置 | 仅当前项目使用的私有工具 | 项目专用 |
| **user** | `~/.claude.json` | 跨项目可用的个人工具 | 用户级 |
| **project** | `.mcp.json`，checkin 到 git | 团队共享的项目工具 | 可共享 |

这三种作用域分别覆盖项目私有工具、个人工具和可共享的团队工具。管理策略和其他集成可以增加配置来源，但不应计入 CLI 安装作用域。

## 3️⃣ 四种传输类型，CLI 支持三种添加方式

MCP 定义了标准接口，传输类型决定 Agent 如何与 Server 通信。当前公开文档覆盖四种传输类型。CLI 的 `--transport` 选项接受 stdio、SSE 和 HTTP，WebSocket 通过 JSON 或 `claude mcp add-json` 配置。

| 协议 | 技术原理 | 适用场景 |
|------|---------|---------|
| **stdio** | 通过标准输入输出通信，Agent 启动 Server 进程，通过 stdin/stdout 交换 JSON 消息 | 本地工具，最简单最可靠 |
| **sse** | Server-Sent Events，基于 HTTP 的单向流式推送，Agent 发 HTTP 请求，Server 通过 SSE 流推送结果 | 远程工具，支持实时推送 |
| **http** | Streamable HTTP 请求和响应 | 远程 API 服务 |
| **ws** | WebSocket 双向通信，通过 JSON 配置 | 需要双向实时通信的 Server |

**stdio 是最常用的协议**，因为许多 MCP Server 都是本地运行的小程序。SSE 仍为兼容性保留，Streamable HTTP 和 WebSocket 则覆盖远程服务。

**每种协议都需要独立的连接管理、重试逻辑和错误处理代码。** 这是 MCP 模块代码量大的主要原因之一。一个 stdio 连接断了，可能是进程崩溃了，需要重启。一个 HTTP 连接失败了，可能是网络问题，需要退避重试。一个 WebSocket 连接断了，可能需要重新握手认证。每种协议的异常模式完全不同，都需要专门处理。

## 4️⃣ OAuth 认证：让 MCP 连接企业级服务

很多有价值的外部服务需要认证才能访问。MCP 内置了完整的 OAuth 2.0 支持，让 Agent 可以安全地调用受保护的 API。

配置示例：

```json
{
  "mcpServers": {
    "my-server": {
      "type": "http",
      "url": "https://api.example.com/mcp",
      "oauth": {
        "clientId": "your-client-id",
        "callbackPort": 8080,
        "authServerMetadataUrl": "https://auth.example.com/.well-known"
      }
    }
  }
}
```

OAuth 流程在 MCP 中的运作方式：

1. Agent 尝试调用 MCP Server
2. Server 返回 401 未认证
3. Agent 自动启动 OAuth 授权流程，打开浏览器让用户授权
4. 用户授权后，Agent 获取 access token
5. 后续调用自动携带 token
6. Token 过期时自动刷新

3 月源码快照还提到 XAA，即 Cross-App Access。当前公开的 MCP 配置文档没有这项说明，因此应将其视为未经验证的快照内容，而不是当前 Claude Code 功能。

## 5️⃣ 权限管理：MCP 工具也受安全管控

MCP 工具接入后，并非可以随意调用。它们和 Claude Code 的内置工具一样，受到权限系统的完整管控。

`channelPermissions.ts` 对每个 MCP Server 的每个工具做**独立的权限控制**。这意味着：

- 你可以让某个 MCP Server 的读取工具自动放行，但写入工具需要人工确认
- 你可以完全禁止某个 MCP Server 的特定工具
- 企业管理员可以统一设定 MCP 工具的权限策略，开发者无法绕过

这种设计确保了一个关键的安全属性：**第三方 MCP Server 不会因为被 Agent 接入而自动获得对你系统的完全访问权限**。即使一个 MCP Server 的代码有安全漏洞，权限系统也能限制它的影响范围。

## 6️⃣ 为什么 MCP 模块有 12,000 行代码

![12000行代码分布](../imgs/09-mcp-12000-lines.png)


12,000 行代码做一个协议集成，这个规模在任何标准下都不小。分析其复杂度来源：

**第一，四种已公开传输类型的支持。** 每种传输都有自己的连接建立、消息序列化、错误恢复、超时处理代码。历史快照中仅传输层就可能占了 3,000-4,000 行。

**第二，OAuth 流程的完整实现。** OAuth 2.0 本身就是一个复杂的协议，涉及授权码流程、token 刷新、PKCE 安全扩展、错误处理。XAA 的历史快照提及未经验证，因此认证模块可能仅凭 OAuth 和相关处理就占了 2,000-3,000 行。

**第三，三种安装作用域的合并逻辑。** 不同层级的配置需要合并、覆盖、冲突解决。每种作用域有不同的加载方式和存储位置。历史快照中配置管理可能占了 1,500-2,000 行。

**第四，大量的防御性代码。** MCP Server 是第三方代码，它可能返回格式错误的数据、超时、崩溃、返回超大响应。Claude Code 需要对所有这些异常情况做处理，确保一个有问题的 MCP Server 不会拖垮整个 Agent。

**第五，工具发现和动态注册。** MCP Server 可以在运行时动态注册和注销工具，Agent 需要实时感知这些变化并更新自己的工具列表。

值得注意的是，这种代码量膨胀在一定程度上是 **AI 辅助编码的典型特征**。面对一个复杂协议，AI 倾向于用大量代码做覆盖式实现，对每种可能的异常都单独处理。如果由一个对 MCP 协议理解很深的工程师来写，可能会用更精炼的抽象来减少代码量。但另一方面，这种"覆盖式"的写法也意味着更好的健壮性和更少的未处理边界情况。

## 7️⃣ MCP 生态的现状与未来

截至 2026 年初，MCP 生态已经初具规模。主要的 MCP Server 包括：

- **GitHub MCP Server**：直接操作 GitHub 仓库、PR、Issues
- **Slack MCP Server**：读写 Slack 消息和频道
- **PostgreSQL MCP Server**：查询和管理数据库
- **Playwright MCP Server**：浏览器自动化测试
- **文件系统 MCP Server**：受控的文件系统访问

MCP 的行业影响正在扩大。除了 Claude Code，VS Code 的 GitHub Copilot 也开始支持 MCP，Cursor、Windsurf 等 AI 编码工具也在跟进。**MCP 正在成为 AI Agent 工具调用的事实标准。**

但 MCP 也面临挑战。协议本身还在快速演进中，版本兼容性是个问题。多种传输类型反映了不同运行环境的需求。此外，MCP Server 的质量参差不齐，缺乏统一的安全审计标准。

对于开发者来说，现在投入精力学习和使用 MCP 是值得的。**它代表了 AI 工具生态的发展方向：标准化、可组合、安全可控。**

下一篇：[10-未来功能蓝图](10-未来功能蓝图.md)
