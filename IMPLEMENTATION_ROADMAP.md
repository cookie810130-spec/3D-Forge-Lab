# Implementation Roadmap

Status: planning baseline; execution not started

## Phase 0 — Approved production baseline
- [x] Film format 16:9, 90–120 seconds, music only, no narration.
- [x] All 15 paintings included.
- [x] Each painting receives a full-work view and a detail view.
- [x] Modern minimalist museum and one continuous spatial scene.
- [x] Camera/transition vocabulary and partial-geometry policy recorded.

## Phase 1 — Asset and workstation preflight
- [ ] Verify all 15 source assets in the target Windows workspace.
- [ ] Verify image dimensions, formats, and SHA-256 manifest against the approved asset manifest.
- [ ] Record Windows, CPU, RAM, GPU, driver, Python, and Blender versions.
- [ ] Confirm Blender can launch and run a minimal background-mode test.
- [ ] Do not auto-install software or execute unreviewed external code.
- [ ] Resolve missing or mismatched source assets before blockout.

## Phase 2 — Shot manifest and spatial planning
- [ ] Assign stable IDs to all 15 artworks.
- [ ] Lock A/B/C artwork assignment (five per gallery) if that thematic grouping is retained.
- [ ] Create shot IDs for every full-work and detail view.
- [ ] Record camera transforms, lens/FOV, target, duration, movement profile, and transitions.
- [ ] Map every shot to one of the six zones.
- [ ] Verify the route as one continuous connected museum.
- [ ] Record exact shot durations and edit beats; do not infer them from the runtime target.

## Phase 3 — Whitebox build
- [ ] Build only camera-driven partial geometry.
- [ ] Create the front-facing exterior/entrance.
- [ ] Create the coherent double-height central hall and partial upper-level overlook.
- [ ] Create camera-relevant portions of Galleries A/B/C.
- [ ] Create only required corridor runs and turns.
- [ ] Add ratio-correct artwork planes/placeholders and camera objects.
- [ ] Keep materials and geometry in blockout state.

## Phase 4 — Camera and transition animatic
- [ ] Animate the approved camera route with Blender-native tools first.
- [ ] Implement primary transitions where shot logic justifies them.
- [ ] Reserve optional/rapid transitions for clearly motivated musical accents.
- [ ] Produce a low-resolution animatic.
- [ ] Check artwork readability, timing, camera clearance, and shot-to-shot continuity.

## Phase 5 — QA and Gate A
- [ ] Run spatial overview review.
- [ ] Run cinematic camera review.
- [ ] Run camera-clearance and visibility checks.
- [ ] Confirm all 15 full-work/detail pairs.
- [ ] Resolve critical issues and produce QA reports.
- [ ] Obtain explicit Gate A review/approval before moving to final visual development.

## Phase 6 — Final production
- Not authorized by this roadmap alone.
- Begin only after Gate A acceptance and a separately reviewed production plan.
- Final materials, detailed lighting, final frames/labels, rendering, music edit, and delivery encoding belong here.

## Scope boundary

This branch records design and pipeline rules. It does not assert that Windows preflight has run, a whitebox scene exists, an external solver is installed, or Gate A has passed.
