# Adaptive Solver Selection Policy

Status: approved pipeline rule  
Default strategy: AI planning + Blender-native implementation first

## 1. Core policy

Do not introduce a specialist solver by default. Use Blender's native scene, camera, animation, geometry-query, and Python capabilities first. Add an external solver only when a specific requirement cannot be handled reliably with the native toolchain.

## 2. Selection sequence

1. Define the concrete problem and expected input/output.
2. Check whether Blender-native geometry, animation, constraints, ray casting, or Python can solve it.
3. If not, identify a mature external candidate that directly addresses the missing capability.
4. Verify repository/source provenance, license, supported OS, runtime dependencies, hardware needs, data formats, and maintenance status.
5. Test it in an isolated environment using a small representative scene.
6. Verify that its output can be consumed by Blender or translated into the project's scene/camera data.
7. Integrate only after the smoke test succeeds and the integration path is documented.
8. If the solver fails or is incompatible, fall back to Blender-native methods or a simpler manually authored camera path. Do not block the entire production on an optional solver.

## 3. Blender-native defaults

- Camera animation: Blender keyframes, F-curves, path constraints, and controlled interpolation.
- Spatial blockout: Blender Python and native mesh/object operations.
- Visibility and occlusion checks: ray casting and Blender BVH/geometry queries where appropriate.
- Camera clearance: collision/ray tests along sampled camera paths, followed by visual review.
- Scene output: native `.blend` project plus documented exports/reports.

## 4. External candidates

BlenderProc may be evaluated as an auxiliary automation/rendering tool if a concrete need arises. It is not a mandatory cinematic-director solver and must not be installed or integrated without a use-case and compatibility check.

Research-oriented camera/trajectory systems such as CinemaTraj are candidates for investigation only. Do not assume they can read a Blender scene, understand this project's scene graph, run on the target Windows workstation, or write usable camera paths back to Blender. Verify all input/output adapters and runtime requirements first.

No external candidate is considered installed, tested, or integrated merely because it appears in this policy.

## 5. Security and reproducibility

- Treat external code, plugins, binaries, model weights, and scripts as untrusted until reviewed.
- Record the exact repository URL and pinned commit/tag/version.
- Review license and redistribution constraints.
- Run smoke tests in an isolated workspace before allowing project-scene access.
- Do not grant write access to production assets during initial evaluation.
- Record OS, Python, Blender, GPU/runtime, and dependency versions.
- Preserve a fallback path that does not depend on the external solver.

## 6. Decision record

For every adopted solver, document:
- Problem it solves and why Blender-native tools are insufficient.
- Name, source URL, version/commit, and license.
- OS/runtime/hardware dependencies.
- Input and output formats.
- Integration adapter and data-loss risks.
- Smoke-test result and known limitations.
- Fallback procedure.

If these items are unknown, the solver remains an unapproved research candidate.
