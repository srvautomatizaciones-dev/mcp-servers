# 🤖 MCP Servers

[![MCP](https://img.shields.io/badge/MCP-Model_Context_Protocol-FF6B6B?style=for-the-badge)](https://modelcontextprotocol.io)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://typescriptlang.org)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

Custom MCP (Model Context Protocol) servers for AI agent integration. Built by [AutomatiXa](https://automatixa.com).

## 🌟 What is MCP?

Model Context Protocol (MCP) is an open standard that enables AI assistants like Claude to securely connect to external data sources and tools. These servers extend AI capabilities beyond conversation.

## 📁 Available Servers

| Server | Description | Status |
|--------|-------------|:------:|
| 🔄 [n8n-mcp](./n8n-mcp/) | Manage n8n workflows, executions & nodes | Coming soon |
| 🗄️ [postgres-mcp](./postgres-mcp/) | Query PostgreSQL databases | Coming soon |
| 📁 [filesystem-mcp](./filesystem-mcp/) | File operations with safety controls | Coming soon |
| 📱 [whatsapp-mcp](./whatsapp-mcp/) | WhatsApp Business API integration | Coming soon |
| 🔔 [telegram-mcp](./telegram-mcp/) | Telegram Bot operations | Coming soon |
| 🐳 [docker-mcp](./docker-mcp/) | Container management | Coming soon |

## 🚀 Quick Start

### Installation

```bash
# Clone repository
git clone https://github.com/srvautomatizaciones-dev/mcp-servers.git
cd mcp-servers

# Install dependencies
npm install

# Build all servers
npm run build
```

### Claude Desktop Configuration

Add to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "n8n": {
      "command": "node",
      "args": ["/path/to/mcp-servers/n8n-mcp/dist/index.js"],
      "env": {
        "N8N_API_URL": "https://your-n8n.com/api/v1",
        "N8N_API_KEY": "your-api-key"
      }
    },
    "postgres": {
      "command": "node",
      "args": ["/path/to/mcp-servers/postgres-mcp/dist/index.js"],
      "env": {
        "DATABASE_URL": "postgresql://user:pass@host:5432/db"
      }
    }
  }
}
```

## 📋 Server Structure

```
server-name/
├── src/
│   ├── index.ts          # Server entry point
│   ├── tools/            # Tool implementations
│   └── resources/        # Resource handlers
├── package.json
├── tsconfig.json
└── README.md             # Server-specific docs
```

## 🔐 Security

- All servers follow principle of least privilege
- Environment variables for sensitive data
- Input validation on all operations
- No hardcoded credentials

## 🛠️ Development

```bash
# Watch mode for development
npm run dev

# Run tests
npm test

# Lint code
npm run lint
```

## 📖 Documentation

- [MCP Protocol Specification](https://modelcontextprotocol.io)
- [Server Development Guide](./docs/development.md)
- [AutomatiXa Docs](https://automatixa.com/docs)

## 🤝 Contributing

Contributions welcome! See [CONTRIBUTING.md](CONTRIBUTING.md).

## 📄 License

MIT License - see [LICENSE](LICENSE)

---

<div align="center">
  <sub>Built with ❤️ by <a href="https://github.com/srvautomatizaciones-dev">Santiago Velázquez</a> @ AutomatiXa</sub>
</div>