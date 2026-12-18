# Installation (manual and reversible)

1. Build locally with `python3 build.py`.
2. Review `dist/ArchFin.css` before applying.
3. Back up the current Jellyfin custom CSS.
4. Apply the stylesheet through the supported custom CSS mechanism for your Jellyfin deployment.
5. Test one client first; do not change Docker, media mounts, plugins, networking or Plex for this theme.
6. If layout regressions occur, remove ArchFin CSS and restore the backup.

This project has not been live-tested against Jellyfin 12.4 or Media Bar 3.0.2.0. Use the selector audit before treating it as production-ready.
