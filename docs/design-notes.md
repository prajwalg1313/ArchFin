# ArchFin design notes

## Reference separation
- Streaming dashboard references guide content hierarchy and composition.
- Transparent Jellyfin screenshots guide full-bleed artwork and scrim treatment.
- Agent 327 screenshot guides details-page hierarchy.
- Jellyfin library screenshot guides compact poster density.
- Lucide reference guides consistent outline-icon language.
- Omarchy references guide palette, typography and compact surface treatment only.

## Banner model
The banner should keep artwork dominant, with a left scrim behind copy and a bottom scrim that blends into the page canvas. The `.af-banner*` selectors are ArchFin-owned hooks for integrations that supply matching markup; they are not assumed Media Bar classes.

Adjust:
- `--af-banner-height`
- `--af-banner-art-opacity`
- `--af-banner-scrim-left`
- `--af-banner-scrim-mid`
- `--af-banner-scrim-bottom`
- `--af-banner-content-width`
- `--af-banner-content-bottom`

## Scope boundary
CSS can style existing Jellyfin/plugin structures. It cannot create a working carousel, populate shelves, add metadata, generate cast portraits, or create functional controls.
