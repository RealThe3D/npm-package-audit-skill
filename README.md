# NPM Package Audit Skill

This is a Claude Code (or any Agent) skill that checks if your NPM package is compliant with [JSR standards](https://jsr.io/docs/scoring).

## Why use this skill?

It helps developers installing your NPM packages understand your package better by improving documentation and best practices.

## How to install

Git clone this project:

```bash
git clone https://github.com/RealThe3D/npm-package-audit-skill
```

Copy the skill into your project:

```bash
cp -r ./npm-package-audit-skill/.claude/skills/npm-package-audit path/to/[PROJECT_NAME]/[AGENT_SKILL_DIRECTORY]
```

The skill can also be installed globally.

Your agent skill directory is different dependent on your agent.

For Claude Code, it's

`.claude/skills`
