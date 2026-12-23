# Camera and Transition Requirements

Status: approved transition vocabulary and implementation guidance  
Reference catalogue: `config/production/transition_catalog.json`

## 1. Camera language

- The tour should be calm, deliberate, and cinematic.
- Favor smooth dolly, track, crane/lift, tilt, and controlled push-in moves.
- Use stable framing for complete-work shots so visitors can read the entire painting.
- Use close framing only for source-supported details.
- Camera acceleration, rotation, and easing must be intentional and recorded in the shot specification.
- A camera move must respect the connected museum layout and clear all geometry.
- Use the actual museum architecture to motivate transitions wherever a transition is intended to feel continuous.

## 2. Approved transition catalogue

### T01 — Architectural occlusion
Move behind a real column, wall edge, doorway, or architectural reveal, then emerge into the next composition.
- Requires: real occluding geometry and a camera path with adequate clearance.
- Best use: gallery-to-gallery or hall-to-gallery transition.
- QA: occluder must be part of the connected environment, not a single-view fake card.

### T02 — Artwork full-frame push-in / match cut
Push toward an artwork until it fills most or all of the frame, then cut or match into the next shot.
- Requires: correct artwork plane, source-ratio integrity, camera framing, and edit/compositing as needed.
- QA: no artwork warp; avoid enlarging beyond source-supported detail.

### T03 — Color handoff
Use a dominant color or tonal relationship in one artwork to lead into the next artwork.
- Requires: shot composition and edit/grade planning; no special architecture is required.
- QA: color relationship must be grounded in the actual paintings and must not distort their original color.

### T04 — Artwork-to-architecture shape match
Match a visual form in a painting to a real architectural shape, such as a wave to a skylight curve or a horizon to a wall/roof line.
- Requires: camera composition and edit alignment; build the relevant architectural feature only if it is also spatially justified.
- QA: do not warp the source painting to force the match.

### T05 — Vertical hall transition
Use tilt, crane/lift, or a controlled rise/fall to connect the ground floor, double-height void, and upper-level overlook.
- Requires: coherent double-height geometry, upper-level partial gallery, visible rail, and valid camera clearance.
- QA: vertical move must be spatially possible and preserve orientation continuity.

### T06 — Lighting reveal
Reveal an artwork using a restrained change in illumination or a controlled light movement.
- Requires: actual light source/lighting setup and a stable artwork display plane.
- QA: protect painting color fidelity; avoid glare, clipping, distracting reflections, and changing white balance that shifts the art.

### T07 — Whip pan
Use a fast horizontal camera move as a brief transition at a clearly motivated musical accent.
- Requires: planned camera rotation/translation and optional motion blur or editorial blur.
- Use: rare; do not make it the default transition.
- QA: keep the move short and controlled; avoid disorienting repetition or motion blur that damages artwork readability.

### T08 — Foreground occlusion and depth-of-field reveal
Pass a foreground architectural/object edge and use focus/depth to reveal the next composition.
- Requires: a real foreground object or edge; focus behavior may be handled by camera settings or post.
- QA: foreground element must belong to the scene and not block essential artwork coverage.

### T09 — Three-detail rapid relay
Cut between three artwork details in a short rhythmic sequence, preferably at a music peak.
- Requires: three source-supported detail framings and edit timing.
- Use: sparingly; it must complement, not replace, the required full-work/detail coverage for all 15 paintings.
- QA: each detail must be identifiable and source-resolution safe.

### T10 — Final 3×5 artwork overview
Present all 15 paintings together in a final overview composition.
- Requires: all 15 artwork assets and a layout/composite or camera-visible arrangement.
- QA: every painting appears exactly once; preserve each source ratio; keep the composition legible.

## 3. Priority

Primary planning set: T01, T02, T04, T05, T06, T10.  
Secondary set: T03, T08.  
Use sparingly: T07, T09.

The catalogue defines allowed methods, not a requirement to use every transition. Choose a transition only where the shot sequence, spatial logic, and music justify it.

## 4. Transition implementation layers

| Layer | Responsibilities |
|---|---|
| Whitebox geometry | Columns, wall edges, door openings, skylight, upper level, rails, floors, camera clearance |
| Blender camera/lighting | Camera paths, keyframes, easing, framing, lights, focus, geometry visibility |
| Editorial/compositing | Match cuts, color handoff, rapid detail relay, final 3×5 overview, controlled motion blur |

Do not add architectural geometry for a transition that can be achieved more cleanly in camera composition or editing.

## 5. Shot-to-transition record

Every planned transition should record:
- Transition ID (T01–T10).
- From-shot ID and to-shot ID.
- Transition trigger and its location in the scene.
- Camera movement direction and intended screen direction.
- Whether geometry, camera/lighting, and/or post-production is required.
- Estimated duration or edit beat (to be finalized in the shot list).
- Continuity and image-quality QA notes.

## 6. Quality guardrails

- Do not distort any painting.
- Do not let transition effects obscure the required complete-work or detail coverage.
- Do not use rapid camera motion as a substitute for spatial planning.
- Do not allow lighting transitions to damage artwork color fidelity.
- Every continuous transition must be supported by coherent geometry and collision clearance.
