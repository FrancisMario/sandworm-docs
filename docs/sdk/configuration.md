# Configuration

```ts
import { Sandworm } from '@sandworm-ai/sdk';

const sw = new Sandworm({
  apiKey: 'sw_live_...',          // Required
  serviceName: 'my-server',       // Required — identifies this service
  endpoint: 'https://api.sandworm.lilicorp.dev', // Default
  flushIntervalMs: 5000,          // How often to flush events (default: 5s)
  heartbeatIntervalMs: 30000,     // Heartbeat frequency (default: 30s)
  bufferCapacity: 1000,           // Max buffered events (default: 1000)
  debug: false,                   // Enable debug logging
});
```

## Environment variable

Set `SANDWORM_DEBUG=1` to enable debug logging without passing `debug: true`.
