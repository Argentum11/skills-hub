# skills hub

Source of truth for skills, one directory per skill (each containing a `SKILL.md`). Sync them out to wherever an agent reads skills from:

- **Claude Code** reads skills from `~/.claude/skills`
- **Codex** reads skills from `~/.agents/skills`

## Update

Run from the root of this repo. Each command copies every skill directory into the target (leaving this repo's own `README.md` out of the copy).

**Claude Code:**
```sh
mkdir -p ~/.claude/skills && cp -r */ ~/.claude/skills/
```

**Codex:**
```sh
mkdir -p ~/.agents/skills && cp -r */ ~/.agents/skills/
```

## Adding a new skill

Create a new top-level directory containing a `SKILL.md`, then re-run the update commands above.
