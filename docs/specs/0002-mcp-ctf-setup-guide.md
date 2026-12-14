# 0002. MCP setup guide: CTF-Solver plus ctf-agent on Kali

**Date**: 2026-12-15
**Status**: Accepted

## Summary

This adds one markdown guide for setting up two CTF tools on Kali Linux: `foxibu/CTF-Solver`, a real MCP (Model Context Protocol) server that exposes over 50 Kali security tools to whichever AI client is connected, with no API key of its own, wired into both Claude Code and Antigravity; and `verialabs/ctf-agent`, a separate standalone autonomous solver that is not an MCP server and needs its own paid API key, documented as an appendix for CTFd competitions. The guide states a recommended two workflow split and a security note on binding the Kali side to localhost only.

## Context

The user asked for a setup guide for "these 2 MCP servers", naming `verialabs/ctf-agent` and `foxibu/CTF-Solver`, to be connected to Claude Code and Antigravity with no API key. Research (full README reads of both repos, plus a second pass checking ctf-agent's file tree for any MCP server code) found only one of the two is actually an MCP server:

- `foxibu/CTF-Solver` is a genuine MCP server (a FastMCP stdio process on the client side, proxying to a Flask command server on the Kali box). It needs no API key of its own; the connected client (Claude Code, Antigravity) supplies the model and its own authentication. Its Kali side has no authentication on its command execution endpoint and binds `0.0.0.0` by default per its own code, which matters once it is set up on a real machine.
- `verialabs/ctf-agent` has no MCP support anywhere in its repo (confirmed by reading its README in full and every filename in its root, `backend/`, and `sandbox/` directories). It is a standalone CLI that races several models against CTFd challenges, and it requires its own Anthropic, OpenAI, or Google API key; there is no documented way to register it inside Claude Code or Antigravity as a callable tool.

The user asked whether ctf-agent could instead be modified to use a Claude Code Pro subscription token (via `claude setup-token`) in place of an API key. That specific integration, relaying subscription credentials into a separate third party process as a substitute for metered API access, is the kind of credential proxy workaround Anthropic's terms restrict, and it is declined here regardless of the underlying CTF use being authorized. The user then chose to keep both tools in the guide, with ctf-agent run the normal, documented way (its own real, billed API key), not through that workaround.

## Requirements

**User stories**:
- As a user with Kali Linux, Claude Code, and Antigravity, I want CTF-Solver set up and registered in both clients with no API key, so my existing subscription login drives every Kali tool call.
- As that user, I want the Kali side's exposure understood and minimized (localhost binding, SSH tunnel for remote access) before I rely on it.
- As that user, I want ctf-agent's real requirements (its own API key, CTFd only, not MCP) stated plainly, with no subscription credential workaround suggested, so I can decide if and when to use it.
- As that user, I want one clear recommendation on which tool to reach for in a given CTF situation.

**Acceptance criteria**:
- **AC-1**: The guide installs CTF-Solver's Kali side (`kali_server.py`, the tool dependencies) and the client side MCP process on the same machine as the AI client, per the user's own choice of same-machine placement.
- **AC-2**: The guide registers CTF-Solver in Claude Code using a local stdio MCP server entry with no API key, and separately in Antigravity using its `mcp_config.json` format, also with no API key.
- **AC-3**: The guide has the Kali server bind to `127.0.0.1` rather than `0.0.0.0`, and shows the SSH tunnel command for the one case that needs remote access, per the user's own choice.
- **AC-4**: The guide names the no-auth command execution risk once, plainly, and ties the localhost-only binding to that risk rather than leaving it as an unexplained instruction.
- **AC-5**: The guide documents ctf-agent as a separate appendix: its own install (`uv sync`, Docker sandbox build, `.env` with a real API key), that it targets CTFd competitions only, and that it is not registered in any MCP client. It does not mention or suggest the subscription token workaround.
- **AC-6**: The guide states one recommended workflow split (CTF-Solver, inside Claude Code or Antigravity, for guided solving day to day; ctf-agent, run separately with its own API key, for unattended multi-model racing against a live CTFd event) and says which to reach for by default.
- **AC-7**: The guide is one markdown file the user can read end to end on Kali, with copyable commands, placed in the project folder.

## Options considered

### Option 1: One guide, CTF-Solver as the MCP path, ctf-agent as a clearly separate appendix (chosen)
Keeps the "no API key, connects to my client" promise honest for the part that can actually deliver it, and still documents the other tool for when the user wants its racing mode and is willing to pay for API usage.

**Pros**:
- Matches what each tool actually is, no invented MCP support.
- One document, easy to follow top to bottom on a fresh Kali box.

**Cons**:
- The two tools don't share a config format or workflow, so the guide has two distinct setup sections rather than one unified one.

### Option 2: Present both as equally "the MCP workflow"
Write the guide as if both plug into Claude Code and Antigravity the same way.

**Pros**:
- Simpler narrative.

**Cons**:
- False: ctf-agent has no MCP server; a reader would hit this wall mid setup. Rejected.

## Decision

**Chosen option**: Option 1. CTF-Solver is the MCP path (no API key, both clients); ctf-agent is a separate, clearly labeled appendix that needs its own real API key and is not wired into either client.

**Implementation skills**: none installed locally cover MCP server setup; this spec and guide are the record.

## Rationale

The user's actual goal, read plainly, is a working no-key MCP setup for day to day CTF work plus clarity on the second tool. Blurring the two would produce a guide that fails on the ctf-agent half the moment the user tries to register it as an MCP server. Keeping them distinct, and refusing the one workaround that would have made ctf-agent falsely fit the "no API key" framing, keeps the guide accurate and keeps this project clear of a credential proxy pattern that is out of bounds regardless of how legitimate the CTF use itself is.

## Guide design

**File**: `F:\Projects\DN\CTF Workflow\docs\guides\mcp-ctf-setup.md`, one document, sections in reading order: recommended workflow first, then CTF-Solver setup (Kali install, Claude Code registration, Antigravity registration, security binding), then the ctf-agent appendix.

**Key invariants**: no step tells the reader to pass an Anthropic/OpenAI/Google key into CTF-Solver's own config (it needs none); no step relays a Claude Code subscription token into ctf-agent or any other process; the Kali server's bind address is `127.0.0.1` in every example command, with the tunnel command shown once for the remote case.

**Critical checks**:
- A fresh Kali box can follow the guide's commands in order and end with CTF-Solver responding to a tool call from Claude Code, verifies **AC-1**, **AC-2**.
- Antigravity's `mcp_config.json` entry uses the same local `command`/`args` shape documented for Claude Desktop in CTF-Solver's own README, adapted to Antigravity's config file, verifies **AC-2**.
- The guide's security note appears before the first command that starts the Kali server, not after, verifies **AC-4**.
- The ctf-agent section never shows a `claude setup-token` or any token-passing step, verifies **AC-5**.

## Build plan

1. Write `docs/guides/mcp-ctf-setup.md` with the sections above, satisfies **AC-1** through **AC-7**.

## Consequences

**Positive**:
- A working, honest, no-API-key MCP setup for the Kali tool surface, in both clients.
- ctf-agent's real cost and scope (API key, CTFd only) is explicit, so it's a choice, not a surprise.

**Negative / tradeoffs**:
- CTF-Solver's command-execution endpoint has no built in auth; localhost-only binding mitigates but does not eliminate the exposure if the machine itself is shared or already compromised.
- ctf-agent remains unusable without ongoing API spend; this guide does not change that.

**Neutral**:
- No new tools beyond what the two repos already require.

## Follow-up

- [ ] If `foxibu/CTF-Solver` ships authentication on its command endpoint in a future release, revisit whether the SSH-tunnel-only guidance can relax.

## References

**Project sources**:
- `docs/scope/scope.md`, feature 2
- Full README reads of `verialabs/ctf-agent` and `foxibu/CTF-Solver`, including `foxibu/CTF-Solver/KALI_TOOLS_INSTALLATION.md` and a partial read of `kali_server.py`
- Web search results for Claude Code MCP configuration (`code.claude.com/docs/en/mcp-configuration`) and Antigravity MCP configuration (`antigravity.google/docs/mcp`)

**Practices & standards**:
- Bind a locally-trusted-only service to `127.0.0.1` and reach it remotely only through an SSH tunnel, rather than exposing it on all interfaces
- Never relay a subscription's own authentication token into an unrelated third party process as a substitute for that process's documented, billed API access
