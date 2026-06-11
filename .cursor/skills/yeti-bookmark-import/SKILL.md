---
name: yeti-bookmark-import
description: Imports browser bookmarks from Chrome, Firefox, or Arc exports into Yeti v2 library.yaml. Use when converting bookmarks HTML, places.sqlite export, Arc sidebar JSON, or migrating browser profiles to Yeti.
---

# Yeti bookmark import

## Quick start

Read the user's browser export, group links into workspaces and bookmark clusters, output `version: 2` YAML. Follow the **yeti-config-authoring** shape; use [`library.yaml`](../../../library.yaml) as reference.

## Export sources

| Browser | Export | Notes |
|---------|--------|-------|
| Chrome | Bookmarks → Bookmark Manager → ⋮ → Export bookmarks | HTML `<DL>` nested folders |
| Firefox | `places.sqlite` or backup JSON | Use `moz_bookmarks` tree or exported HTML |
| Arc | `~/Library/Application Support/Arc/StorableSidebar.json` (macOS) | Spaces → pinned containers → folder/tab tree |

## Workflow

1. **Locate export** — Ask which browser and get the file path or pasted content.
2. **Parse tree** — Walk folders; leaf nodes are `{ title, url }`. Skip `chrome://`, `about:`, empty URLs.
3. **Plan workspaces** — Map browser profiles/spaces/top folders to Yeti workspaces (e.g. Arc space → workspace).
4. **Map folders → bookmarks** — Each sidebar folder becomes one bookmark group (`name` = folder title). Flatten single-link folders into a shared group if needed.
5. **Emit YAML** — One `workspaces[]` entry per context. Inline links; no generated IDs.
6. **Review** — Show workspace summary table; offer to trim duplicates or merge small groups.

## Arc sidebar parsing

`StorableSidebar.json` uses interleaved id/object arrays in `sidebar.containers[1].items`. Build parent→children map via `parentID`. Spaces list `containerIDs[1]` as pinned root per space.

## Chrome HTML parsing

Nested `<DL><DT><H3>` folders and `<DT><A HREF="...">` links. Decode entities in titles and URLs.

## Output checklist

- [ ] `version: 2`
- [ ] Sensible workspace names
- [ ] Every link has `url` (https preferred)
- [ ] Groups sized for left-rim flyouts (roughly 3–12 links)
- [ ] `activeWorkspaceId` set to the primary workspace
- [ ] Default `shortcuts` block included

## After import

User imports via Yeti settings URL or `:import` with a raw GitHub URL. Remind them to open `/home` once if starting fresh.
