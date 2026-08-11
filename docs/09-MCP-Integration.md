[中文](09-MCP集成.md)

# 09 MCP Integration

## 1️⃣ What Is MCP, and Why Does It Matter

To understand MCP, let's first revisit an industry pain point.

Before 2024, every AI Agent integrated with external services **in its own bespoke way**. Want your Agent to call Jira? Write a Jira adapter. Call Slack? Write another adapter. Connect to a database? Yet another one. Every Agent framework was reinventing the wheel, and every external service had to provide different integration paths for different Agents. It was like the early days of the internet, when every website had to build different pages for different browsers.

**Model Context Protocol, or MCP, is a standardized tool-calling protocol proposed by Anthropic in late 2024.** Its core idea is simple: define a universal interface specification so that any AI Agent can call any external service that implements the MCP protocol. As long as the server exposes functionality per the MCP standard and the client calls it per the MCP standard, the two sides work seamlessly together.

This follows the same logic as USB. Before USB, every peripheral had its own connector standard. USB unified the interface, making any device plug-and-play. MCP aims to be the USB of the AI Agent ecosystem.

The March source snapshot's MCP subsystem lived in `src/services/mcp/` and comprised **24 files and 12,000+ lines of code**. Treat those counts as historical, since the current implementation is not public.

## 2️⃣ Three MCP Installation Scopes

Current public Claude Code documentation describes three CLI installation scopes. Managed settings, plugins, and claude.ai connectors are additional configuration sources, not extra CLI scopes.

| Scope | Configuration Location | Typical Use Case | Priority |
|-------|----------------------|------------------|----------|
| **local** | `~/.claude.json`, under the current project | Private tools used only in the current project | Project-specific |
| **user** | `~/.claude.json` | Personal tools available across projects | User-wide |
| **project** | `.mcp.json`, checked into git | Team-shared project tools | Shareable |

These scopes cover private project tools, personal tools, and shareable team tools. Managed policies and other integrations can add further sources, but they should not be counted as CLI installation scopes.

## 3️⃣ Four Transport Types, Three CLI Add Transports

MCP defines the standard interface, while transport determines how the Agent communicates with a Server. Current public documentation covers four transport types. The `--transport` CLI option accepts stdio, SSE, and HTTP; WebSocket is configured with JSON or `claude mcp add-json`.

| Protocol | Technical Mechanism | Best For |
|----------|-------------------|----------|
| **stdio** | Communicates via standard input/output. Agent launches the Server process and exchanges JSON messages through stdin/stdout | Local tools — simplest and most reliable |
| **sse** | Server-Sent Events, HTTP-based unidirectional streaming. Agent sends HTTP requests, Server pushes results via SSE stream | Remote tools with real-time push support |
| **http** | Streamable HTTP request and response | Remote API services |
| **ws** | WebSocket bidirectional communication, configured through JSON | Servers requiring two-way real-time communication |

**stdio is the most commonly used protocol** because many MCP Servers are small local programs. SSE remains documented for compatibility, while streamable HTTP and WebSocket cover remote services.

**Each protocol requires independent connection management, retry logic, and error handling code.** This is one of the main reasons the MCP module is so large. A broken stdio connection might mean the process crashed and needs restarting. A failed HTTP connection might be a network issue requiring exponential backoff retries. A dropped WebSocket connection might need re-handshake authentication. Each protocol's failure modes are entirely different and require specialized handling.

## 4️⃣ OAuth Authentication: Connecting MCP to Enterprise Services

Many valuable external services require authentication. MCP includes full OAuth 2.0 support, allowing the Agent to securely call protected APIs.

Configuration example:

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

How the OAuth flow works within MCP:

1. Agent attempts to call the MCP Server
2. Server returns 401 Unauthorized
3. Agent automatically initiates the OAuth authorization flow, opening a browser for user consent
4. After user authorization, the Agent obtains an access token
5. Subsequent calls automatically include the token
6. Token is automatically refreshed upon expiry

The March source snapshot also mentioned XAA, or Cross-App Access. That claim is not part of the current public MCP configuration documentation, so it should be treated as unverified rather than as a current Claude Code feature.

## 5️⃣ Permission Management: MCP Tools Under Security Governance

Once MCP tools are connected, they cannot be called freely. They are subject to the same comprehensive permission system as Claude Code's built-in tools.

`channelPermissions.ts` provides **independent permission control** for each tool on each MCP Server. This means:

- You can auto-approve a certain MCP Server's read tools while requiring manual confirmation for write tools
- You can completely block specific tools from a certain MCP Server
- Enterprise administrators can set unified MCP tool permission policies that developers cannot bypass

This design ensures a critical security property: **a third-party MCP Server does not automatically gain full access to your system just because the Agent connects to it.** Even if an MCP Server's code has security vulnerabilities, the permission system limits its blast radius.

## 6️⃣ Why the MCP Module Has 12,000 Lines of Code

12,000 lines for a protocol integration is substantial by any standard. Here's where the complexity comes from:

**First, support for four documented transport types.** Each transport has its own connection establishment, message serialization, error recovery, and timeout handling code. The transport layer alone likely accounts for 3,000-4,000 lines in the historical snapshot.

**Second, complete OAuth flow implementation.** OAuth 2.0 is inherently complex, involving authorization code flows, token refresh, PKCE security extensions, and error handling. The historical XAA mention is unverified, so the auth module likely accounts for 2,000-3,000 lines based on OAuth and related handling alone.

**Third, merge logic for three installation scopes.** Different levels need merging, overriding, and conflict resolution. Each scope has different loading mechanisms and storage locations. Configuration management likely accounts for 1,500-2,000 lines in the historical snapshot.

**Fourth, extensive defensive code.** MCP Servers are third-party code. They might return malformed data, time out, crash, or return oversized responses. Claude Code must handle all these edge cases to ensure a buggy MCP Server doesn't bring down the entire Agent.

**Fifth, tool discovery and dynamic registration.** MCP Servers can dynamically register and unregister tools at runtime. The Agent needs to detect these changes in real time and update its tool list accordingly.

It's worth noting that this code volume inflation is partly a **characteristic of AI-assisted coding**. When facing a complex protocol, AI tends toward blanket coverage implementations, handling each possible exception individually. An engineer with deep MCP protocol understanding might use more refined abstractions to reduce code volume. On the other hand, this "coverage-first" approach also means better robustness and fewer unhandled edge cases.

## 7️⃣ The MCP Ecosystem: Present and Future

As of early 2026, the MCP ecosystem has reached meaningful scale. Major MCP Servers include:

- **GitHub MCP Server**: Directly manipulate GitHub repos, PRs, Issues
- **Slack MCP Server**: Read and write Slack messages and channels
- **PostgreSQL MCP Server**: Query and manage databases
- **Playwright MCP Server**: Browser automation testing
- **Filesystem MCP Server**: Controlled file system access

MCP's industry influence is expanding. Beyond Claude Code, VS Code's GitHub Copilot has also started supporting MCP, and AI coding tools like Cursor and Windsurf are following suit. **MCP is becoming the de facto standard for AI Agent tool invocation.**

But MCP also faces challenges. The protocol itself is still evolving rapidly, and version compatibility is a concern. The existence of several transport types reflects different runtime needs. Additionally, MCP Server quality varies widely, and there's no unified security audit standard.

For developers, investing time in learning and using MCP now is worthwhile. **It represents the direction of AI tool ecosystems: standardized, composable, and securely controllable.**

Next: [10-Future Features](10-未来功能蓝图.md)
