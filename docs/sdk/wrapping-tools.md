# Wrapping Tools

Use `wrapTool()` to wrap individual async functions with automatic tracing.

```ts
const myTool = sw.wrapTool('toolName', handler, options?);
```

## Parameters

| Param | Type | Description |
|---|---|---|
| `name` | `string` | Tool name (used in telemetry) |
| `handler` | `(args: T) => Promise<R>` | Your tool function |
| `options.description` | `string?` | Tool description |
| `options.inputSchema` | `object?` | JSON Schema for inputs |
| `options.annotations` | `object?` | MCP annotations |

## Example

```ts
const fetchWeather = sw.wrapTool(
  'fetchWeather',
  async (args: { city: string }) => {
    const res = await fetch(`https://api.weather.com/${args.city}`);
    return res.json();
  },
  { description: 'Get current weather for a city' },
);

// Call it like a normal function
const weather = await fetchWeather({ city: 'Tokyo' });
```

The SDK automatically records:
- Method name
- Duration (ms)
- Status (ok / error)
- Error message (on failure)
