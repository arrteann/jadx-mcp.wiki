# jadx-mcp Wiki

Welcome to the official documentation for **jadx-mcp**, an ultra-lightweight, zero-dependency **Model Context Protocol (MCP)** server plugin for [JADX](https://github.com/skylot/jadx).

Unlike multi-process bridges or heavy fat-JAR plugins, `jadx-mcp` runs directly inside JADX using a pure Java 11 `ServerSocket` HTTP/1.1 engine and JADX's own bundled `Gson` and `SLF4J` libraries.

![JADX MCP Server Status Dialog](https://raw.githubusercontent.com/arrteann/jadx-mcp/main/docs/images/mcp-status-dialog.png)

---

## Documentation Pages

- [[Installation & Client Setup|Installation]] — JADX Plugin Manager, GitHub Releases, source build, and MCP client configs (Claude, Cursor, Antigravity, Windsurf, VS Code)
- [[MCP Tools Reference (24 Tools)|Tools-Reference]] — All 24 tools organized by category with parameters, filters, pagination, and character budgets
- [[Real-World Scenarios & Examples|Scenarios]] — Live JSON outputs and reverse-engineering workflows
- [[Built-in Prompts & Resources|Prompts-and-Resources]] — Built-in reverse-engineering prompts and `jadx://` resource URIs
- [[Architecture & Security|Architecture-and-Security]] — Zero-dependency HTTP/1.1 engine, raw bytecode accuracy, security model, and GUI status dialog
- [[Troubleshooting|Troubleshooting]] — Port fallback, authentication, JADX version compatibility, and search time budgets

---

## Quick Links

- [Repository](https://github.com/arrteann/jadx-mcp)
- [Latest Release (`v0.3.0`)](https://github.com/arrteann/jadx-mcp/releases/latest)
- [Report an Issue](https://github.com/arrteann/jadx-mcp/issues)
