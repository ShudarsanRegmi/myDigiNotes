Here's a reusable **MCP JSON-RPC 2.0 payload cheat sheet** for Burp Suite Repeater. You can keep this in your cybersecurity notes and adapt it when interacting with different MCP servers.

One important distinction: JSON-RPC defines the message format, while MCP defines the methods and their parameters. Not every MCP server supports every optional capability.

# **MCP JSON-RPC payload cheat sheet**

## **1. Initialization and connection**

**1. Initialize**

```
{
    "jsonrpc": "2.0",
    "method": "initialize",
    "params": {
        "protocolVersion": "2025-06-18",
        "capabilities": {},
        "clientInfo": {
            "name": "burp-client",
            "version": "1.0"
        }
    },
    "id": 1
}
```

**2. Initialization completed notification**

```
{
    "jsonrpc": "2.0",
    "method": "notifications/initialized"
}
```

**3. Ping**

```
{
    "jsonrpc": "2.0",
    "method": "ping",
    "params": {},
    "id": 2
}
```

## **2. Tool discovery and execution**

**4. List available tools**

```
{
    "jsonrpc": "2.0",
    "method": "tools/list",
    "params": {},
    "id": 3
}
```

**5. Call a tool without arguments**

```
{
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": {
        "name": "TOOL_NAME",
        "arguments": {}
    },
    "id": 4
}
```

**6. Call a tool with arguments**

```
{
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": {
        "name": "TOOL_NAME",
        "arguments": {
            "parameter1": "value1",
            "parameter2": "value2"
        }
    },
    "id": 5
}
```

**7. Paginate through tools**

```
{
    "jsonrpc": "2.0",
    "method": "tools/list",
    "params": {
        "cursor": "NEXT_CURSOR"
    },
    "id": 6
}
```

Only use the cursor when the previous response provides one.

## **3. Resource discovery and access**

Resources expose data through an MCP server.

**8. List resources**

```
{
    "jsonrpc": "2.0",
    "method": "resources/list",
    "params": {},
    "id": 7
}
```

**9. Read a resource**

```
{
    "jsonrpc": "2.0",
    "method": "resources/read",
    "params": {
        "uri": "RESOURCE_URI"
    },
    "id": 8
}
```

**10. List resource templates**

```
{
    "jsonrpc": "2.0",
    "method": "resources/templates/list",
    "params": {},
    "id": 9
}
```

## **4. Prompt discovery and retrieval**

Prompts are reusable prompt templates exposed by the server.

**11. List prompts**

```
{
    "jsonrpc": "2.0",
    "method": "prompts/list",
    "params": {},
    "id": 10
}
```

**12. Get a prompt**

```
{
    "jsonrpc": "2.0",
    "method": "prompts/get",
    "params": {
        "name": "PROMPT_NAME",
        "arguments": {}
    },
    "id": 11
}
```

## **5. Logging and completion**

**13. Set logging level**

```
{
    "jsonrpc": "2.0",
    "method": "logging/setLevel",
    "params": {
        "level": "debug"
    },
    "id": 12
}
```

**14. Request argument completion**

```
{
    "jsonrpc": "2.0",
    "method": "completion/complete",
    "params": {
        "ref": {
            "type": "ref/prompt",
            "name": "PROMPT_NAME"
        },
        "argument": {
            "name": "ARGUMENT_NAME",
            "value": "PARTIAL_VALUE"
        }
    },
    "id": 13
}
```

Completion can also reference resource templates using `ref/resource`.

# **6. HTTP headers for Burp Repeater**

For Streamable HTTP transport, use this as your starting template:

```
POST /mcp HTTP/2
Host: TARGET_HOST
Content-Type: application/json
Accept: application/json, text/event-stream
```

Depending on the server, subsequent requests may also require:

```
MCP-Session-Id: SESSION_ID
MCP-Protocol-Version: 2025-06-18
```

Preserve the session ID returned during initialization when the server issues one.

# **7. Quick reference**

| JSON-RPC method             | Purpose                     |
| --------------------------- | --------------------------- |
| `initialize`                | Start MCP session           |
| `notifications/initialized` | Complete initialization     |
| `ping`                      | Check server responsiveness |
| `tools/list`                | Discover tools              |
| `tools/call`                | Execute tools               |
| `resources/list`            | Discover resources          |
| `resources/read`            | Read resources              |
| `resources/templates/list`  | Discover resource templates |
| `prompts/list`              | Discover prompts            |
| `prompts/get`               | Retrieve prompts            |
| `logging/setLevel`          | Configure logging           |
| `completion/complete`       | Complete arguments          |

# **8. Important things to remember**

1. **JSON-RPC is not REST.** You generally send different methods to the same `/mcp` endpoint.
2. `id`**&#x20;matters.** Use it to correlate requests and responses. Notifications do not have IDs.
3. `tools/list`**&#x20;is your starting point for tool discovery.** Examine each tool's name, description and `inputSchema`.
4. **Never assume all tools accept the same arguments.** Follow their declared schemas.
5. **Pagination matters.** Check for `nextCursor` when listing tools, resources or prompts.
6. **MCP is version-dependent.** The exact supported protocol version and transport behaviour depend on the server.

Official documentation:

- [MCP Specification](https://modelcontextprotocol.io/specification/2025-06-18?utm_source=chatgpt.com)
- [JSON-RPC 2.0 Specification](https://www.jsonrpc.org/specification?utm_source=chatgpt.com)

**Suggested learning progression:** Get comfortable with `initialize` → `tools/list` → `tools/call` first. These three operations are particularly useful when manually assessing MCP tool implementations.
