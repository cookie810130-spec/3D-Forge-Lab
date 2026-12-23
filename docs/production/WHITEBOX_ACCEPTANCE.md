# Whitebox Acceptance Checklist

Status: acceptance criteria; Gate A has not yet been passed  
Prerequisite: Windows workstation preflight and controlled whitebox execution

## 1. Required review views

### A. Spatial overview view
Review the museum as one connected spatial system.
- All six zones are identifiable.
- Entrance, central hall, galleries, and corridors connect as specified.
- The central hall reads as a double-height space with a partial upper-level overlook.
- No disconnected room shells, missing floors, floating walls, or impossible openings.
- The planned camera route can traverse the connected layout.

### B. Cinematic camera view
Review the actual camera path and planned shots.
- All 15 artworks have a complete-work shot and a detail shot.
- Full-work framing shows the complete source artwork at its correct ratio.
- Detail framing remains within source-supported resolution.
- Camera paths clear walls, ceilings, columns, rails, floors, and artwork planes.
- Transitions have the required physical geometry or are assigned to camera/editing rather than unnecessary geometry.
- Adjacent shots preserve spatial continuity.

Both review views must pass. A visually attractive single camera angle is not sufficient for acceptance.

## 2. Geometry and camera QA

- [ ] Six zones are part of one continuous scene.
- [ ] Entrance-to-hall and hall-to-gallery paths are connected.
- [ ] Every required doorway/opening is passable where camera travel needs it.
- [ ] No camera clipping or unintended geometry intersections on continuous moves.
- [ ] Camera frusta and target framing are valid at shot start, key points, and shot end.
- [ ] Occlusion transitions use real connected geometry.
- [ ] Skylight and upper-level moves are physically coherent.
- [ ] No artwork plane is stretched, skewed, or unintentionally cropped.
- [ ] Art color is not materially changed by lighting or post effects.
- [ ] Final 3×5 overview contains all 15 artworks exactly once, if included in the animatic.

## 3. Required artifacts

- [ ] `.blend` whitebox scene.
- [ ] Camera/shot specification or machine-readable shot manifest.
- [ ] Zone and artwork ID mapping.
- [ ] Low-resolution preview/animatic.
- [ ] Spatial-connectivity QA report.
- [ ] Camera-clearance/visibility QA report.
- [ ] Environment and version record.
- [ ] Unresolved issue/assumption list.

## 4. Gate A decision

Gate A passes only after:
1. The spatial overview review passes.
2. The cinematic camera review passes.
3. Critical connectivity, camera-clearance, artwork-framing, and transition issues are resolved.
4. The preview and QA artifacts are present and reviewable.

A generated `.blend` file alone does not constitute Gate A approval. Do not mark Gate A as passed automatically.
