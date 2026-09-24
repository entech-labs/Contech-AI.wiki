# Troubleshooting

Sorted by where it goes wrong, not by severity.

## During setup

| Symptom | What it means |
|---|---|
| `SETUP NEEDED` on `--test` | `.env` still holds `<...>` values, or Windows saved it as `.env.txt`. In Explorer: View → Show → **File name extensions**, then rename. |
| `python` opens the Microsoft Store | Windows' app alias is intercepting. Settings → Apps → Advanced app settings → App execution aliases → turn off `python.exe`. |
| `Port 5002 is already in use` | Something else holds it. `netstat -ano \| findstr :5002` gives the PID; close that program. |
| PowerShell refuses to run `setup.ps1` | Use `powershell -ExecutionPolicy Bypass -File .\setup.ps1` — the form in the README. |
| Files behave oddly after unzipping | Windows marked them as from the internet. `Get-ChildItem <folder> -Recurse \| Unblock-File`. |

## During sign-in

| Symptom | What it means |
|---|---|
| Browser shows a redirect or callback error | `APS_CALLBACK_URL` doesn't match the APS portal **exactly** — including the `/callback` on the end. Autodesk's error page won't tell you this. |
| Sign-in completes, then `403` on every call | Your app isn't in **ACC → Account Admin → Custom Integrations**, or your Autodesk login isn't a member of the project. |
| `list_hubs` returns `hub_listing_blocked` | Normal for many accounts. Hub listing is often blocked even when project data works fine — use your project ID directly. |
| Worked last month, not today | Sign-in tokens expire after roughly two weeks of no use. Run `--test` again. |

## In Claude Desktop

| Symptom | What it means |
|---|---|
| Settings → Developer shows "No servers added" | Claude was running when you edited the config and overwrote it on exit. `Stop-Process -Name claude -Force`, edit, save, restart. |
| `autodesk-connector` shows **failed** | Click it for the log. Almost always a wrong path or a missing comma in the JSON. |
| Connector runs, but Claude answers from memory | The question was too vague. Ask concretely: *"Use the autodesk-connector tools to list open RFIs."* |
| Claude answers about the wrong project | Start a new chat **inside** your Claude Project, so the project instructions apply. |
| Tool calls need approval every time | Expected. Click **Allow** — you can allow for the session. |

## The two that catch everyone

**The callback URL must match character for character.** `http://localhost:5002/callback` in
both the APS portal and your `.env`. A missing `/callback` produces a generic Autodesk error
page that says nothing useful.

**Custom Integrations is a separate approval.** Creating the APS app is not enough. An ACC
Account Admin has to add your client ID to the account holding the project. Until they do, every
project call returns 403 and nothing in the error explains why.

Between them, these two account for most of the time people lose on a first setup.

## Still stuck

[Open an issue](https://github.com/entech-labs/Contech-AI/issues) with the exact error text and
the step you were on. If it came from the connector log, include that — Settings → Developer →
click the server name.
