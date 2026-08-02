# Brand and Visual System

Mirmir's visual system is designed to feel precise, quiet, and native to macOS. Branding identifies the product without competing with the source video, method status, or job controls. The same structure works in **Midnight Nordic** dark mode, **Arctic Indigo** light mode, and System mode.

<img src="images/brand-icon.png" alt="Mirmir brand icon" width="160">

## Brand principles

| Principle | Product expression |
| --- | --- |
| Subtle, not loud | The mark anchors the sidebar, About Mirmir, empty state, and completion state; it does not dominate every panel. |
| Consistent placement | Navigation and identity surfaces use predictable lockups and spacing. |
| Monochrome on content | Video overlays should use an approved transparent monochrome mark at low opacity, never a full-color logo over busy media. |
| Respect the interface | Branding follows the information hierarchy, target density, and native macOS interaction patterns. |
| Calm and purposeful | Copy is direct, controls disclose their state, and decoration stays subordinate to the workflow. |

The app's public identity is **Mirmir — Deterministic Video Upscaler**, published under the **Raven Forge Software** brand and developed by **James Daley**.

## Brand assets and lockups

The active interface uses the real `MirmirBrandIcon` raster asset from the asset catalog. It is rendered with high interpolation, scaled to fit, and clipped to a continuous rounded rectangle whose radius is 22% of the icon size.

| Lockup | Composition | Active placements |
| --- | --- | --- |
| Mark only | Rounded Mirmir app mark. | Compact sidebar, empty viewer, completion confirmation, dashboard callout. |
| Horizontal | Mark + tracked `MIRMIR` wordmark. | Full sidebar masthead. |
| Vertical | Mark above wordmark, optionally with tagline. | About Mirmir identity panel. |

The horizontal wordmark uses a 16-point semibold system face with 4 points of tracking. The vertical wordmark uses 24 points with 5 points of tracking. When present, **Deterministic Video Upscaler** uses the caption style beneath the wordmark.

Do not replace the supplied mark with a text glyph, emoji, CSS drawing, custom inline SVG, or approximate geometry. Do not stretch, recolor, crop, or remove the approved rounded treatment. If a transparent monochrome watermark is not supplied, omit the optional video watermark rather than fabricating one.

## Appearance modes

Settings exposes three choices:

- **System** — maps the current macOS color scheme to Midnight Nordic or Arctic Indigo.
- **Midnight Nordic** — forces Mirmir's dark palette.
- **Arctic Indigo** — forces Mirmir's light palette.

The selected mode is stored in `mirmir.appearance`. It is the active persisted presentation preference.

![Dashboard in Arctic Indigo](images/dashboard-light.png)

![Dashboard in Midnight Nordic](images/dashboard-dark.png)

### Midnight Nordic tokens

| Role | Value |
| --- | --- |
| Background / alternate | `#08111A` / `#0B1621` |
| Surface / elevated / inset | `#101C28` / `#152434` / `#071019` |
| Hover / pressed | `#1B2D40` / `#22384E` |
| Subtle / strong border | `#213142` / `#385169` |
| Primary / secondary / tertiary text | `#F2F7FA` / `#B8C7D3` / `#7F93A4` |
| Disabled text | `#526575` |
| Primary / secondary / muted accent | `#75A9D6` / `#9FC4E3` / `#375C78` |
| Success / warning / danger / info | `#73C7A5` / `#E3B868` / `#E06F6F` / `#89B8E8` |
| Focus ring | `#8DC8F5` |

### Arctic Indigo tokens

| Role | Value |
| --- | --- |
| Background / alternate | `#F6F9FC` / `#EDF3F8` |
| Surface / elevated / inset | `#FFFFFF` / `#F9FBFD` / `#E8F0F7` |
| Hover / pressed | `#EAF2F9` / `#DCE9F3` |
| Subtle / strong border | `#D8E3EC` / `#B7C9D8` |
| Primary / secondary / tertiary text | `#162331` / `#4B6073` / `#7A8EA0` |
| Disabled text | `#A3B1BD` |
| Primary / secondary / muted accent | `#2F6F9F` / `#5D92BD` / `#D8E9F5` |
| Success / warning / danger / info | `#2F9E78` / `#B77A22` / `#C94A4A` / `#2F7FBF` |
| Focus ring | `#2F8FCE` |

Viewer overlays remain dark in both themes: Midnight Nordic uses `#02070B` at 80% opacity and Arctic Indigo uses `#07111B` at 80%, both with white overlay text. This protects labels over unpredictable video content.

## Typography

The active interface uses the macOS system typeface. The token scale is intentionally compact:

| Role | Size / weight | Use |
| --- | --- | --- |
| Display | 28 pt semibold | Major in-content headings such as Processing Overview and About Mirmir. |
| Title | 22 pt semibold | Screen headers and strong completion/failure titles. |
| Subtitle | 17 pt medium | Panel titles and primary empty-state messages. |
| Headline | 15 pt semibold | Section labels and inspector heading. |
| Body | 13 pt regular | Descriptions and explanatory copy. |
| Body emphasis | 13 pt medium | Navigation labels, values, and primary card text. |
| Caption | 11 pt regular | Supporting detail and metadata. |
| Caption emphasis | 11 pt medium | Status text and compact labels. |
| Micro | 10 pt medium | Uppercase field labels and low-priority metadata. |

Use monospaced digits for version/build, durations, dimensions, percentages, and other values whose changing width would create jitter. Keep headings sentence case; reserve uppercase with tracking for the MIRMIR wordmark, Raven Forge identity, and compact micro labels.

## Spacing, radii, and elevation

Mirmir uses a 4-point spacing base:

