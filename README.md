# yeti-config

Example [Yeti](https://github.com/jack-kitto/yeti) library snapshot and agent skills for authoring your own portable YAML config.

## Quick import

In Yeti **settings → Library → Import snapshot URL**:

```
https://raw.githubusercontent.com/jack-kitto/yeti-config/main/library.yaml
```

Or fork this repo and point import at your raw `library.yaml` URL.

1. Open `/home` once to seed IndexedDB (or import replaces the library entirely).
2. Pin `/home` for the full shell; bookmark `/start` as your new-tab URL.

## Files

| File | Purpose |
|------|---------|
| `library.yaml` | v2 library snapshot — Work and Personal workspaces with sample bookmarks |
| `yeti-radio.example.yaml` | BYO focus radio stations (streams and YouTube) |

`library.yaml` uses Yeti snapshot **version 2**: human-editable **bookmarks** (edge groups) with inline links. No link IDs or order keys to manage — array order is display order.

## Author your own config

Install the skills from [`.cursor/skills/`](./.cursor/skills/) into your Cursor or Claude project, then ask your agent to:

- Design workspaces and bookmark layout → outputs `library.yaml`
- Import bookmarks from Chrome, Firefox, or Arc → converts exports to v2 YAML

See each skill's `SKILL.md` for workflows and the v2 schema reference.

### Example session

```
Help me turn my Arc sidebar into a Yeti library.yaml with Work and Personal workspaces.
```

Point the agent at your browser export file and `library.yaml` in this repo as a shape reference.

## Focus radio

Copy `yeti-radio.example.yaml`, edit stations, and merge into your `library.yaml` `focusRadio` section — or add stations in Yeti settings after import.

## Personal generator (maintainer)

`scripts/personal/generate-from-arc-zen.ts` reads local Arc and Zen browser profiles and regenerates YAML. Requires a checkout of the [Yeti app repo](https://github.com/jack-kitto/yeti):

```bash
export YETI_SRC=../quickshell-start   # path to your yeti clone
python3 -m venv /tmp/zenparse && /tmp/zenparse/bin/pip install lz4
npx tsx scripts/personal/generate-from-arc-zen.ts .
```

Paths inside the script are personal — edit before use on your machine.

## Links

- [Yeti app](https://github.com/jack-kitto/yeti)
- [Snapshot v2 format](https://github.com/jack-kitto/yeti/blob/main/docs/adr/0009-human-first-snapshot-v2-yaml.md)
