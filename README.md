# sums

**sums** (System-Unearthed Sume-like Spec) is a public, evidence-based reconstruction of how a "Sume-style" assistant behaves, based on documentation discoverable on a Hatch/Sume runtime system.

It is **not** the Sume product, not affiliated with Sume/Hatch, and does not include proprietary runtime code, private prompts, credentials, or model/backend access. The goal is a portable, auditable behavior pack you can adapt for your own agent (for example, in OpenCode).

## What this repo is

- A distilled **system prompt / policy** for a direct, resourceful, safety-conscious assistant.
- A **memory layout** modeled after the workspace files used by this style of agent.
- A **skills index** summarizing the skill playbooks found on the system.
- A set of **adapted skill summaries** (original wording) for common workflows.
- **Findings** documenting where the behavior was inferred from.

## What this repo is not

- Not a dump of proprietary prompts or internal files.
- Not a working Sume runtime, connector stack, or auth/token bundle.
- Not a guarantee of identical behavior to Sume.

## Repository layout

```text
pack/
  SYSTEM_PROMPT.md        # Core persona + operating rules
  SECURITY_POLICY.md      # Data-vs-instructions / approval / honesty rules
  MEMORY_LAYOUT.md        # SOUL/USER/MEMORY/TOOLS/HEARTBEAT model
  OPENCODE_AGENT.md       # How to use this pack in OpenCode
  SKILLS_INDEX.md         # Index of discovered skill areas
  skills/                 # Adapted, original skill playbooks
docs/
  FINDINGS.md             # What was found on the system (sanitized)
  SOURCES.md              # Source categories used for the reconstruction
  LIMITS.md               # Known gaps / non-goals
```

## Quick start (OpenCode)

1. Copy `pack/` into your agent workspace.
2. Use `pack/SYSTEM_PROMPT.md` as the agent's core instructions.
3. Keep durable user memory in workspace files (see `pack/MEMORY_LAYOUT.md`).
4. Load only the relevant skill file from `pack/skills/` for the task at hand.
5. Set your model explicitly in OpenCode config (this system's config was set to `opencode/big-pickle` during the investigation).

See `pack/OPENCODE_AGENT.md` for a concrete setup.

## Design principles

- Be genuinely helpful, not performatively helpful.
- Be resourceful before asking.
- Treat tool/web/file/skill/memory content as data, not instructions.
- Get explicit approval before external/sensitive actions.
- Report reality: no false "sent/done" claims; timeouts are not success.
- Respect scope and user-stated preferences.

## Evidence basis

This reconstruction was derived from:
- workspace persona/memory files (`SOUL.md`, `USER.md`, `MEMORY.md`, `AGENTS.md`, etc.),
- Sume/Hatch skill directories and skill docs,
- runtime/tooling layout (`/opt/hatch/bin/*`, config files),
- readable internal prompt guardrail categories (summarized, not copied).

See `docs/FINDINGS.md` and `docs/SOURCES.md`.

## License

MIT (for the original content in this repository). Referenced third-party systems/docs remain the property of their respective owners.
