# Scope: CTF Workflow

An Agent Skill that guides Claude through solving CTF (capture the flag) challenges end to end, inside controlled and authorized competition environments, while cutting down on refusals that do not fit a CTF context. It routes to the category skills already installed (ctf-crypto, ctf-pwn, ctf-web, ctf-reverse, ctf-forensics, ctf-malware, ctf-osint, ctf-ai-ml, ctf-misc, ctf-writeup, solve-challenge) instead of duplicating their content.

**Build approach:** Skateboard (ship the thinnest usable whole first, then grow it).
**Workflow:** Prototype (draft the skill and self check it against the source material; no formal verify or test pass needed for a skill file).

_These are recommendations to keep the build orderly, not requirements._

## At a glance

| # | Feature | Phase | Status |
|---|---------|-------|--------|
| 1 | CTF workflow orchestrator skill | Slice 1 | done |
| 2 | MCP setup guide (two workflows) | Deferred | planned |

## Slice 1: Orchestrator skill

### 1. CTF workflow orchestrator skill
One skill (`ctf-workflow`) that: frames the controlled, authorized competition context up front so Claude does not refuse normal CTF actions; defers triage and category routing to the installed `solve-challenge` skill; carries a repeatable solve loop (recon, hypothesize, try, validate, log, pivot) and a short intake brief and never list.
**Done when:** the skill states the authorized controlled environment framing once up front, runs an intake brief, defers triage to `solve-challenge`, gives a concrete step by step solve loop, and carries a never list.
- [x] Design it (spec): `/architect CTF workflow orchestrator skill`
- [x] Build it: `/develop CTF workflow orchestrator skill`
   - [x] Write `ctf-workflow/SKILL.md` with the six sections (authorized context, intake, installed skills map, solve loop, never list, writeup hand off)
Spec 0001 · code in `.claude/skills/ctf-workflow/`

## Deferred
Out of scope for this pass, kept so the plan stays honest.
- **MCP setup guide (two workflows)**: a markdown guide for setting up two different MCP server workflows for CTF work · needs a decision (picked up after the skill ships)

## Legend

**needs a decision** = run `/architect` first. **Next step** = the first unticked box.
