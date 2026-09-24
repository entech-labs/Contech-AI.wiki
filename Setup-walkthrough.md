# Setup walkthrough

The [README](https://github.com/entech-labs/Contech-AI#readme) has the exact commands. This page
explains *why* each step exists — useful if a step fails, or if you're adapting this to another
API.

Budget about 30 minutes the first time. Most of it is Autodesk paperwork, not code.

---

## 1–2. The APS app, and approving it in ACC

These are two separate permissions and people routinely conflate them.

**Creating the APS app** registers a "doorway" with Autodesk. It says a program exists and may
request access. It grants nothing on its own.

**Custom Integrations** is the ACC account admin saying *this specific doorway may reach this
account's projects*. Without it you get 403 on everything, with no explanation.

The app is the door; your Autodesk login decides what's behind it. You need both.

> **Traditional Web App**, not a server-to-server app. The connector signs in *as you*, so
> Autodesk needs a user-facing flow. A 2-legged client-credentials app cannot read project data
> this way.

## 3. The project ID

ACC's URLs give you a bare GUID. The Data Management API wants it prefixed with `b.`.

That `b.` is not decoration — it distinguishes a BIM 360 / ACC project from other resource types
in the same namespace. Omit it and you get a confusing 404.

## 4–5. Getting the code and installing

`setup.ps1` creates a virtual environment, installs four libraries, copies `.env.example` to
`.env`, checks port 5002 is free, and prints the exact Claude config block for your folder.

The virtual environment matters: it keeps these four packages away from your system Python, so
nothing you install later breaks the connector and vice versa.

## 6. The `.env` file

Four values. Two of them are the common failure:

**`APS_CALLBACK_URL` must match the APS portal exactly**, including `/callback`. A mismatch
produces a generic Autodesk error page that tells you nothing.

**`DEFAULT_PROJECT_ID` needs the `b.` prefix.**

The client secret is a password. It lives only in this file, which `.gitignore` excludes.

## 7. Signing in

`--test` opens your browser, you approve, and Autodesk hands back a one-time code.

The connector runs a tiny web server on `localhost:5002` for a few seconds to catch that code and
exchange it for a token. That is the only reason the port exists, and it closes immediately
after.

The result lands in `.mcp_token.json` and refreshes itself. You won't see a browser again unless
you leave it unused for a couple of weeks.

## 8. Connecting Claude Desktop

One JSON block pointing at your Python and your script. Claude launches the process itself and
talks to it over stdin/stdout.

**Quit Claude completely first.** A running Claude rewrites its config on exit, silently
discarding your edit. This catches almost everyone once.

## 9. The Claude Project

Project instructions give every chat in that project standing context — your project ID, and a
nudge to use the tools rather than answer from memory. Without it you find yourself repeating
the project ID in every conversation.

## 10. The dashboard Skill (optional)

A Skill is a reusable instruction set. This one teaches Claude to build the same project
overview every time, from live data, so "build the dashboard" produces a consistent artefact
rather than something different each time.

---

## If you're adapting this to another API

The MCP-specific code is perhaps forty lines. Everything else is pagination, auth refresh and
error handling for Autodesk specifically.

Keep three things and you can point it anywhere:

1. **Write careful docstrings** — that's what the model reads to choose a tool
2. **Stay read-only while you learn** — a server that cannot write cannot be talked into writing
3. **Return structured data, not prose** — let Claude do the summarising

See [What MCP actually is](What-MCP-actually-is).
