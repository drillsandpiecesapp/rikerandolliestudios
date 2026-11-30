# Working rules

- Use the fewest tokens possible on every request. Search before reading, read only the lines needed, make small targeted edits (never rewrite whole files), skip subagents and full audits unless asked, keep replies short, and verify once at the end.
- Never push to `main` (it publishes the live site). Don't stage or commit uncommitted changes you didn't make.
- `data/wasteland-skins.json` is updated automatically by ROSkins: keep its format compatible with the pages. Don't move, rename or delete files in `img/` or `maps/` (the game server uses them; `maps/dec-final.map` is needed for the 2026-12-03 wipe).
