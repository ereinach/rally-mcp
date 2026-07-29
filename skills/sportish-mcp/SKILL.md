---
name: sportish-mcp-installation
description: Install the documented sportish MCP transport safely.
version: 1.0.0
status: alpha
---

# sportish MCP installation

> **Alpha:** This integration is under active development. Its configuration and tools may change before a stable release.

Use this skill when connecting an MCP-capable assistant to a deployed sportish service.

## Configuration

1. Use the documented sportish HTTP JSON-RPC endpoint shown in the configuration below.
2. Add that URL to your MCP client's server configuration. Do not append or guess a different path.
3. Ask your sportish account or deployment owner for a revocable external API key.
4. Keep authentication in the MCP client's environment or secure credential store. Never paste credentials into this file or a repository.
5. Restart the client and use its server-list command to verify the transport before invoking any tool.

## Portable configuration template

```json
{
  "mcpServers": {
    "sportish": {
      "url": "{{MCP_HTTP_URL}}"
    }
  }
}
```

This download intentionally contains the documented transport URL but no API key or other credential.

## Contributing

The source for this Alpha skill is maintained at <https://github.com/ereinach/rally-mcp>. Issues and pull requests are welcome.
