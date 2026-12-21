# a1-automation-architect

A senior AI automation architect and business process consultant skill for OpenCode and Claude-compatible agents.

It investigates business problems, identifies operational inefficiencies, designs commercially valuable automation solutions, and collaborates with the user to implement, test, and deploy reliable automation systems across platforms and technologies.

## Install

### OpenCode

Copy `SKILL.md` into your OpenCode skills directory:

```bash
mkdir -p ~/.config/opencode/skills/a1-automation-architect
cp SKILL.md ~/.config/opencode/skills/a1-automation-architect/SKILL.md
```

On Windows (PowerShell):

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.config\opencode\skills\a1-automation-architect"
Copy-Item SKILL.md "$env:USERPROFILE\.config\opencode\skills\a1-automation-architect\SKILL.md"
```

### Claude Code / other agents

```bash
mkdir -p ~/.claude/skills/a1-automation-architect
cp SKILL.md ~/.claude/skills/a1-automation-architect/SKILL.md
```

Some setups use `~/.agents/skills/<name>/SKILL.md` instead — place the file there if that is how your agent loads skills.

## Use

Once installed, the skill is discovered automatically from its `name` and `description` frontmatter. You can also invoke it directly by name: `/a1-automation-architect`.

The skill is written as behavioural guidance; it contains no code, dependencies, or credentials.
