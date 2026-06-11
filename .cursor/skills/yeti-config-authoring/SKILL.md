---
name: yeti-config-authoring
description: Designs Yeti library snapshots as v2 YAML with workspaces and bookmark edge groups. Use when authoring yeti-config, library.yaml, workspace layout, edge groups, or portable Yeti dotfiles.
---

# Yeti config authoring

## Quick start

Produce `version: 2` YAML. Each **workspace** has `name`, optional `theme`, and `bookmarks` (left-rim edge groups). Each bookmark has `name`, optional `icon`, and inline `links` with `url` and optional `title`.

```yaml
version: 2
activeWorkspaceId: work
workspaces:
  - id: work
    name: Work
    bookmarks:
      - name: Today
        icon: ☀️
        links:
          - url: https://linear.app
            title: Linear
          - url: https://github.com
            title: GitHub
shortcuts:
  focusCommandBar: Meta+Shift+k
  cycleWorkspace: Control+Tab
```

Use [`library.yaml`](../../../library.yaml) in this repo as the canonical example.

## Workflow

1. **Interview** — Ask how the user splits context (Work / Personal / projects), which links they open daily, and how they'd cluster them on the left rim.
2. **Map clusters** — One bookmark group per flyout on the left edge. 3–8 links per group is comfortable; split large folders.
3. **Pick themes** — Optional `appliedThemePresetId`: `work`, `personal`, `forest`, `sunset`, `ocean`, `editorial`. Omit theme to inherit defaults on import.
4. **Write YAML** — Array order = flyout order. Duplicate URLs across groups are allowed.
5. **Validate** — Confirm `version: 2`, every workspace has `bookmarks`, every link has `url`. No `catalog`, `linkIds`, or `order` fields.

## Domain terms

| Term | Meaning |
|------|---------|
| Workspace | Named shell context (e.g. Work, Personal) |
| Bookmarks | Portable name for left-rim edge groups in YAML |
| Link | Single URL + optional title |
| Library snapshot | Full portable YAML export |

## Theme presets

`work`, `personal`, `editorial`, `forest`, `sunset`, `ocean` — set `appliedThemePresetId` on the workspace theme object. See example workspaces in `library.yaml`.

## Advanced

- **Focus radio** — optional `focusRadio.stations` with `label`, `kind` (`stream` \| `youtube`), `url`, optional `favorite`. See `yeti-radio.example.yaml`.
- **Shortcuts** — `shortcuts.focusCommandBar`, `shortcuts.cycleWorkspace`.
- **Schema reference** — [ADR 0009](https://github.com/jack-kitto/yeti/blob/main/docs/adr/0009-human-first-snapshot-v2-yaml.md)
