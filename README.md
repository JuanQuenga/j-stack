<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" alt="j-stack" width="100%">
  </picture>
</p>

<p align="center">
  <a href="#install"><img src="https://img.shields.io/badge/install-npx%20skills%20add-c8102e?style=flat-square" alt="Install"></a>
  <img src="https://img.shields.io/badge/skills-1-141414?style=flat-square" alt="1 skill">
  <img src="https://img.shields.io/badge/works%20with-Claude%20Code%20·%20Codex%20·%20Cursor-141414?style=flat-square" alt="Works with Claude Code, Codex and Cursor">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-141414?style=flat-square" alt="MIT license"></a>
</p>

<p align="center">
  Skills that teach coding agents to do long, measured work, learned from runs that actually shipped.
</p>

---

## Install

**Any agent** (Claude Code, Codex, Cursor and more). It asks which agents to install for:

```sh
npx skills add JuanQuenga/j-stack
```

**Claude Code plugin**, which also gets updates:

```text
/plugin install j-stack --marketplace JuanQuenga/j-stack
```

<details>
<summary>By hand</summary>

```sh
git clone https://github.com/JuanQuenga/j-stack.git
cp -R j-stack/skills/car-replica ~/.claude/skills/   # Claude Code
cp -R j-stack/skills/car-replica ~/.agents/skills/   # Codex and others
```

</details>

## Skills

### 🏎️ [`car-replica`](skills/car-replica/SKILL.md)

<a href="https://github.com/JuanQuenga/chrysler-300c-srt8">
  <img src="https://raw.githubusercontent.com/JuanQuenga/autometrology/main/docs/images/oblique.jpg" alt="A photo of a silver Chrysler 300 beside the 2010 SRT8 model rendered from the same solved camera" width="100%">
</a>

Builds a photo-accurate 3D replica of a real car. It solves each photo's camera first, then builds the body as code from continuous character lines. Every round it renders the model from every camera, next to the photo it should match, until the two agree.

```text
Use the car-replica skill to build a 2015 Dodge Charger SRT 392. My photos are in ./photos.
```

| | |
|---|---|
| **Needs** | Python 3.10+, Blender, the [autometrology](https://github.com/JuanQuenga/autometrology) CLI |
| **Delivers** | `.glb` + source scripts, comparison gallery, `verify` report, offline viewer |
| **Built from** | The [2010 Chrysler 300C SRT8](https://github.com/JuanQuenga/chrysler-300c-srt8) build: 10 rounds, 130+ matched views |
| **Extras** | [`lessons.md`](skills/car-replica/references/lessons.md): the build's failure modes, with numbers · [`round-review.md`](skills/car-replica/references/round-review.md): how to critique and score a round |

## How these skills are written

- **One rule up top, then why.** An agent that knows the reason handles the case the rules didn't list.
- **Every instruction carries its reason.** A bare rule gets followed literally or skipped; a rule with a cause gets applied.
- **Taken from real runs.** Rules come from mistakes a long agent run actually made, with numbers, not from how the work usually goes.
- **Short at the top level.** `SKILL.md` stays readable in one pass. Detail moves to `references/`, which the agent loads only when needed.
- **Built on other skills, not copies of them.** A skill points to the skill that owns a method instead of restating it.

## Layout

```text
.claude-plugin/        plugin + marketplace manifests
assets/                banner
skills/
  car-replica/
    SKILL.md           the skill the agent loads
    references/        detail, loaded on demand
```

To add a skill, create `skills/<name>/SKILL.md` with `name` and `description` frontmatter, then push. Anyone who installed j-stack gets it by running the install again.

## License

[MIT](LICENSE) © Juan Quenga.

The `car-replica` preview image comes from [autometrology](https://github.com/JuanQuenga/autometrology/blob/main/CREDITS.md): photo by OWS Photography, render by Juan Quenga, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
