# ArchFin v0.2 — Selector and compatibility audit

## Verification boundary

The supplied project and screenshots do not expose the live Jellyfin 12.4 DOM. The server was not inspected and no browser DevTools session was available during this build. Therefore **no selector below is claimed as verified against the user's Jellyfin 12.4 installation**. Selectors are treated as candidate Core Jellyfin Web hooks based on conventional Jellyfin Web naming; verify before production use.

Media Bar 3.0.2.0 selectors are deliberately not guessed or implemented. There are no assumed plugin class names in the CSS.

## Selector audit

| Selector / group | Intended role | Classification | Evidence / status | Required manual test |
|---|---|---|---|---|
| `html`, `body`, `.skinBody`, `.backgroundContainer` | Canvas, typography and base surfaces | Core Jellyfin Web — candidate, 12.4 unverified | Generic document hooks plus Jellyfin-style class names; live DOM not inspected | Inspect Home, library, details, login and settings pages; confirm no blank/opaque overlays |
| `.skinHeader`, `.skinHeader.semiTransparent` | Header transparency and border | Core Jellyfin Web — candidate, 12.4 unverified | Existing project used these names; no 12.4 source/DOM confirmation | Verify header state while scrolling and over backdrop |
| `.headerTabs`, `.emby-tab-button`, `.emby-tab-button-active` | Top tabs and cyan underline | Core Jellyfin Web — candidate, 12.4 unverified | Common Jellyfin Web naming; no live confirmation | Check active, hover, keyboard and touch states |
| `.mainDrawer`, `.navMenuOption`, `.navMenuOption-selected` | Drawer surface and active navigation | Core Jellyfin Web — candidate, 12.4 unverified | Candidate hooks only | Open/close drawer; check selected and focus state |
| `.homeSectionsContainer`, `.verticalSection` | Home section spacing | Core Jellyfin Web — candidate, 12.4 unverified | Candidate hooks only | Confirm actual home wrapper and first-section structure |
| `.sectionTitleContainer`, `.sectionTitle`, `.sectionTitleTextButton` | Shelf headings | Core Jellyfin Web — candidate, 12.4 unverified | Candidate hooks only | Check shelves with long titles and See All action |
| `.emby-scroller`, `.itemsContainer`, `.itemsContainer.vertical-wrap` | Horizontal shelves and poster grid | Core Jellyfin Web — candidate, 12.4 unverified | Candidate hooks only | Check mouse, touch, remote navigation and wrapping grid |
| `.cardBox`, `.cardScalable`, `.cardImageContainer`, `.cardFooter`, `.cardText-first`, `.cardText-secondary` | Posters, labels and hover treatment | Core Jellyfin Web — candidate, 12.4 unverified | Candidate hooks only | Verify movie, series, episode, person and collection cards |
| `.itemProgressBar`, `.itemProgressBarForeground`, `.playedIndicator`, `.countIndicator` | Progress and status badges | Core Jellyfin Web — candidate, 12.4 unverified | Candidate hooks only | Confirm actual progress element nesting and played badge contrast |
| `.btnFilter`, `.btnSort`, `.btnSelectView`, `.alphaPicker`, `.alphaPickerButton` | Library toolbar / optional index | Core Jellyfin Web — candidate, 12.4 unverified | Candidate hooks only; alpha picker may be absent | Confirm elements exist before retaining; remove rules if absent |
| `.detailPage`, `.detailPagePrimaryContainer`, `.detailPageContent`, `.detailPageSecondaryContainer` | Details backdrop and content regions | Core Jellyfin Web — candidate, 12.4 unverified | Candidate hooks only | Inspect movie, series, episode and person details |
| `.itemName`, `.mediaInfoItem`, `.mainDetailButtons`, `.btnPlay`, `.overview` | Title, metadata, actions and synopsis | Core Jellyfin Web — candidate, 12.4 unverified | Candidate hooks only | Confirm title wrapping, action order and metadata layout |
| `.detailSection`, `.detailSectionContent`, `.itemMiscInfo`, `.genreTags` | Details information sections | Core Jellyfin Web — candidate, 12.4 unverified | Candidate hooks only | Inspect available metadata and empty/missing values |
| `.castContent`, `.similarCollapsible` | Cast and related titles | Core Jellyfin Web — candidate, 12.4 unverified | Candidate hooks only | Check cast portrait crop and related shelf |
| `.videoOsdBottom`, `.videoOsdTop`, `.mdl-slider-background-lower`, `.mdl-slider-thumb` | Native player OSD | Core Jellyfin Web — candidate, 12.4 unverified | Candidate hooks only; OSD implementation can change | Test subtitles, controls, seeking, pause, fullscreen and touch |
| `.af-banner`, `.af-banner__*`, `.af-tech-card`, `.af-details-layout` | ArchFin-owned optional styling hooks | ArchFin project selectors | Defined by this project, not Jellyfin or plugin selectors | These hooks only work if markup is deliberately supplied by a compatible integration; CSS alone does not insert markup |
| Media Bar 3.0.2.0 hero root / artwork / scrim / controls | Plugin hero presentation | **Unverified Plugin (Media Bar 3.0.2.0)** | No plugin selectors authored; actual plugin DOM not inspected | Inspect actual live DOM and record stable classes/data attributes for each element before adding rules |
| Invented `.af-MB-*` plugin selectors | None | **Removed** | Deliberately excluded; fabricated names must not ship as plugin hooks | Do not reintroduce unless they are real classes in the plugin DOM |

## Manual validation checklist

### Desktop / laptop
- [ ] Record Jellyfin Web version and Media Bar plugin version.
- [ ] Inspect actual header, drawer, home sections, cards and details DOM.
- [ ] Confirm candidate selectors match actual nodes.
- [ ] Confirm hero artwork is visible and left/bottom scrims preserve readability.
- [ ] Confirm no duplicate/overlapping header or hero spacing.
- [ ] Check dense library grid at 1366×768 and 1920×1080.
- [ ] Check title/year truncation and poster aspect ratios.
- [ ] Check details metadata, actions, overview, cast and related shelf.
- [ ] Test player OSD, subtitles, seeking, fullscreen and playback.
- [ ] Check keyboard focus and reduced-motion behaviour.

### Mobile (Redmi Note 14 5G)
- [ ] Test the actual browser CSS viewport and device pixel ratio.
- [ ] Check banner crop, title and button wrapping.
- [ ] Check metadata does not overflow horizontally.
- [ ] Check poster shelves can be swiped.
- [ ] Check details sections stack without overlap.
- [ ] Check drawer, header and player controls remain usable.
- [ ] Verify touch targets and subtitle visibility.

### Plugin
- [ ] Inspect Media Bar 3.0.2.0 hero root and all child elements.
- [ ] Confirm selectors are stable and not generated hashes.
- [ ] Add plugin CSS only after recording the evidence.
- [ ] Re-test after plugin updates.

## Status policy

A selector becomes **Core Jellyfin Web — verified** only after it is confirmed in the relevant Jellyfin 12.4 source or the user's live 12.4 DOM. A selector becomes **Unverified Plugin** when it belongs to Media Bar but has not been inspected. Obsolete or fabricated selectors are **Removed**. This audit intentionally does not overstate compatibility.
