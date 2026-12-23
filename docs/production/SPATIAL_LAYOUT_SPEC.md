# Spatial Layout Specification

Status: approved spatial baseline  
Layout model: one continuous museum scene with six spatial zones

## 1. Spatial principle

Build one connected modern minimalist museum, not six independent scenes or six separately staged backdrops. The six zones are:

1. Front exterior and entrance.
2. Central double-height hall.
3. Gallery A.
4. Gallery B.
5. Gallery C.
6. Connecting corridor system.

The camera route must be physically and visually continuous between the zones. The final sequence may return to the central hall. The upper-level overlook/return view is part of the central hall, not a seventh gallery.

## 2. Zone requirements

### Zone 1 — Front exterior and entrance
- Build only the front-facing façade, entrance, threshold, the portion of roof/ground visible to the camera, and any elements needed for the approach shot.
- Do not model the unseen rear façade, basement, surrounding city, or hidden site context unless a defined camera shot needs it.
- The entrance must connect to the interior volume; it must not be a flat façade with no traversable space behind it.

### Zone 2 — Central double-height hall
- Treat this as the primary spatial anchor and build its visible spatial relationships coherently.
- Required blockout elements: ground floor, double-height void, upper-level partial gallery/mezzanine, guardrail, skylight/roof opening, supporting walls/columns, and the connecting openings that are visible or traversed.
- The upper level is a visual overlook/return position within the hall, not a separate exhibition room.
- Include enough geometry for upward, downward, lift/dolly, and look-back camera moves.
- The space must read as a real double-height volume from both architectural overview and movie-camera views.

### Zones 3–5 — Galleries A, B, and C
- Each gallery is planned for five of the 15 paintings. The thematic assignment of individual paintings to A/B/C remains a content-layout decision; do not hard-code a subject grouping unless the asset-to-gallery mapping is approved.
- Build the floor, relevant walls, ceiling portions, openings, and artwork display planes needed by the camera path.
- Provide enough viewing distance for both complete-work and detail framing.
- Do not build hidden wall backs, inaccessible storage rooms, or unseen decorative detail without a shot, lighting, occlusion, or reflection requirement.
- Use artwork display planes sized to each source image's original aspect ratio.

### Zone 6 — Connecting corridors
- Build only the corridor runs, turns, thresholds, and wall/column edges needed for camera travel and planned transitions.
- Corridors must physically connect the entrance, central hall, and three galleries according to the route.
- A short corridor may be sufficient; unnecessary corridor length and hidden branches are out of scope.
- Ensure the camera can turn and pass through without clipping walls or intersecting display objects.

## 3. Connectivity requirements

- All six zones belong to one navigable spatial system.
- Doorways and openings must have real thickness and lead into the correct connected space.
- Adjacent shots must agree on which side of an opening/column the camera is on.
- The camera route must never teleport between disconnected spaces unless an explicit edit cut is defined.
- The central hall must remain connected to all intended approach/return paths.
- Test the route from both a high-level spatial overview and the actual cinematic camera positions.

## 4. Camera-driven extent

Model only what is justified by at least one of these conditions:
- Directly visible to a planned camera.
- Traversed by, or necessary to support, camera movement.
- Needed to create a real occlusion or transition.
- Needed to cast a relevant shadow or shape the lighting.
- Needed to appear in a visible reflection.

If none applies, omit the geometry from the blockout.

## 5. Spatial validation

Before Gate A review:
- Inspect the whole connected layout in an overview view.
- Inspect every planned camera view and transition approach.
- Verify entrance-to-hall and hall-to-gallery connections.
- Verify there are no missing floors, floating walls, impossible openings, or disconnected room shells.
- Verify that no transition relies on a one-shot fake wall or impossible camera path.
