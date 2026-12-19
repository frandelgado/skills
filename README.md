# skills

<p align="center">
  <img src="assets/kodiak-bear.jpg" alt="A Kodiak bear sitting in a meadow, waving" width="360">
</p>

Personal [Claude Code](https://claude.com/claude-code) skills, packaged as the `kodiak` plugin.

## Install

Add this repo as a plugin marketplace, then install the plugin:

```
/plugin marketplace add <path-or-git-url-to-this-repo>
/plugin install kodiak@kodiak
```

Skills are then available as `kodiak:<skill-name>`.

## Skills

| Skill | Description |
| --- | --- |
| [`system-design-interview`](skills/system-design-interview/SKILL.md) | Runs a 45-minute mock system design interview, evaluated at senior level. You draw on an Excalidraw board; Claude reads the board each turn, keeps time, and gives feedback at the end. |

## Layout

```
.claude-plugin/
  marketplace.json   # marketplace definition
  plugin.json        # plugin metadata
skills/
  <skill-name>/
    SKILL.md         # skill instructions + frontmatter (name, description)
```

## Adding a skill

1. Create `skills/<skill-name>/SKILL.md` with `name` and `description` frontmatter.
2. Add a row to the table above.
3. Bump `version` in `.claude-plugin/plugin.json`.
