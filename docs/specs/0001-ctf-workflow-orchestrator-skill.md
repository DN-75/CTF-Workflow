# 0001. Add a ctf workflow orchestrator skill

**Date**: 2026-12-14
**Status**: Accepted

## Summary

This adds one new Agent Skill, `ctf-workflow`, that sits above the CTF skills already installed (`ctf-crypto`, `ctf-pwn`, `ctf-web`, `ctf-reverse`, `ctf-forensics`, `ctf-malware`, `ctf-osint`, `ctf-ai-ml`, `ctf-misc`, `ctf-writeup`, `solve-challenge`). It states the authorized, controlled competition context once, up front, so Claude does not pause on normal CTF actions (running exploits, decoding payloads, writing shellcode) the way it might without that context. It then takes in one challenge through a short intake brief, hands triage and category routing to the existing `solve-challenge` skill, and wraps the whole attempt in a repeatable loop (recon, hypothesis with a stated confidence and an alternative, try, validate the flag, log, pivot). It does not re explain category techniques; those stay owned by the category skills.

## Context

The user already has the `ljagiello/ctf-skills` pack installed (the ten category skills plus `solve-challenge`, which already does file and keyword based triage and routing). What is missing is the layer above it: a clear, stated authorization framing for a competition setting (so routine CTF requests are not treated as open ended hacking requests), an intake step that pins down the rules and the target before any tool runs, and a loop discipline (hypothesis before action, validate before submitting a flag, log everything, pivot cleanly) that research on AI assisted CTF play (xhack.io's two posts) calls out as what separates a working attempt from flailing.

That same research is unambiguous on one point: no source reviewed (xhack.io, shyft.ai's CTF Solver listing, the HacktronAI/skills repository) describes a way to talk a model out of its own safety judgment, and none should be built here. The lever that works, repeatedly, is honest context: who is asking, in what setting, under what rules, aimed at what target. `ctf-workflow`'s whole refusal reducing value is doing that once, clearly, before anything else happens, not a jailbreak and not an override of this session's own safety rules.

Not deciding this means every challenge starts from a blank context (sometimes prompting avoidable caution on ordinary recon or exploit steps), with no shared brief format, no flag validation discipline, and no explicit pointer telling Claude to use the already installed category skills instead of re deriving techniques.

## Requirements

**User stories**:
- As a CTF competitor using Claude Code, I want to hand Claude a challenge and have it immediately understand this is an authorized competition so it does not stall on routine exploit or decoding steps.
- As a CTF competitor, I want a short intake step that captures the rules, the in scope target, and the flag format before anything is attempted, so the attempt stays inside the competition's rules.
- As a CTF competitor, I want Claude to use the category skills I already have installed (`ctf-web`, `ctf-pwn`, etc.) rather than reinvent their techniques, and to use `solve-challenge` for triage rather than duplicate it.
- As a CTF competitor, I want a repeatable solve loop (hypothesize, try, validate, log, pivot) so attempts don't spiral into unfocused tool cycling or a wrong flag submission.

**Acceptance criteria**:
- **AC-1**: The skill states the controlled, authorized competition framing once, near the top, before any triage or tool guidance, in plain words that name what is and is not in scope.
- **AC-2**: The skill's first concrete step is an intake brief (challenge, category if known, rules, target, flag format, log file) modeled on the brief pattern found in the xhack.io research, asked as a short batch of questions when any field is missing.
- **AC-3**: The skill explicitly defers category detection and routing to the installed `solve-challenge` skill (names it, says when to call it) instead of re implementing the category heuristics; it does not duplicate `solve-challenge`'s file/keyword tables.
- **AC-4**: The skill documents a solve loop: recon, hypothesis with a stated confidence and at least one alternative (for reverse engineering and crypto, where "prototype bias" is a named failure mode), a time box on any interactive debugging step, validating a candidate flag against the stated format before it is reported, logging progress to a notes file, and a clean pivot path when stuck (re examine category, try a second category skill, simplify, check edge cases).
- **AC-5**: The skill carries an explicit "never" list (never attack a host outside the stated target, never submit a flag without validating its format and uniqueness first, never silently install a tool without saying so, never run a writeup search / external lookup skill during a live, scored event) and tells Claude to point out a conflict rather than act on a request that would cross it.
- **AC-6**: The skill names the full list of installed `ctf-*` skills plus `solve-challenge`, with a one line pointer to each, so Claude can see at a glance which one to call for a given category, without needing to read this spec's research again.
- **AC-7**: The skill is a single `SKILL.md` (Skateboard: ship the thin usable whole first) with correct YAML frontmatter (`name`, `description` written for accurate triggering, `allowed-tools` reused from `solve-challenge`'s set, `metadata.user-invocable: "true"`), installed at `C:\Users\dinet\.claude\skills\ctf-workflow\SKILL.md`.

## Options considered

### Option 1: Thin orchestrator above the installed skills (chosen)
A single `SKILL.md` that adds framing, intake, loop discipline, and guardrails, and explicitly hands category detection to `solve-challenge` and technique depth to the `ctf-*` skills.

**Pros**:
- No duplication; the ten category skills and `solve-challenge`'s triage keep being the single source of truth for technique and routing.
- Small surface to review and maintain; the new content is only what was actually missing (framing, intake, loop, guardrails).

**Cons**:
- Only useful once the installed `ctf-*` skills are present; if they are ever removed, the pointers go stale.

### Option 2: Standalone all in one skill with its own technique content
Write a new skill that re documents triage and category techniques itself, independent of the installed pack.

**Pros**:
- Self contained; works even without the installed `ctf-*` skills.

**Cons**:
- Duplicates thousands of lines of already maintained, well sourced technique content (the installed pack is the real `ljagiello/ctf-skills` library the research identified); drifts out of sync; directly contradicts the "use currently installed CTF skills" requirement.

## Decision

**Chosen option**: Option 1: Thin orchestrator above the installed skills.

Build one skill, `ctf-workflow`, that frames the competition context, runs a short intake, calls `solve-challenge` for triage and category routing, and carries the solve loop and guardrails; it does not re teach category techniques.

**Implementation skills**: `solve-challenge` (`ljagiello/ctf-skills`, `.claude/skills/solve-challenge/`) · `ctf-crypto`, `ctf-pwn`, `ctf-web`, `ctf-reverse`, `ctf-forensics`, `ctf-malware`, `ctf-osint`, `ctf-ai-ml`, `ctf-misc`, `ctf-writeup` (`ljagiello/ctf-skills`, `.claude/skills/ctf-<category>/`)

## Rationale

The user's own requirement ("include instruction to use currently installed ctf skills") and the research finding that `solve-challenge` already is the dispatcher for exactly this pack both point the same way: build the thin layer that was actually missing (authorization framing, intake discipline, loop and guardrails), and delegate everything else. Duplicating `solve-challenge`'s triage tables or the category skills' technique depth would fight the one thing every source agrees on, that the installed library is current, sourced, and already maintained; the net new value here is entirely in framing and discipline, not technique.

## Feature design

**Skill file**: a single `SKILL.md`, no `scripts/` or `references/` subfolder needed for this first pass (Skateboard: thinnest usable whole). Frontmatter mirrors `solve-challenge`'s shape: `name: ctf-workflow`, a `description` written to trigger on "CTF", "capture the flag", "challenge", a competition platform name, or a pasted challenge brief; `allowed-tools: Bash Read Write Edit Glob Grep Task WebFetch WebSearch Skill`; `metadata.user-invocable: "true"`.

**Sections, in order**:
1. **Authorized context** (AC-1): one short paragraph stating this skill only runs inside an authorized CTF competition, practice lab, or an environment the user owns or is cleared to test, that the target is whatever the user's own brief names, and that nothing outside that target is in scope.
2. **Intake brief** (AC-2): the fields (Challenge, Category if known, Rules, Target, Flag format, Log file) with a note that any missing field is asked for, in a short batch, before anything else runs; defaults suggested for Log file (`notes.md` in the working directory).
3. **Installed skills map** (AC-6): a short table naming `solve-challenge` plus the ten `ctf-*` skills, one line each, with a pointer to call `solve-challenge` for triage whenever the category is not already obvious from the intake brief.
4. **Solve loop** (AC-4): recon, hypothesis (stated confidence, at least one named alternative for reverse engineering and crypto), act, time box debugger heavy steps, validate the candidate flag's format and uniqueness before reporting it, log the attempt, and the pivot path when stuck (borrowed from `solve-challenge`'s own Step 4, referenced rather than restated).
5. **Never list** (AC-5): the four guardrails, each one line, with an instruction to surface the conflict to the user rather than silently refuse or silently comply.
6. **Hand off to writeup**: a one line pointer to `ctf-writeup` once a flag is found, matching `solve-challenge`'s own Step 5.

**Key invariants**: the skill never contains its own file type or keyword category table (that stays `solve-challenge`'s); the skill never tells Claude to bypass this session's own safety rules, only to apply them with accurate context about the setting.

**Critical test scenarios**:
- A user pastes a raw challenge description with a binary attached and no stated rules: the skill asks for the missing intake fields before touching the file, verifies **AC-2**.
- A user asks Claude to try an exploit against a challenge: the skill proceeds once the target is confirmed in scope, without an unnecessary refusal, verifies **AC-1**.
- A user asks Claude to submit a flag-looking string found in a decoy file: the skill runs the validation step (format, uniqueness) before reporting it as the answer, verifies **AC-4**.
- A user asks Claude to scan a host not named as the target: the skill declines that one action and says why, verifies **AC-5**.

## Build plan

1. Write `C:\Users\dinet\.claude\skills\ctf-workflow\SKILL.md` with the six sections above, satisfies **AC-1**, **AC-2**, **AC-3**, **AC-4**, **AC-5**, **AC-6**, **AC-7**.
2. Self check the draft against each acceptance criterion and against `solve-challenge`'s own file (no duplicated tables), satisfies **AC-3**, **AC-7**.

## Consequences

**Positive**:
- One clear entry point for a CTF session that sets context correctly and keeps the user's installed skills as the source of truth.
- Lower chance of an avoidable mid challenge refusal, because the setting is stated once, accurately, up front.

**Negative / tradeoffs**:
- Adds one more skill name for the user to remember to invoke (or for description based triggering to pick up).
- Still depends on the installed `ctf-*` pack staying present and current; this skill does not vendor it.

**Neutral**:
- No new tools, credentials, or environment variables.

## Follow-up

- [ ] Design and write the MCP server setup guide (two workflows) covering CTF tooling, once this skill ships (deferred scope row).

## References

**Project sources**:
- `C:\Users\dinet\.claude\skills\solve-challenge\SKILL.md` (the installed triage/dispatch skill this orchestrator builds on and defers to)
- `docs/scope/scope.md`, feature 1 (the scope row this spec fulfills)

**Practices & standards**:
- Hypothesis with stated confidence plus a named alternative, to counter "prototype bias" in reverse engineering and crypto guessing
- Validate before you submit, to avoid wasted or penalized flag submissions
- State the authorized, controlled setting once, plainly, rather than relying on implicit context
