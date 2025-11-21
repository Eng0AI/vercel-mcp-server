# Vercel MCP Server - Claude Desktop Setup

This is a Model Context Protocol (MCP) server for Vercel API integration with Claude Desktop.

## Quick Setup for Claude Desktop

1. **Install and build the project:**
   ```bash
   npm install
   npm run build
   ```

2. **Configure your Vercel access token:**
   - Get your token from https://vercel.com/account/tokens
   - Update `src/index.ts` with your token

3. **Add to Claude Desktop configuration:**

   Edit your Claude Desktop config file:
   - **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
   - **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

   Add this configuration:
   ```json
   {
     "mcpServers": {
       "vercel-mcp": {
         "command": "node",
         "args": [
           "/absolute/path/to/vercel-mcp-server/dist/index.js"
         ]
       }
     }
   }
   ```

   Replace `/absolute/path/to/vercel-mcp-server` with your actual installation path.

4. **Restart Claude Desktop**

## Full Documentation

For complete documentation, features, troubleshooting, and all available tools, see **[README.md](./README.md)**.

## Available Features

This MCP server provides tools for:
- Project management
- Deployment operations
- Domain and DNS management
- Environment variables and secrets
- Team and access control
- Webhooks and monitoring
- And much more...

See [README.md](./README.md) for the complete feature list and usage examples.
