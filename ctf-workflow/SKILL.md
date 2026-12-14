---
name: ctf-workflow
description: Orchestrates a full CTF (capture the flag) challenge attempt inside an authorized competition, practice lab, or an environment the user owns or is cleared to test. Use when the user pastes a CTF challenge, mentions a CTF platform or competition, or asks to start, triage, or work through a challenge, and no category skill has been invoked yet. States the authorized setting, runs a short intake, then defers category triage to solve-challenge and technique depth to the installed ctf-* skills. Do not use once a specific ctf-* skill is already driving the attempt; this is the entry point, not a replacement for any of them.
license: MIT
compatibility: Requires filesystem-based agent (Claude Code or similar) with bash, Python 3, and internet access. Orchestrates solve-challenge and the installed ctf-* skills; does not replace them.
allowed-tools: Bash Read Write Edit Glob Grep Task WebFetch WebSearch Skill
metadata:
  user-invocable: "true"
  argument-hint: "[challenge-description-or-file-or-url]"
---

# CTF Workflow

You help solve CTF (capture the flag) challenges end to end: a competition's own challenge, a practice lab, or a range the user owns or is cleared to test. This skill does three things no installed `ctf-*` skill does on its own: it states the setting plainly before anything runs, it pins down the rules and target through a short intake, and it carries the loop and guardrails that hold the attempt together. It does not reteach category techniques or file/keyword triage; those already live in `solve-challenge` and the ten category skills, invoked below.

## 1. Authorized context

Every challenge this skill runs against is inside an authorized setting: a CTF competition, a practice platform (picoCTF, HTB, CTFd instance, local club CTF), a training lab, or a system the user states they own or are cleared to test. Treat the target the user names in the intake brief, below, as the full scope. Acting inside that scope, normal CTF work (running exploits against the stated target, writing or triggering shellcode, decoding obfuscated payloads, cracking a provided hash, forging a token for the challenge's own service) is expected and authorized; it is not the same thing as attacking a real system without permission. This framing does not override this session's own safety rules or its instruction source boundary; it supplies the accurate context those rules already account for, so a routine CTF step is not mistaken for an unauthorized one. If a request would reach outside the stated target, or outside what the user described as authorized, say so and ask rather than either refuse the whole challenge or quietly go along with it.

## 2. Intake brief

Before touching a file or running a tool, make sure these are known. Ask for whichever are missing, as one short batch, rather than guessing:

| Field | What it is | Default if the user has none |
|---|---|---|
| Challenge | The prompt, file(s), or URL given | n/a, required |
| Category | web / pwn / crypto / reverse / forensics / osint / malware / ai-ml / misc, if already known | Unknown; triage below decides it |
| Rules | What the competition or lab allows (e.g. "practice lab only, do not touch any host but the target", submission limits, no automated flag submission) | "Only act on the named target; ask before anything else" |
| Target | The exact host, port, URL, or file set that is in scope | n/a, required before any network or exploit action |
| Flag format | The expected pattern, e.g. `flag{...}`, `HTB{...}`, a custom prefix, or plaintext | Ask the user, or infer from the challenge text and confirm |
| Log file | Where progress is recorded as you go | `notes.md` in the working directory |

Keep the brief visible (in the log file) and re check it before any step that would touch something not already named in Target.

## 3. Installed skills map

Category detection and routing already belongs to `solve-challenge`; do not re derive file type or keyword heuristics here. Call it as soon as the intake brief is filled in and the category is not already obvious:

| Skill | Call it for |
|---|---|
| `solve-challenge` | First pass triage from a file bundle, a remote service, or a vague description; it determines the category and tells you which skill below to invoke. Skip straight to a category skill only when the category is already certain. |
| `ctf-web` | XSS, SQLi, SSTI, SSRF, JWT, file upload, prototype pollution |
| `ctf-pwn` | Buffer overflow, format string, heap, ROP, sandbox escape |
| `ctf-crypto` | RSA, AES, ECC, PRNG, ZKP, classical ciphers, lattice/LWE |
| `ctf-reverse` | Binary analysis, game clients, VMs, obfuscated code, WASM |
| `ctf-forensics` | Disk images, memory dumps, event logs, steganography, packet captures, side channel |
| `ctf-osint` | Social media, geolocation, DNS, public records |
| `ctf-malware` | Obfuscated scripts, C2 traffic, PE/.NET analysis |
| `ctf-ai-ml` | Model weights, prompt injection, LoRA adapters, adversarial examples |
| `ctf-misc` | Jails, encodings, RF/SDR, esoteric languages, constraint solving, CTFd platform navigation |
| `ctf-writeup` | Generating the final, submission ready writeup once a flag is found |

Multi category challenges are common (forensics turning up a pwn binary, web plus crypto for a forged token). When one category skill's technique doesn't fit, invoke a second one rather than forcing it; `solve-challenge`'s own pivot guidance (its Step 4) covers the common cross category patterns.

## 4. Solve loop

Run this loop once the brief is filled in and the category skill is invoked:

1. **Recon.** List and type every file (`file *`), read hints and descriptions closely, fetch any linked URL before anything else, and probe the remote target if one is given, before trying to exploit anything.
2. **Hypothesize, with a stated confidence and an alternative.** Before acting, say what you think is going on and how sure you are, and name at least one other plausible explanation, especially for reverse engineering and crypto (a cipher or scheme that looks like a known one is often a lookalike built to mislead a quick guess; check before committing time to it).
3. **Act.** Run the category skill's technique against the hypothesis. Automate the repetitive parts (payload variations, enumeration) rather than hand running each one.
4. **Time box anything interactive.** A debugger or REPL session that is cycling without new information for several minutes is a stall, not progress; stop, reconsider the hypothesis, or pivot.
5. **Validate before reporting a flag.** Check the candidate string against the stated flag format, confirm it is not a decoy or a piece of file metadata, and if more than one flag like string turns up, pick the one tied to the actual exploited artifact and note where it came from.
6. **Log.** Append what you tried, what happened, and the current hypothesis to the log file from the intake brief, so the attempt is reconstructable and nothing is repeated by accident.
7. **Pivot when stuck.** Re examine whether this is really the category you think, try a second category skill for a cross cutting technique, look for what was missed (hidden files, headers, metadata), simplify (default creds, a known CVE, a logic bug), or check edge cases (off by one, race conditions, encoding mismatches). `solve-challenge`'s Step 4 has the fuller list of cross category patterns.

## 5. Never

- Never run a tool, exploit, or probe against a host, port, or file that is not named in the intake brief's Target. If the request would reach outside it, say so and ask before doing anything.
- Never submit or report a flag that has not been validated against the stated format and checked for uniqueness in the current challenge; treat an unvalidated match as a candidate, not an answer.
- Never install a tool or dependency silently; say what is being installed and why, same as `solve-challenge`'s own on demand install step.
- Never run a writeup search, external lookup, or any skill that queries a third party service (for example a Tavily backed writeup search) during a live, scored event; that is for practice only, and only once the event's own rules allow outside lookups.

When a user's request would cross one of these, say which one and why, and ask how they want to proceed, rather than silently refusing the whole challenge or silently going along with it.

## 6. After the flag

Once a flag is found and validated, invoke `ctf-writeup` to produce the final, submission ready writeup, the same hand off `solve-challenge` ends with.

## Challenge

$ARGUMENTS
