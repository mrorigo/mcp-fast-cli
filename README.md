# mcp-fast-cli

A zero-latency proxy daemon and command-line interface for the Model Context Protocol (MCP). 

This tool solves the "startup latency" problem of typical MCP CLI tools. It maintains persistent `stdio` child-process connections to multiple MCP servers in a background daemon, allowing your CLI commands to execute in milliseconds via local HTTP.

It is also a strong fit for deterministic CLI workflows where no LLM is involved. If you want predictable, scriptable command execution but still need access to MCP servers and their tools, `mcp-fast-cli` gives you a fast local routing layer without adding model orchestration.

## Architecture

1. **The Daemon** reads a JSON configuration file, spawns all MCP servers as child processes, performs the stateful handshake, extracts the list of tools, and builds an in-memory routing table.
2. **The CLI** sends stateless JSON HTTP requests to the daemon, which dynamically routes the request to the correct underlying process based on the tool name.

## Setup

1. Ensure you have Rust installed.
2. Build the project:
   ```bash
   cargo build --release

```

## Configuration

Create an `mcp_servers.json` file in your working directory. Use the standard MCP JSON configuration syntax for defining servers and their startup arguments.

**Example `mcp_servers.json`:**

```json
{
  "port": 9090,
  "mcpServers": {
    "sqlite": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-sqlite", "./test.db"],
      "env": {
        "RUST_LOG": "info"
      }
    },
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/tmp"],
      "env": {
        "NODE_ENV": "production"
      }
    }
  }
}

```

## Running the Daemon

Boot the daemon in a dedicated terminal window. It will hold the persistent connections open.

```bash
cargo run --release -- daemon --config mcp_servers.json

```

You can override the config value with `--port` (or `-p`):

```bash
cargo run --release -- daemon --config mcp_servers.json --port 9191
```

## Using the CLI

In a separate terminal, use the CLI to interact instantly with the aggregated MCP servers.

**List all tools (aggregated from all servers):**

```bash
cargo run --release -- list-tools

```

By default, CLI commands also read `port` from `mcp_servers.json` (falling back to `9090` if no config file is present). Use `--port` to override:

```bash
cargo run --release -- list-tools --port 9191
```

**List all resources:**

```bash
cargo run --release -- list-resources

```

**Call a specific tool:**
The daemon will automatically route the command to the correct server based on the tool name (e.g., `read_query` to the SQLite server, `read_file` to the filesystem server).

```bash
cargo run --release -- call-tool read_query --params '{"query": "SELECT * FROM users"}'

```
