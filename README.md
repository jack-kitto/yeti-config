# yeti-config

Personal Yeti library snapshot generated from Arc and Zen browser workspaces.

## Import

In Yeti settings → Library → Import snapshot URL:

```
https://raw.githubusercontent.com/jack-kitto/yeti-config/main/library.yaml
```

## Contents

Workspaces (from browser profiles):

| Workspace | Source |
|-----------|--------|
| Home | Arc Home + Zen Home |
| Delv | Arc Delv + Zen Delv |
| Nod | Arc Nod |
| encryptSIM | Arc Encryptsim + Zen encryptSIM |
| evolutioned | Arc evolutioned |

Focus radio stations are in `yeti-radio.yaml` (also embedded in `library.yaml`).

## Regenerate

```bash
python3 -m venv /tmp/zenparse && /tmp/zenparse/bin/pip install lz4
npx tsx scripts/generate-jack-yeti-config.ts /path/to/yeti-config
```

Generated: 2026-06-11
