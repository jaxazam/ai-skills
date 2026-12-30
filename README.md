# ai-skills

Curated collection of agentic skills and best practices for keeping workflows consistent and engineering standards high.

Skills follow the [Agent Skills](https://agentskills.io/specification) format, so they work with any agent that supports it.

## Install

Any supported agent:

```bash
npx skills add jaxazam/ai-skills
```

Claude Code, as a plugin:

```bash
claude plugin marketplace add jaxazam/ai-skills
claude plugin install ai-skills@jaxazam
```

Use one method per agent. Installing both gives you every skill twice.

## Skills

None yet.

## Add a skill

Create `skills/<name>/SKILL.md`:

```markdown
---
name: <name>
description: What the skill does and when to use it.
---

Instructions for the agent.
```

`name` must match the folder name, using lowercase letters, numbers, and hyphens. Put optional supporting files in `scripts/`, `references/`, or `assets/` beside `SKILL.md`, then list the skill above.

## License

[MIT](LICENSE)
