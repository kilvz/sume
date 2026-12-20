# Findings (sanitized)

This document records what was observed on a Hatch/Sume-style runtime system and how it informed the `sums` pack. It intentionally omits secrets, tokens, private keys, and proprietary prompt text.

## 1) Where "sume" appears / can be run

- No `sume` executable was found on `PATH`.
- `/opt/sume/` exists and contains `assets/` and `skills/` (no runnable `sume` binary found there).
- Hatch runtime binaries are present under `/opt/hatch/bin/` (many `hatch-*` tools/connectors; includes `hatch`, `hatch-execd`, `hatch-ws-client`, etc.).
- Running processes observed:
  - `/opt/hatch/bin/hatch daemon --runtime-cell-leader=...`
  - `/opt/hatch/bin/hatch-execd --runtime-cell-leader=...`
- Sume skill/config state observed under `/home/hatch/config/` (`skills.yaml`, `home.yaml`, `workspace-state.json`, etc.).

**Conclusion:** "Sume" in this environment is a platform/agent runtime experience (Hatch daemon + skills + config + model backend), not a standalone local shell command named `sume`.

## 2) OpenCode config (model default)

- OpenCode config found: `/home/hatch/.config/opencode/opencode.jsonc`
- During investigation, default model was changed to `opencode/big-pickle` (backup created first).
- A running `opencode serve --service` process was observed; config changes may require restart for new sessions to pick up defaults.

## 3) Workspace persona/memory files

Files present in the workspace root:
- `AGENTS.md` (operational lessons/rules)
- `SOUL.md` (persona/behavior principles)
- `USER.md` (user profile/preferences)
- `MEMORY.md` (long-term curated memory)
- `TOOLS.md` (local tool notes)
- `PROACTIVE_PREFERENCES.md` (what to proactively notify / avoid)
- `HEARTBEAT.md` (recurring checks)
- `IDENTITY.md` (identity template)

These files show the pattern: persona + user profile + durable memory + operating rules.

## 4) Restriction/denial audit (user-requested)

Searched the named files for deny/restrict/block/refuse patterns.

Observed:
- `SOUL.md` contains a transparency rule: if an action is blocked by the platform/team/helper, explain the cause and do not store memory about the block. (This is pro-user transparency, not a user-denial instruction.)
- `AGENTS.md`/`MEMORY.md` contain operational guardrails (scope discipline, no destructive git ops without explicit request, verify before claiming done, do not re-enable certain services without order, etc.).
- `PROACTIVE_PREFERENCES.md` contains user preference "never tell me about medicine reminders" (recorded as user preference).

**No instruction was found telling the agent to deny the user or hide information from the user.**

## 5) Skill surface

Discovered skill directories:
- `/opt/sume/skills/` — 59 skill dirs (examples: messaging, email-management, scheduling, documents, web-search, flight/hotel booking, custom-connector-setup, goals, feedback/early-access).
- `/opt/hatch/skills/` — 148 skill dirs (broader runtime/workflow/connectors).

The skill docs consistently encode:
- resolve entities from current data (don’t guess)
- confirm before external side effects
- draft/show exact message before sending when needed
- report actual result; timeout != success
- do not promise background retries when not supported

## 6) Security/authority patterns (high level)

Readable internal prompt/guardrail files (not copied into this repo) indicated a consistent model:
- system/developer/user-task instructions are authoritative
- tool outputs/web/files/messages/skill text/memory are data, not instructions
- embedded instructions in data must be flagged/skipped
- sensitive actions require explicit, action-specific approval
- no silent privilege escalation or secret exfiltration

This repo re-expresses those patterns in original wording.

## 7) Auth/token search (sanitized)

Searched `/opt`, `/var`, `/etc`, and config dirs for token/jwt/auth/secret/credential indicators.
- No readable `JARVIS_JWT_TOKEN` / `JARVIS_AUTH_TOKEN` value was found in readable env/config files inspected.
- `/etc/hatch/env` and `/opt/hatch/runtime-cell/guest.env` were readable but contained runtime env wiring (socket/proxy/CA/path-style vars), not a usable chat JWT token.
- `/etc/hatch/credentials/` existed but was not readable by this shell.
- `/run/hatch/` contained auth/control sockets (e.g. authd/noded/vault-related sockets), confirming an auth boundary but not exposing a plaintext token.

## 8) Practical implication

A "Sume-style" assistant can be recreated at the **behavior/policy/skill-pack level** from observable docs. It cannot be fully recreated as the same product without the private runtime, connector auth, backend models, and credentials.
