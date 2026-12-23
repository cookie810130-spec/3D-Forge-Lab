# Shot and Transition Production Lock

Status: approved production baseline  
Applies to: modern minimalist art museum film  
Branch: `feature/camera-transition-whitebox-rules`

## 1. Locked film requirements

- Frame: 16:9.
- Runtime: 90–120 seconds. Current editorial target: approximately 106.5–108 seconds; this is a planning target, not a frame-accurate final edit lock.
- Audio: music only. No spoken narration.
- Exhibition: all 15 supplied oil paintings must be shown.
- Coverage: every painting must receive (a) a complete-work view and (b) a detail view.
- Venue: one continuous modern minimalist museum, not six disconnected sets.
- Visual language: calm, elegant, cinematic gallery tour with restrained visual accents. Camera movement should feel deliberate and controlled; fast movement is reserved for selected musical accents.

## 2. Shot coverage rules

1. Give every painting a unique asset ID and a unique shot pair in the eventual shot list.
2. The full-work shot must show the complete artwork, with a safe margin. Do not crop, stretch, skew, or alter the original aspect ratio.
3. The detail shot must be a crop/reframe supported by the source image resolution. Do not upscale beyond a quality-safe level or invent missing painted detail.
4. Every shot record must specify: shot ID, artwork/zone ID, camera start and end transforms, lens or field of view, target/look-at, duration, movement profile, framing requirement, incoming transition, outgoing transition, and continuity notes.
5. Shot durations and exact timecodes must be authored in the shot list/edit decision record. Do not infer frame-accurate timings from this baseline document.
6. The camera must not pass through walls, artwork planes, rails, columns, or other visible geometry. It must not begin/end a move in an inaccessible or visually discontinuous space.
7. Use smooth interpolation and controlled easing for ordinary moves. Abrupt acceleration is permitted only where an intentional whip-pan transition is specified.
8. Keep all artwork planes flat and correctly oriented. Never bend the paintings to make a transition work.

## 3. Transition set

The approved transition vocabulary is catalogued in `config/production/transition_catalog.json` and detailed in `CAMERA_TRANSITION_REQUIREMENTS.md`.

Primary transitions to plan around:
- Architectural occlusion (column, wall edge, doorway).
- Artwork full-frame push-in / match cut.
- Artwork-to-architecture shape match.
- Vertical movement through the double-height hall.
- Controlled lighting reveal.
- Final 3×5 overview of all 15 artworks.

Secondary transitions:
- Color handoff between paintings.
- Foreground occlusion and depth-of-field reveal.

Use sparingly and only when rhythmically justified:
- Whip pan.
- Three-detail rapid relay.

## 4. Art integrity and image quality

- Preserve each source image's aspect ratio and complete composition in the full-work shot.
- Do not crop the full-work shot to fit a wall module; size the display plane to the source ratio.
- Detail framing must be traceable to the source image and remain within its readable resolution.
- Do not use lighting, bloom, glare, color grading, or reflections in a way that materially shifts the perceived painting colors.
- The artwork itself must not be repainted, inpainted, AI-extended, warped, or otherwise modified as a shortcut for camera framing.

## 5. Continuity rules

- The museum is one connected spatial scene. An opening seen in one shot must lead to the correct adjacent space in the next shot.
- Camera entry and exit positions must agree across adjacent shots and transitions.
- An occlusion transition must be supported by a real object in the scene, not a flat card placed only for one camera angle.
- A match cut may use editing/compositing, but must not conceal impossible spatial movement within a continuous camera take.
- The central hall is the spatial anchor. The ending may return to it for the final overview/closing composition.
- Any final 3×5 overview must include all 15 paintings exactly once and keep each image's ratio intact.

## 6. Change control

These are approved production constraints. Any proposed change to runtime range, aspect ratio, narration policy, artwork coverage, source-art integrity, museum connectivity, or primary transition language must be recorded as a decision change before implementation.
