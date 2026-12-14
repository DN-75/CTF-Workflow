# Scope: CTF Workflow

An Agent Skill that guides Claude through solving CTF (capture the flag) challenges end to end, inside controlled and authorized competition environments, while cutting down on refusals that do not fit a CTF context. It routes to the category skills already installed (ctf-crypto, ctf-pwn, ctf-web, ctf-reverse, ctf-forensics, ctf-malware, ctf-osint, ctf-ai-ml, ctf-misc, ctf-writeup, solve-challenge) instead of duplicating their content.

**Build approach:** Skateboard (ship the thinnest usable whole first, then grow it).
**Workflow:** Prototype (draft the skill and self check it against the source material; no formal verify or test pass needed for a skill file).

_These are recommendations to keep the build orderly, not requirements._

## At a glance

| # | Feature | Phase | Status |
|---|---------|-------|--------|
| 1 | CTF workflow orchestrator skill | Slice 1 | done |
| 2 | MCP setup guide: CTF-Solver + ctf-agent on Kali | Slice 2 | done |

## Slice 1: Orchestrator skill

### 1. CTF workflow orchestrator skill
One skill (`ctf-workflow`) that: frames the controlled, authorized competition context up front so Claude does not refuse normal CTF actions; defers triage and category routing to the installed `solve-challenge` skill; carries a repeatable solve loop (recon, hypothesize, try, validate, log, pivot) and a short intake brief and never list.
**Done when:** the skill states the authorized controlled environment framing once up front, runs an intake brief, defers triage to `solve-challenge`, gives a concrete step by step solve loop, and carries a never list.
- [x] Design it (spec): `/architect CTF workflow orchestrator skill`
- [x] Build it: `/develop CTF workflow orchestrator skill`
   - [x] Write `ctf-workflow/SKILL.md` with the six sections (authorized context, intake, installed skills map, solve loop, never list, writeup hand off)
Spec 0001 · code in `.claude/skills/ctf-workflow/`

## Slice 2: MCP setup guide

### 2. MCP setup guide: CTF-Solver + ctf-agent on Kali
A markdown guide for Kali Linux: set up `foxibu/CTF-Solver` as the real MCP server (no API key needed, exposes 55+ Kali tools to whichever client is signed in), connect it to Claude Code and to Antigravity, bind it to localhost with an SSH tunnel for remote access, and document `verialabs/ctf-agent` as a separate standalone appendix (needs its own real Anthropic/OpenAI/Google API key, not an MCP server, targets CTFd competitions only). States the recommended two-workflow split: CTF-Solver for guided, tool-assisted solving inside your existing Claude Code / Antigravity session; ctf-agent for unattended multi-model racing against a CTFd event when you have API budget.
**Done when:** the guide gets CTF-Solver running on Kali and registered in both Claude Code and Antigravity with no API key, states the localhost-only / SSH-tunnel binding, and documents ctf-agent's separate setup and real API key requirement without suggesting any subscription-credential workaround.
- [x] Design it (spec): `/architect MCP setup guide`
- [x] Build it: `/develop MCP setup guide`
   - [x] Write the guide: Kali install for CTF-Solver, Claude Code registration, Antigravity registration, security binding, ctf-agent appendix
Spec 0002

## Legend

**needs a decision** = run `/architect` first. **Next step** = the first unticked box.
