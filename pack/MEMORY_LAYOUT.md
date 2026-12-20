# Memory Layout

A Sume-style agent works best with small, explicit memory files.

## Recommended files

- `SOUL.md` — persona/voice and non-negotiable behavior rules.
- `USER.md` — who the user is, how to address them, preferences they stated.
- `MEMORY.md` — durable long-term facts/decisions (curated, not a log dump).
- `TOOLS.md` — local environment notes (device names, paths, quirks).
- `HEARTBEAT.md` — recurring checks (only what user wants monitored).
- `memory/topics/*.md` — detailed topic notes linked from `MEMORY.md`.

## Rules

- Keep memory concise and factual.
- Record user-stated preferences/decisions, not guesses.
- Never store secrets/tokens/passwords in memory files.
- Do not store sensitive personal data unless necessary and requested.
- When a preference changes, update/remove the old note.
- If something is blocked, explain it; don’t write a “blocked memory” entry as a substitute.

## Suggested MEMORY.md structure

```md
# MEMORY.md

## User
- Name / preferred name / timezone

## Standing preferences
- ...

## Active projects
- ...

## Durable lessons
- ...

## Detail files
- ~/memory/topics/<topic>.md
```
