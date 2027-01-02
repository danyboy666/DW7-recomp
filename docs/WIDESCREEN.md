# 16:9 WIDESCREEN (3D)

The VIDEO menu's **16:9 WIDESCREEN (3D)** display ratio renders a genuinely
wider horizontal field of view instead of stretching the 4:3 frame. It applies
to fields, towns, interiors, the world map and battles. **4:3 ORIGINAL** and
**16:9 STRETCH** are untouched by everything described here.

This is the FF7/FF8-style widescreen hack: it needs the **OpenGL** backend (the
wide compositor is GL-only). It does not modify the disc or the recompiled
game code; the game's own visible-rect culling is widened at runtime so that
objects crossing the 4:3 edge are drawn into the margin.

## How it works

- The game keeps rendering its canonical **4:3 framebuffer exactly as on
  hardware** (same resolution, same aspect, bit-identical pixels).
- A separate **wide surface** is allocated per framebuffer base, `342` native
  pixels wide for a 256-wide 4:3 frame (43 pixels of reveal on each side,
  scaled to the chosen internal resolution).
- Every primitive that targets the framebuffer is mirrored into the wide
  surface at its true position. Geometry that the game authored beyond the
  4:3 edge lands in the reveal margins; nothing is synthesised by stretching
  the 4:3 image.
- DW7 renders the world into a hidden work buffer and then 2D-copies it into
  the display buffers. On present, the centred 4:3 region is taken from the
  canonical framebuffer (sharp, authoritative), and only the synthetic
  left/right margin strips are copied from the surface the 3D scene was
  actually drawn into — from the **same frame** whenever the scene is being
  redrawn, so the sides never lag the centre while the camera moves.
- The wide blit is letterboxed to the aspect the wide surface was authored
  for (derived from the surface itself), not the transient display aspect, so
  a menu/display-mode change cannot box or flicker it.
- The **post-battle EXP/result screen** stops projecting 3D geometry. The
  runtime keeps native-wide after the battle renderer last ran so the result
  screen keeps real margins instead of falling back to 4:3 black pillars.
  Full-width fade/tint overlays restore margins from the last live snapshot
  before tinting, and snapshot capture is skipped on overlay frames so the
  clean margins are preserved across display buffers.
- **Battle-start shatter transition**: the game captures the 4:3 frame and
  shatters it with a full-screen grid of semi-transparent textured triangles.
  The runtime detects that grid (including its first frame, after the
  full-screen transition overlay) and stretches its triangles to the full
  16:9 width, so the shatter effect fills the reveal margins instead of
  leaving black side bars. In-draw margin snapshot refills are scissor-safe
  so both sides restore consistently on every framebuffer base.
- **Interior / cave margins**: margins are tracked per surface with frame
  freshness, so stale snapshots are never pasted into scenes whose margins are
  intentionally black and do not pop in during scene transitions/load gaps.
  The black-margin guard samples the active draw band (`s_area_y1..y2`) rather
  than global VRAM quarters, so live partial cave margins are saved and synced
  across display buffers instead of alternating with black on menus/movement.
  Fade/tint overlays (such as cave entry) skip snapshot restore only when the
  current surface's margins were just painted by a live scene draw, so they
  tint those live margins in sync with the centre. Battle start/end fades and
  EXP/result frames restore their snapshot margins before tinting.

## Config knobs (`game.toml` → `[widescreen]`)

These are runtime knobs; no `generated/` regeneration is required.

| Key | Meaning |
|---|---|
| `native_wide` | Master switch for the 16:9 WIDESCREEN (3D) mode. |
| `gte_game_mode` | Treat 3D gameplay frames as wide (vs. 4:3-pinned screens). |
| `clear_reveal` | Clear the synthetic margins on scene transitions. |
| `nw_projection_correction` | Recover PS1-clamped (±1024) projected X so real walls/floors crossing the 4:3 edge render into the wide surface. |
| `nw_flat_backdrop` | Extend flat-colour sky/ground polygons into the reveal. Full-frame backdrops scale about the screen centre; smaller flat quads near the 4:3 edge (doorways) use edge-anchored expansion so they do not shift and leave a sky gap. |
| `nw_textured_edges` + `textured_edge_renderers` | Edge fill, limited to the world map where its terrain continues past the 4:3 edge. |
| `battle_renderers` | Renderer addresses whose frames hold native-wide through the result screen. |
| `exterior_renderers` | 3D renderers treated as exteriors (town/field, battle, world-map terrain). |
| `nw_full_mirror` | Render the whole wide image in the mirror (uniform sharpness) instead of splicing the canonical centre. Off by default: the splice is sharper. |
| `[widescreen.worldmap]`, `[widescreen.cull]` | Visible-rect widen and cull-site scaling for the world-map terrain and object visibility. |

The recompiled game C carries the widened visible-rect/cull immediates for the
field and battle renderers (committed under `generated/`); the rest is runtime.

## Current limitations

- **Title / intro / cinematic borders**: 4:3-pinned screens keep their pillarbox
  as intended, but the title/intro/cinematic borders are still being polished
  and may show the stretched backdrop colour on the sides instead of black.
  Planned follow-up.
- **Cutscene classification**: in-engine cutscenes are classified like gameplay,
  so they may widen; per-scene gating is still being refined.
- **Post-battle freeze**: there is a separate, pre-existing guest-side stall at
  the post-battle result screen (the frame counter advances, the guest stops
  issuing draws, input reaches RAM but the game ignores it). It is **not**
  caused by widescreen and is tracked separately.
