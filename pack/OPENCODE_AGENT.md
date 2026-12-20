# Use with OpenCode

This pack is designed to be used as an agent instruction set in OpenCode.

## Minimal setup

1. Put this repo (or `pack/`) somewhere stable in your workspace.
2. Create an agent instruction file that includes:
   - `pack/SYSTEM_PROMPT.md`
   - `pack/SECURITY_POLICY.md`
   - your workspace memory files (`SOUL.md`, `USER.md`, `MEMORY.md`, etc.)
3. Set your OpenCode default model in `~/.config/opencode/opencode.jsonc`:

```jsonc
{
  "model": "opencode/big-pickle"
}
```

## Suggested AGENTS.md snippet

```md
# Agent instructions
- Follow pack/SYSTEM_PROMPT.md
- Follow pack/SECURITY_POLICY.md
- Read MEMORY.md / USER.md / TOOLS.md before acting when relevant
- Load only the specific skill file needed for the task
- Ask before external side effects
```

## Notes

- OpenCode config in this environment was found at `/home/hatch/.config/opencode/opencode.jsonc`.
- Changing the config file does not necessarily hot-reload an already-running `opencode serve` process.
- Keep secrets out of config committed to git; use environment/secret stores.
