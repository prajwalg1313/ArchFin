# ArchFin v0.2

An original, modular dark cinematic theme foundation for Jellyfin. It combines an artwork-led transparent banner, dense media shelves, compact library cards, an Agent 327-inspired details hierarchy and restrained native player styling.

## Visual identity
- Canvas `#0b0d11`
- Surface `#13161d`
- Elevated `#191d26`
- Border `rgba(203, 213, 225, 0.12)`
- Text `#e8edf2`, muted `#94a3b8`, silver `#cbd5e1`
- Cyan `#7dd3fc`, lavender `#b8a9f0`

Omarchy screenshots are colour and density references only; no Omarchy system-monitor widgets are included.

## Build
```bash
python3 build.py
```
Output: `dist/ArchFin.css`.

The build uses `tinycss2` when installed for CSS syntax parsing. If unavailable, it performs built-in structural checks and reports that parser validation was skipped.

## Compatibility
This is not a verified drop-in release. Jellyfin 12.4 live DOM and Media Bar 3.0.2.0 markup have not been inspected. See `docs/validation.md` before applying. The theme does not create carousels, shelves, data or controls; it styles existing structures only.

## Safety
Building this project does not touch a running Jellyfin server, Docker, media mounts, plugins, firewall, networking or Plex.
