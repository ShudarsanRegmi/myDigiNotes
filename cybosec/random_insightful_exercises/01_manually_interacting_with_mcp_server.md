# MCP Server Communication Using HTTP

The MCP (Model Context Protocol) server communicates through a single HTTP endpoint, which is typically `/mcp` most of the time.

All MCP requests are sent as **JSON-RPC 2.0 messages over HTTP POST** to this endpoint.

---

**Sending Initialize Request**

<img width="1010" height="647" alt="image" src="https://github.com/user-attachments/assets/10c6cbee-b29f-411e-be1a-dc60067f1f1e" />

**Request**

```json
{
    "jsonrpc": "2.0",
    "method": "initialize",
    "params": {},
    "id": 1
}
```

**Response**

```json
{"jsonrpc":"2.0","id":1,"result":{"protocolVersion":"2025-11-25","capabilities":{"tools":{"listChanged":false}},"serverInfo":{"name":"shop-mcp","version":"1.0.0"}}}
```

The response confirms that the MCP server has successfully initialized the connection. It also provides information about the supported protocol version, server capabilities, and server details.

---

**Send Initialized Notification**

```http
POST /mcp HTTP/1.1
Host: your-lab-domain.web-security-academy.net
Content-Type: application/json

{
    "jsonrpc": "2.0",
    "method": "notifications/initialized"
}
```

Note: This is a notification, so it does not contain an `id` field and does not expect a JSON-RPC response.

---

**List the tools**

<img width="1022" height="647" alt="image" src="https://github.com/user-attachments/assets/3d3fd9f8-9dc9-4faf-94f4-d227d092a969" />

```json
{
    "jsonrpc": "2.0",
    "method": "tools/list",
    "params": {},
    "id": 2
}
```

This request allows the client to discover the tools exposed by the MCP server, including:

- Tool names.
- Tool descriptions.
- Required and optional arguments.
- Input schemas.

The client can use this information to understand which operations are available and how to invoke them.

---

**List the Resources**

```json
{
    "jsonrpc": "2.0",
    "method": "resources/list",
    "params": {},
    "id": 3
}
```

This request retrieves the resources exposed by the MCP server. Resources can provide contextual data or other information that clients can read and use during interactions with the server.

---

**Making a tool call to list all the products** – making a tool call

<img width="1177" height="608" alt="image" src="https://github.com/user-attachments/assets/16d2683a-2cd7-4777-b7b9-3638848d87f4" />

```json
{
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": {
        "name": "list_products",
        "arguments": {}
    },
    "id": 6
}
```

- `method`: Specifies that the client wants to invoke a tool.
- `name`: Specifies the tool to execute (`list_products`).
- `arguments`: Contains the arguments required by the tool. An empty object means no arguments are provided.
- `id`: Identifies the JSON-RPC request.

The server executes the tool and returns the list of available products.

---

**Tool call with arguments**

<img width="1067" height="649" alt="image" src="https://github.com/user-attachments/assets/cb4ea6f6-aa15-4355-9509-7d8c9f318bbc" />

```json
{
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": {
        "name": "list_products",
        "arguments": {
            "category": "Gifts"
        }
    },
    "id": 7
}
```

In this example:

- `name` specifies the tool to execute: `list_products`.
- `arguments` contains the filtering criteria.
- `category` specifies the product category we want to retrieve.

The server processes the request and returns products that match the specified category. This demonstrates how MCP tools can accept parameters to perform more specific operations.

---

**Tool Call – Get Product Details**

<img width="1309" height="698" alt="image" src="https://github.com/user-attachments/assets/025989f2-8a32-4b8d-917b-101ea00e63c0" />

```json
{
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": {
        "name": "get_product",
        "arguments": {
            "productId": "1"
        }
    },
    "id": 10
}
```

- `name`: Specifies the tool to execute (`get_product`).
- `productId`: Identifies the product whose details we want to retrieve.
- `arguments`: Contains the required product identifier.

The server executes the tool and returns the details associated with the requested product.

---

## Summary of MCP Requests

| MCP Method | Purpose |
|---|---|
| `initialize` | Establishes the MCP connection and negotiates protocol capabilities. |
| `notifications/initialized` | Notifies the server that initialization is complete. |
| `tools/list` | Retrieves the tools available on the MCP server. |
| `resources/list` | Retrieves the resources exposed by the MCP server. |
| `tools/call` | Invokes a specific tool with the supplied arguments. |

## Understanding the Overall Workflow

1. **Initialize**: The client sends an `initialize` request to the MCP server.
2. **Receive Initialization Response**: The server responds with its protocol version, capabilities, and server information.
3. **Send Initialized Notification**: The client notifies the server that initialization is complete.
4. **Discover Tools**: The client sends a `tools/list` request to discover available tools.
5. **Discover Resources**: The client can send a `resources/list` request to discover available resources.
6. **Invoke Tools**: The client sends a `tools/call` request to execute a particular tool.
7. **Receive Results**: The server executes the requested operation and returns the result.

## Key Takeaway

MCP uses JSON-RPC 2.0 as its messaging format. In this example, all communication takes place through a single HTTP endpoint (`/mcp`) using HTTP POST requests.

The client first initializes the connection, discovers the server's capabilities and available tools, and then invokes those tools by sending JSON-RPC requests containing the appropriate tool names and arguments.

This example demonstrates how an MCP client communicates with a product-based MCP server to list products, filter products by category, and retrieve individual product details.
