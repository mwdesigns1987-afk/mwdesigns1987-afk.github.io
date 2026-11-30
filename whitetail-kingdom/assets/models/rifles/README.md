# Rifles (Mark's Remington Model 700s)

Drop Mark's two rifle GLBs here, untouched (no decimation, no edits), and list them in `rifles.json`:

```json
{ "rifles": [
  { "file": "remington-700-a.glb", "name": "Remington 700 (A)" },
  { "file": "remington-700-b.glb", "name": "Remington 700 (B)", "flip": false }
] }
```

Optional per-rifle keys: `axis` ("x" | "y" | "z", the model's barrel axis if auto-detect picks wrong), `flip` (true to swap muzzle/butt), `scale` (otherwise fitted to 1.06 m overall).
The game (src/weapons/rifle.js) auto-finds moving parts by node name: `bolt`, `bipod...leg` / `leg_L`/`leg_R`, `scope`/`optic`.
Until a file is listed, the procedural stand-in (same moving parts) is used.
Product shots: `node tools/shoot-rifle-models.mjs` -> docs/previews/rifle-model-*.png
