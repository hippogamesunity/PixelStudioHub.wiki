## AI agent automation (MCP)

Pixel Studio supports AI agent automation through the Model Context Protocol (MCP) in the **Windows Steam version, starting with version 5.52**. The MCP server starts automatically with the app.

### Connecting an agent

Keep Pixel Studio running and configure your MCP client to connect using **Streamable HTTP** at:

```text
http://127.0.0.1:18765/mcp
```

The agent must run on the same computer, or have access to its local endpoint. Configuration steps depend on your MCP client.

### Available tools

While Pixel Studio is running, you can open these local pages in your browser:

- [API explorer](http://127.0.0.1:18765/api) — browse available tools and run them using interactive forms.
- [Tool definitions](http://127.0.0.1:18765/api/tools) — tool names, descriptions, parameters, and JSON schemas.
- [Application status](http://127.0.0.1:18765/api/getStatus) — inspect the current application state.
- [User interface](http://127.0.0.1:18765/api/readUI) — inspect visible controls and their available actions.

Agents discover the same tools through the standard MCP `tools/list` method. The server currently exposes tools; MCP resources and prompts are not provided.

Tools let agents inspect and operate the interface, draw on the canvas, work with colors, select frames and layers, and load or save files. Export formats include PSP, PNG, GIF, Aseprite, and MP4.

### Example requests

Once connected, try asking your agent:

- “Create a 32×32 pixel art heart with a transparent background and export it as PNG.”
- “Create a four-frame blinking animation and export it as GIF.”
- “Inspect the current project and tell me its canvas dimensions and layers.”

For reliable automation, agents should start with `readUI`, use the tool names and element IDs it returns, and inspect the interface again after actions.

### Troubleshooting

If the agent cannot connect:

1. Make sure Pixel Studio is running.
2. Check that you are using the Windows Steam version 5.52 or later.
3. Verify that your client supports MCP over Streamable HTTP.
4. Open the [API explorer](http://127.0.0.1:18765/api) on the same computer to check whether the server is reachable.