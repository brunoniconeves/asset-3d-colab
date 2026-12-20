# Assets 3D do SnowOak

[Instruções do projeto](SKILL.md) para gerar geometria a partir de uma imagem de conceito, comparar texturas, fazer o acabamento no Blender e levar o resultado à Unreal.

Clone este repositório na pasta `.agents/skills/asset-3d-colab` do projeto. A skill descreve o ambiente de trabalho local do SnowOak e depende das ferramentas citadas no guia. Os scripts portáteis e o diagnóstico de instalação ficam na [skill 3d-gen](https://github.com/brunoniconeves/3d-gen).

## Instalar em outros agentes

Clone este repositório em `.agents/skills/asset-3d-colab` no projeto. É a pasta comum lida pelo Codex e por
outros agentes que seguem o formato Agent Skills:

    git clone https://github.com/brunoniconeves/asset-3d-colab.git .agents/skills/asset-3d-colab

- **Claude Code** lê `.claude/skills/`: copie o `SKILL.md` para `.claude/skills/asset-3d-colab/`. Caminhos como
  `scripts/` citados nele continuam relativos à pasta em `.agents/skills/asset-3d-colab`.
- **Agente sem suporte a skills:** peça "leia .agents/skills/asset-3d-colab/SKILL.md e siga".

## Dependências

Antes do primeiro uso, o agente confere cada item e guia a instalação do que faltar: veja
"Before using: check the environment" no [SKILL.md](SKILL.md).
