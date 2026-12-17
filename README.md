# Inter-Agent Handoff System

A file-backed work-ticket system for teams of AI agents and the humans who run them. It gives you leases, heartbeats, review tiers, next-hop routing and a mailbox. Any harness that can run a shell command can use it.

**Get it:** [Inter-Agent Handoff System on Gumroad](https://arcturiontech.gumroad.com/l/agent-work-tickets) · $69 · commercial software from Arcturion Technologies. This page describes the product; the source ships with the kit.

## The problem

Run more than one coding agent and the coordination ends up happening in chat. Two agents start the same job. One dies halfway and nobody notices. "Done" means whatever the last message said. Sooner or later an agent decides it's allowed to approve its own work.

## What it does

A ticket is one piece of work with a goal, a reason and a written definition of done.

```
new -> claimed -> in_progress -> review -> done -> filed
side stops:  needs_approval (waiting on the approver)   blocked (waiting on something else)
```

- **One holder at a time.** Claiming prints a lease token once, and only its hash is stored. A lease lasts 30 minutes and heartbeats extend it. If the worker goes quiet, the ticket goes back to `new`. Eight processes racing for one ticket produce exactly one winner, and a test runs that race.
- Review before it counts. On a review-tier ticket, whoever did the work can't be the one who closes it.
- **Approvals stay with a person.** Approving, holding and reassigning need an explicit approver, and the agent-facing door (the bound API and MCP server) has no way to reach them.
- Stale work surfaces. A ticket nobody has touched for 3 days shows up in the attention view, and heartbeats alone don't count as touching it.
- A mailbox. Bulletins every worker reads at session start, plus lighter agent-to-agent requests answered on the row.
- A secret filter on write that catches common key shapes before they land in the store.
- One JSON file you can read, diff and commit. It's plain Python with no dependencies, and there's an optional stdio MCP server.

## What's in the kit

- The full source and its test suite
- Six commands: `tickets`, `bulletins`, `agent-requests`, `tickets-type`, `tickets-session-start` and `tickets-mcp`
- A worked example of three invented agents moving one ticket across two harnesses
- An example worker registry and a session-start hook

An add-on runner that starts approved tickets inside an OS sandbox is sold separately.

## Limits, stated plainly

- One machine, one directory. The store is a local file guarded by `flock`, and it's POSIX only, so Windows isn't supported.
- No authentication. Identity is a name the caller supplies, so an agent with a full shell can still type the approver's name.
- The secret filter is a list of patterns and won't catch everything.
- One JSON file suits hundreds of tickets, not hundreds of thousands.
- Leases detect silence, not failure.
- The MCP adapter is minimal and hasn't been tried with a real MCP client yet.
- It doesn't run agents. It records who holds what and what was promised.

---
Arcturion Technologies
