This is an experimental MCP server that exposes the same data and tool capabilities as in the RAG chat app for 3rd party clients. The server uses SSE transport by default. You can try the resources and tools using the MCP Inspector.

```bash
# cd to project
cd src/mcp-rumah

# start dev server
mcp dev server.py

# optionally start SSE server only without MCP inspector
uvicorn server:app
```

Unfortunately, most MCP clients only support stdio transport, therefore you can't use WSL to run the server. If you have MCP client that supports SSE, you can use the SSE endpoint instead.
