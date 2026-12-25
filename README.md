# SnowOak 3D assets

[Project instructions](SKILL.md) for generating geometry from a concept image, comparing textures, finishing the asset in Blender and taking the result to Unreal.

Clone this repository into the project's `.agents/skills/asset-3d-colab` folder. The skill describes SnowOak's local working environment and depends on the tools named in the guide. The portable scripts and the installation check live in the [3d-gen skill](https://github.com/brunoniconeves/3d-gen).

## Example prompt

Attach the concept image and paste this, changing the parts in `< >`:

```text
Use the asset-3d-colab skill to turn the attached concept image into a textured 3D asset
for SnowOak.

Asset name: <FrozenLantern>
What it is: <an old iron lantern covered in frost, about 60 cm tall>
Texture: the default recipe (Meshy 4K, using the concept image as reference)

Check the environment first and tell me what is missing. Refine the geometry with Hi3D on
Colab, bake the detail in Blender and show me the before and after stills. Then place the
asset in the test map, send me one in-game shot, stop the Colab session and tell me what it
cost.
```

## Install in other agents

Clone this repository into `.agents/skills/asset-3d-colab` in the project. It is the shared folder read by Codex and
by other agents that follow the Agent Skills format:

    git clone https://github.com/brunoniconeves/asset-3d-colab.git .agents/skills/asset-3d-colab

- **Claude Code** reads `.claude/skills/`: copy `SKILL.md` to `.claude/skills/asset-3d-colab/`. Paths such as
  `scripts/` mentioned in it stay relative to the folder in `.agents/skills/asset-3d-colab`.
- **Agent without skill support:** ask it to "read .agents/skills/asset-3d-colab/SKILL.md and follow it".

## Dependencies

Before the first use, the agent checks each item and guides you through installing whatever is missing: see
"Before using: check the environment" in [SKILL.md](SKILL.md).
