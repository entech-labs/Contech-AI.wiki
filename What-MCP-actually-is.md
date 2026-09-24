# What MCP actually is

The part that surprises people: **an MCP server is a program that reads JSON from standard input
and writes JSON to standard output.**

That's the whole mechanism. No web server. No port. No deployment. If you can write a Python
function, you can write an MCP tool.

---

## The problem it solves

Your project data lives in ACC. Answering *"which submittals are overdue and who is holding
them up?"* means opening ACC, filtering, exporting, reading. Every time.

Claude can reason about that data perfectly well. It just can't reach it.

**MCP — the Model Context Protocol — is a standard way to hand an assistant a set of tools it can
call.** You write the tools. The assistant decides when to use them.

## A tool is a function with a docstring

```python
@mcp.tool()
def list_rfis(project_id: str) -> dict:
    """All RFIs for a project, with status, due date and assignee."""
    ...
```

The decorator registers it. The type hints become the tool's schema.

**The docstring matters more than it looks.** That sentence is what the model reads to decide
whether the tool is worth calling. A vague docstring is a tool Claude never picks. This is the
single most common reason a working MCP server appears to do nothing.

## The conversation, in full

Three messages, and then you have a working integration:

| | |
|---|---|
| `initialize` | "Hello, who are you?" |
| `tools/list` | "What can you do?" → the server returns its tools and their descriptions |
| `tools/call` | "Run `list_rfis` on this project" → the server calls Autodesk and returns rows |

That's it. Everything else is detail.

## How Claude Desktop starts it

It runs the program itself. The config block in
`%APPDATA%\Claude\claude_desktop_config.json` is a command line:

```json
"autodesk-connector": {
  "command": "C:\\Users\\<you>\\Contech-AI\\.venv\\Scripts\\python.exe",
  "args": ["C:\\Users\\<you>\\Contech-AI\\acc_mcp.py"]
}
```

Claude launches that process, talks to it on stdin and stdout, and shuts it down when it's done.
Nothing listens on a port. Nothing is exposed to the internet. There is no service to keep
running, and nothing to restart when you change the code — the next Claude session picks it up.

## Why this beats a chatbot that was told about your project

The assistant isn't given a summary. It's given the ability to **go and look**, then combine what
it finds.

*"Which overdue submittals are blocking open RFIs?"* is two tool calls and a join — a question no
single ACC view answers. That's the whole argument for doing this.

## The part worth taking home

Nothing here is specific to Autodesk. `acc_mcp.py` is about 500 lines, and most of it is
pagination and error handling. The MCP part is perhaps forty.

Point the same structure at whatever API your team already has — your ERP, your ticketing system,
your document store — and you have the same capability over data that matters to you.

## Read more

- Model Context Protocol — https://modelcontextprotocol.io
- FastMCP — https://github.com/jlowin/fastmcp
- Autodesk Platform Services — https://aps.autodesk.com/developer/overview
