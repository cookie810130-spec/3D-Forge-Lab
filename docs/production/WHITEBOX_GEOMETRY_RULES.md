# Whitebox Geometry Rules

Status: approved implementation rule  
Method: `CAMERA_DRIVEN_PARTIAL_GEOMETRY`

## 1. Core rule

The whitebox is not a complete architectural model of the museum. It is the minimum coherent geometry required to produce and validate the approved film shots and transitions.

Do not model for architectural completeness. Model for camera coverage, spatial continuity, movement, occlusion, lighting, and visible reflections.

## 2. Geometry classes

Every blockout object should be assigned one or more functional roles:

| Role | Meaning | Examples |
|---|---|---|
| G1 — Camera Geometry | Geometry directly visible in a planned shot | façade face, gallery wall, floor, artwork plane, skylight rim |
| G2 — Spatial Geometry | Geometry required for navigation and camera motion | corridor floor, doorway volume, room boundary, stairs/level connection, collision boundary |
| G3 — Lighting & Occlusion Geometry | Geometry that creates a required shadow, occlusion, or visible reflection | column used for a wipe, wall edge, skylight reveal, reflective surface visible to camera |

An object may have more than one role. Record the reason it exists in the scene.

## 3. Object inclusion test

For each proposed object, answer:
1. Is it directly visible in at least one planned camera shot?
2. Does the camera travel past, through, or near it?
3. Does it create a planned transition or occlusion?
4. Does it materially affect a required light or shadow?
5. Does it appear in a visible reflection?

Include the object when at least one answer is yes. Otherwise omit it from the whitebox unless a later shot change creates a specific need.

## 4. Build scope by zone

Use `SPATIAL_LAYOUT_SPEC.md` as the authoritative zone definition.

- Exterior: front-facing visible portion and traversable entrance only.
- Central hall: coherent double-height volume, visible upper-level partial gallery, rail, skylight, floors, and supporting geometry necessary for camera views.
- Galleries: camera-visible and camera-accessible floor/walls/ceiling/openings plus artwork planes and sufficient viewing distance.
- Corridors: only the connected paths and turns needed by the camera.
- Hidden architectural systems and unseen room interiors are excluded.

## 5. Artwork planes

- Use one plane per artwork.
- Preserve the exact source image aspect ratio and orientation.
- Do not crop or stretch the source on the full-work plane.
- For blockout framing, use the verified source image when available. If it is not yet available in the working environment, use a ratio-correct placeholder and mark the asset as unresolved; do not substitute a different artwork.
- Do not add final frames, labels, pedestals, or decorative treatment unless they are part of an approved shot requirement.
- Keep full-work and detail camera targets separately identifiable.

## 6. Blockout appearance and scope control

- Prefer simple neutral blockout materials and readable object naming.
- Do not spend time on final shaders, decorative furniture, micro-detail, complex landscaping, or polished lighting before Gate A.
- A blockout object must have a documented camera, movement, occlusion, or lighting purpose.
- Never create a flat background panel solely to fake a transition if the planned camera move implies a continuous physical space.

## 7. Continuity and collision

- Verify camera clearance along every continuous move.
- Check the camera frustum against walls, columns, guardrails, artwork planes, and ceiling/roof openings.
- Verify that all openings are passable where camera movement requires passage.
- Check occluders from both sides; the object must plausibly exist in the connected architecture.
- A transition requiring a real column, wall, doorway, skylight, or rail must have that geometry in the scene.

## 8. Required whitebox outputs

The first whitebox delivery should include:
- Blender `.blend` scene.
- Clearly named zone, wall, floor, opening, artwork-plane, and camera objects.
- Camera paths and a shot-to-zone mapping.
- Low-resolution camera preview or animatic.
- Spatial/connectivity and camera-clearance QA report.
- A list of unresolved assets or assumptions.

A whitebox delivery is not a final-render delivery.
