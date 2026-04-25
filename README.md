# Excalidraw Diagram Skill

An AgentSkill for creating Excalidraw diagrams that make visual arguments: workflows, architectures, protocols, systems, and concepts.

## Install

Clone or copy this folder into your agent skills directory:

```bash
git clone https://github.com/hobson-redbricklabs/excalidraw-diagram-skill.git excalidraw-diagram
```

The required entrypoint is `SKILL.md`. Reference files and renderer utilities live in `references/`.

## Render locally

```bash
cd excalidraw-diagram/references
uv run python render_excalidraw.py ../example.excalidraw --output ../example.png
```

Customize brand/style in `references/color-palette.md`.