| Token | Points | Typical role |
| --- | ---: | --- |
| `space1` | 4 | Tight label/value separation. |
| `space2` | 8 | Icon-to-label and compact control spacing. |
| `space3` | 12 | Card padding and related control groups. |
| `space4` | 16 | Panel content and sibling gaps. |
| `space5` | 20 | Section rhythm and major groups. |
| `space6` | 24 | Screen padding and spacious callouts. |
| `space8` | 32 | Large separation when needed. |
| `space10` | 40 | Reserved major whitespace. |

Corner radii are 6, 8, 12, and 16 points for small, medium, large, and extra-large surfaces. Cards use restrained borders and ambient shadows; selection is communicated with accent fill and border rather than exaggerated elevation.

Avoid stacking generic rounded containers without hierarchy. A panel should group one coherent unit: job facts, metrics, progress, identity, narrative, or settings.

## Layout and responsiveness

The app defaults to 1180 × 780 and enforces a 960 × 680 minimum.

```mermaid
flowchart TD
  W["Available window width"] --> C{"Below 1120 pt?"}
  C -->|No| F["204 pt sidebar<br/>horizontal brand lockup"]
  C -->|Yes| I["68 pt icon sidebar<br/>mark-only lockup"]
  F --> U["Upscale viewer + 310 pt inspector"]
  I --> S["Inspector moves below viewer"]
```

- The sidebar is 204 points wide in full mode and 68 points in compact mode.
- Primary destinations remain above the flexible spacer; About Mirmir and Diagnostics remain utility destinations at the bottom.
- Upscale uses a side-by-side viewer and 310-point inspector in full mode, then stacks the inspector below the viewer in compact mode.
- About Mirmir uses a two-column identity/story composition at 800 points of content width or more and stacks below that threshold.
- Text that can expand, such as method reasons and errors, uses vertical wrapping rather than clipping.

## Component language

### Navigation

Selected navigation uses a muted accent fill, accent icon/text, and an unchanged label. Compact mode hides visible text but retains help and accessibility labels.

### Status cards and metrics

Cards pair a small uppercase category with one primary value and one secondary explanation. Tone is semantic but never color-only: success, warning, danger, active, and neutral states also have text and symbols.

### Buttons

- Primary buttons use the accent fill and are reserved for the current decisive action, such as Start Upscale or Open Output.
- Secondary buttons use quiet surfaces and borders.
- Icon buttons remain square, compact, and paired with help or accessibility labels.
- Destructive actions state their effect; Cancel uses a destructive role without making the entire screen alarming.

### Viewer

The viewer prioritizes content. The split line is one pixel with a visible circular handle; before/after labels sit in dark overlays at the lower corners. Pending and processing overlays explain why the right half is not yet an output. An optional watermark, if later supplied, must be monochrome, corner-aligned, and roughly 10–20% opacity.

### Empty, failure, and completion states

Empty states pair a restrained real brand mark or system icon with a direct instruction and one clear action. Failures use a danger border, an explicit title, the original localized reason, and a safe route back to settings. Completion confirms output identity and offers Open, Reveal, and Process Another actions.

## Brand in key surfaces

### About Mirmir

The About Mirmir identity panel is the richest approved lockup. It combines the real mark, vertical wordmark, tagline, version/build capsule, publisher, developer, minimum OS/sandbox status, acknowledgement link, and copyright.

![About Mirmir in Arctic Indigo](images/about-light.png)

![About Mirmir in Midnight Nordic](images/about-dark.png)

The story panel explains the ASH Model and the relationship between Mirmir deterministic routes and explicit Apple-native methods. The identity remains present but secondary to readable product context.

The captured story describes temporal concepts in the broader ASH framework. It is not evidence of cross-frame ASH temporal persistence in this build: the active version 1.2.0 CPU reference passes `history: nil` and `temporalEvidence: nil` and is documented as frame-local spatial processing.

### Empty Upscale

![Branded empty Upscale state](images/upscale-empty-light.png)

The empty viewer uses a subdued mark, **No video loaded**, a short instruction, and **Choose Source**. It does not use a large splash illustration or marketing paragraph inside the working surface.

### Settings

![Appearance settings](images/settings-light.png)

Settings names each theme in product language rather than exposing raw token values. The palette changes immediately and the rest of the information architecture remains stable.

## Voice and content rules

Mirmir copy should be:

- **Specific:** “4:2:0 output requires even encoded dimensions,” not “Invalid size.”
- **Truthful:** “GPU Route” describes explicit route activity, not GPU utilization.
- **Identity-preserving:** name the method that is available, selected, or failed.
- **Actionable:** say what the user can change—source, target, model, method, codec, or destination.
- **Calm:** avoid hype, blame, or unexplained alarm language.
- **Standalone:** product text must make sense without access to implementation notes or a prompt.

Do not imply persistent Library/Queue behavior, HDR support, silent fallback, release-locked deterministic Metal status, or that Apple-native methods are ASH stages.

## Accessibility expectations

- Preserve text and symbol cues for every semantic state.
- Keep keyboard reachability and default/cancel actions for primary job controls.
- Maintain visible focus treatment using the theme focus-ring token.
- Provide help and accessibility labels for icon-only controls.
- Give the comparison viewer a descriptive label and divider percentage value.
- Keep minimum contrast viable in both themes, including tertiary text and disabled controls.
- Respect System appearance and avoid encoding meaning only in light/dark differences.
- Keep long reasons and errors wrap-safe at the minimum window size.

For the live interface behavior, see [User Workflow and Interface](User-Workflow-and-Interface). For visual telemetry semantics, see [Dashboard Telemetry](Dashboard-Telemetry).

---

**Next:** use [User Workflow and Interface](User-Workflow-and-Interface) to see these rules across every product destination.
