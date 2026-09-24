# Contech-AI

**Ask Claude questions about your Autodesk Construction Cloud project in plain English.**

This wiki is the background reading. The [README](https://github.com/entech-labs/Contech-AI#readme)
is the ten-step setup — start there if you just want it working.

---

### Pages

| | |
|---|---|
| **[What MCP actually is](What-MCP-actually-is)** | The concept, in the order it needs explaining. Read this if you want to build your own. |
| **[Setup walkthrough](Setup-walkthrough)** | The same ten steps as the README, with the reasoning behind each one. |
| **[Troubleshooting](Troubleshooting)** | Every error we have actually seen, and what causes it. |
| **[Asking good questions](Asking-good-questions)** | Getting useful answers out of it, and what it can't do. |
| **[Security and permissions](Security-and-permissions)** | What it can reach, what it can't, and where your credentials live. |

---

### The shape of it

```
Claude Desktop  ──►  acc_mcp.py  ──►  Autodesk ACC
  you ask            on your laptop     your project data
```

Three things worth knowing before you start:

**It is read-only.** The connector asks Autodesk for `data:read` and `account:read` and nothing
more. It cannot create, change or delete anything in ACC — not by policy, by construction.

**It runs on your own machine.** Your Autodesk credentials sit in a file on your laptop. Nothing
is hosted, nothing is shared, no server holds your data.

**It sees exactly what you see.** Your ACC permissions still apply. If you can't open a project
in ACC, Claude can't read it either.

---

### Where this came from

Built for EnTech's **Contech AI** training session. It is deliberately small and readable — the
point is not the ACC integration, it's that the same pattern works against any API your team
already has.

If something here is wrong or unclear,
[open an issue](https://github.com/entech-labs/Contech-AI/issues).
