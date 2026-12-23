# j-stack

Juan Quenga's agent skills.

| Skill | What it does |
| --- | --- |
| [car-replica](skills/car-replica/SKILL.md) | Builds an accurate 3D replica of a real car from photos with [autometrology](https://github.com/JuanQuenga/autometrology) |

## Install

One command, for Claude Code, Codex, Cursor and other agents. It asks which agents to install for:

```sh
npx skills add JuanQuenga/j-stack
```

`bunx skills add JuanQuenga/j-stack` works too. Or copy a skill folder by hand:

```sh
git clone https://github.com/JuanQuenga/j-stack.git
cp -R j-stack/skills/car-replica ~/.claude/skills/   # Claude Code
cp -R j-stack/skills/car-replica ~/.agents/skills/   # Codex and others
```

Then ask your agent, for example: "Use the car-replica skill to build a 2015 Dodge Charger SRT 392."
