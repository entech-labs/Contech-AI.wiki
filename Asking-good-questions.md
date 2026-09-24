# Asking good questions

The connector gives Claude nine tools. Getting value out of it is mostly about asking questions
that need more than one of them.

## Start simple, to prove it works

- *"Show me the open RFIs."*
- *"How many submittals are there?"*
- *"Who's on this project?"*

If these return data, everything downstream works.

## Then ask what ACC can't answer in one view

This is where it earns its place:

- *"Which submittals are overdue, and who is the responsible contractor for each?"*
- *"List open issues and who they're assigned to — then tell me who has the most."*
- *"Which overdue submittals are blocking open RFIs?"*
- *"Summarise cost exposure: committed versus revised budget, by cost code."*

Each of those is two or more tool calls plus a join. No single ACC screen gives you the answer.

## Ask for the shape you want

- *"Put that in a table sorted by days overdue."*
- *"Group submittals by spec section and give me counts."*
- *"Export all RFIs to CSV."* — lands in `exports\`

## What it won't do

**It won't change anything.** No creating RFIs, no assigning issues, no updating status. Read
only, by design.

**It won't see other projects** unless you give it another project ID in the chat.

**It won't remember between chats.** Each conversation starts fresh. Put standing context —
your project ID, your team's vocabulary — in the Claude Project instructions instead.

**Large results are truncated.** Up to 200 rows come back into the chat. Ask for a CSV when you
need everything.

## Getting better answers

**Use a Claude Project.** Paste the text from `claude/project_instructions.md` into the project
instructions with your project ID. Every chat inside that project then knows which project you
mean and which tools to prefer.

**Name the tool when it guesses wrong.** *"Use `list_project_users` to turn those IDs into
names."*

**Ask it to show its working.** *"Which tools did you call to get that?"* — useful when a number
looks wrong, and a good way to learn what the tools actually return.

## The dashboard Skill

`skills/acc-dashboard/SKILL.md` teaches Claude to build the same project overview every time —
KPIs, submittals by status and spec section, open items by person, overdue list. Ask *"Build the
project dashboard."*

Dashboards are snapshots of the moment they were built. *"Refresh the dashboard"* pulls current
data and rebuilds, in about a minute.
