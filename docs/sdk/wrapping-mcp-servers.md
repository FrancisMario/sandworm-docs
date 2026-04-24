# Wrapping MCP Servers

Use `wrapMcpServer()` to automatically trace all tools registered on an MCP server.

```ts
import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js';
import { Sandworm } from '@sandworm-ai/sdk';

const sw = new Sandworm({
  apiKey: 'sw_live_...',
  serviceName: 'my-mcp-server',
});

const server = new McpServer({ name: 'my-server', version: '1.0.0' });

// Call BEFORE registering tools
sw.wrapMcpServer(server);

// Register tools as usual — they're automatically traced
server.tool('search', { query: z.string() }, async ({ query }) => {
  return { content: [{ type: 'text', text: 'results...' }] };
});

await sw.start();
```

## How it works

`wrapMcpServer()` intercepts `server.tool()` calls and wraps each handler with timing/error instrumentation. The original handler runs normally — Sandworm just observes.

## Important

Call `wrapMcpServer()` **before** registering any tools. Tools registered before the wrap call won't be traced.
