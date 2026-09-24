# Security and permissions

## What it can reach

The connector requests two OAuth scopes and nothing else:

```
data:read  account:read
```

It is **incapable of writing to ACC** — not because we chose not to expose write tools, but
because the token it holds has no write permission. Every tool in the server is annotated
read-only, and the scopes back that up.

## What it cannot reach

**Anything your Autodesk login can't see.** ACC permissions apply unchanged. If a project is
closed to you, it is closed to Claude. The connector is not a privileged service account — it
acts as you.

## Where your credentials live

| File | Holds | Stays |
|---|---|---|
| `.env` | Your APS client ID and **client secret** | On your laptop |
| `.mcp_token.json` | Your Autodesk sign-in, refreshed automatically | On your laptop |

Both are excluded by `.gitignore`. Neither is ever transmitted anywhere except to Autodesk.

**Never share, email, or commit either file.** The client secret is a password. The token file
is your active session.

**Never copy `.mcp_token.json` between machines or people.** Autodesk rotates the refresh token
on every use, so two copies of the same sign-in invalidate each other and both stop working.

## If you are using a throwaway app for a demo

Delete it afterwards:

1. APS portal → your app → delete
2. ACC → Account Admin → Custom Integrations → remove the client ID

A client secret shown on a projector is compromised the moment it is displayed. Treat any app
used in a session as disposable, and retire it the same day.

## What we would not do

**Don't point this at a live client project for a demo.** The tools return budgets, contracts
and change orders. That is commercially sensitive data, and a screen share is a poor place to
discover it. Use a sandbox project with invented data — the demo is better for it, because you
can shape the data to the story.

## Reporting a problem

Found something that looks like a security issue? Email **arastoo@entech.nyc** rather than
opening a public issue.
