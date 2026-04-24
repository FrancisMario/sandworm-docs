# Getting Started

## 1. Install the SDK

```bash
npm install @sandworm-ai/sdk
```

## 2. Create a project

Go to [sandworm.lilicorp.dev](https://sandworm.lilicorp.dev), create an organization and project, then generate an API key.

## 3. Initialize the client

```ts
import { Sandworm } from '@sandworm-ai/sdk';

const sw = new Sandworm({
  apiKey: 'sw_live_...',
  serviceName: 'my-mcp-server',
});
```

## 4. Wrap your tools

```ts
const searchDocs = sw.wrapTool('searchDocs', async (args: { query: string }) => {
  // your logic
  return { results: [] };
});
```

## 5. Start and shutdown

```ts
await sw.start();      // registers service + begins heartbeats
// ... your app runs ...
await sw.shutdown();   // flushes remaining events
```

## 6. View telemetry

Open your project in the Sandworm dashboard to see tool calls, latency, and errors.
