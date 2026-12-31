# Native PartDesign Multi-Rail Sweep: Stage 1 Technical Design

| | |
|---|---|
| Stage | 1: Coordination, Design and Feasibility |
| Date |  2026-12-31 |
| Status | Proposed, for maintainer review |
| Grant issue | [FreeCAD/FPA-grant-proposals#130](https://github.com/FreeCAD/FPA-grant-proposals/issues/130) |

## 1. Context and Goals

PartDesign currently supports only single-rail sweeps. Multi-rail work still needs the Curves workbench and a manual wrap into a Body.

**Goal.** A parametric Pipe mode that will take M >= 2 closed profiles and N >= 2 rails forming a full grid, and return a valid, non-self-intersecting `TopoDS_Solid` within 1e-3 mm of every input curve, or fail with a diagnostic.

**Not in the first release/prototype.** Single profiles (M = 1), open profiles, profiles with holes, and networks that are not a full grid. Mid-side rails can fold the surface, so the builder will detect folds and reject them.

**Deviation from the proposal.** The proposal said "one or more" profiles. The first release will require at least two (D4), because a single profile scaled along rails is ambiguous. Single-profile support remains planned for a later stage and will be built from generated sections with documented frame and scaling rules. I am raising this with the FPA reviewers in issue #130.

**Related work.** Two existing tools overlap with this one. The Curves workbench has Sweep2Rails and Gordon tools, and the Surface workbench has a draft Gordon tool (PR #31089) that offers either OCCT's Gordon or `occ_gordon`. This work differs by producing a parametric solid inside a PartDesign Body, with editable inputs, recompute, persistence, and diagnostics. I'll contact the Curves workbench maintainer and the author of PR #31089 about sharing the backend adapter. I won't copy code from either tool or from `occ_gordon` until the licensing review is complete.

**Terms.** *Builder*:MultiRailBuilder, the headless C++ module that will validate input, call the backend, verify the result and build the solid. 
*Adapter*: GordonEngine, the interface that will wrap the selected backend.
*Full grid*: every rail meets every profile exactly once, in the same order.
*Fold*: a region where the surface turns back over itself. 
*Mid-side rail*: a rail that meets a profile away from its corners.

**Tolerances.**
- `tol_output` = 1e-3 mm: largest allowed deviation of the final surface from any input curve.
- `tol_contact` <= `tol_output`: largest allowed rail/profile gap. The builder will never move input geometry, and will reject any backend snap larger than `tol_contact`.
- Closed profile: end points coincide within 1e-4 mm.
- Seam normal jump: provisionally 1 degree, to be set by Test 3.

## 2. Proposed Decisions

If no objection is posted in the discussion thread by 2027-01-18, the proposals below become the working decisions.

| # | Decision | Proposal | Rationale |
|---|----------|----------|-----------|
| D1 | Primary backend | OCCT `GeomFill_Gordon` | Built into OCCT 8, so no new dependency. The prototype confirms or revises this. |
| D2 | Minimum OCCT | 8.0.1 | 8.0.0p1 added `Status()`, `Report()` and `ExactOnly`. The 8.0.1 release notes cite more reliable closed-network contact selection, improved rational-network handling and stronger deviation validation. FreeCAD 26.3, released 3 December 2026, was slated to ship with OCCT 8.0.1. Test 10 compares the versions. |
| D3 | Integration | Add a `SweepType` property (`SingleSpine`, `MultiRail`) to `Pipe` | Reuses Body handling and the task panel, and avoids a second feature. The existing `Mode` property is unchanged. |
| D4 | Profile count | At least 2 | A single profile is ambiguous. |
| D5 | Approximate results | Reject outside 0.001 mm; use `ExactOnly` | Guarantees the tolerance. |
| D6 | `occ_gordon` | Not included unless older OCCT must be supported | The license question (Apache-2.0 vs LGPL-2.1-or-later) and accuracy concerns are open. It is also the fallback if a supported FreeCAD build ships OCCT older than 8.0.1. |

**Open question.** The Gordon status interface arrived in 8.0.0p1, but the closed-network fixes need 8.0.1. If any supported FreeCAD build ships an older OCCT, `MultiRail` will be disabled there with a clear message, and D6 is reopened.

**Questions for the maintainers**
1. Is adding a `SweepType` property to `Pipe` acceptable? (PartDesign maintainers)
2. Is OCCT 8.0.1 or later an acceptable minimum, given that 26.3 was slated to ship with it?
3. May `occ_gordon` (Apache-2.0) be vendored if D6 is reopened, and should any Gordon adapter be shared with the Surface workbench work?


## 3. Proposed Architecture

```
GUI        TaskPipeParameters (SweepType, rail list, diagnostics highlight)
Feature    PartDesign::Pipe -> ProfileBased / FeatureAddSub (Body, tip, placement)
Engine     MultiRailBuilder (plain C++, no GUI or Document dependencies)
Adapter    GordonEngine (status, deviation, snap distances)
Backend    GeomFill_Gordon (primary) | custom pipeline (fallback only)
```

Existing Pipe modes, including the auxiliary spine, will keep the `BRepOffsetAPI_MakePipeShell` path unchanged. Profiles will come from the existing `Sections` property, and rails from a new `GuideRails` property (`App::PropertyXLinkSubList`). An older FreeCAD cannot load the new property type, so how it reports a MultiRail document will be confirmed in testing.

**Accepted inputs.** Profiles and rails will be accepted as sketches or edge/wire sub-element references from Body features. Draft and Part objects via ShapeBinder or SubShapeBinder are a prototype goal and will otherwise be documented as unsupported; existing Pipe has known failures with binder profiles (FreeCAD issue #30464). Sketch constraints will not be preserved: the builder will use the solved sketch geometry, converted to a B-spline.

**Pipeline.** The builder will validate, canonicalize to compatible B-splines, match corners, call `GeomFill_Gordon` through the adapter in `ExactOnly` mode, smooth closed-profile seams if needed, run surface checks, cap and sew into a solid, then run solid checks. Smoothed output will be re-checked against `tol_output` and rejected if it fails. Stable element names on recompute are a goal that Test 9 will confirm.

**Input requirements.** The builder will reject any input that breaks these rules, with a message naming the profile or rail index.

| Requirement | Rule |
|-------------|------|
| Profile and rail count | M >= 2 profiles, N >= 2 rails |
| Closed profiles | End points coincide within 1e-4 mm |
| Full grid | Every rail meets every profile once, in the same order |
| Contact | Rail/profile gap <= `tol_contact` |
| Single wire | No profiles with holes |
| Geometry | Non-degenerate, non-self-intersecting profiles |

**Supported in Stage 1.** M >= 2 closed profiles with N >= 2 rails in a full grid, with rails on corners. Mid-side rails will be accepted, but folds will be detected and rejected. Single profiles are planned for a later stage. Open profiles, profiles with holes and non-grid networks are not supported.

**Face-name stability.** This is the other serious risk. A small edit could change the face layout of the result and break downstream features such as an attached fillet or sketch. Test 9 will nudge one dimension across any split-rule threshold and check that an attached fillet and sketch survive.

**Closed profiles.** These remain a main technical risk. Both OCCT 8 and `occ_gordon` were reported to lose seam continuity on closed-profile cases, so the design includes a seam-smoothing stage and a seam-angle tolerance set by Test 3.

## 4. Verification

After the adapter returns a surface, `MultiRailBuilder` will check the result itself, so the 1e-3 mm guarantee does not depend on the backend.

Before capping, the builder will run these surface-only checks:
- **Deviation.** Sample at least 200 points on each input curve, denser at corners, seams and high curvature. The check covers sampled points, not every point on the curve.
- **Folds.** Flag regions where the surface normal reverses.
- **Seam.** Check the seam normal angle against the Test 3 tolerance.

After cap and sew, it will run these solid checks:
- **Geometry.** Run `BRepAlgoAPI_Check` for self-intersection and `BRepCheck_Analyzer` for validity.
- **Volume.** Compare the `BRepGProp` volume with an independent surface integral.

A failed check will report the offending profile and rail indices.

## 5. Key Tests and Exit Criteria

The prototype will run on OCCT 8.0.1 and 8.0.2 (released 2026-11-22) and record the exact tag for every result.

| Test | Scenario | Pass condition |
|------|----------|----------------|
| 1 | 3x3 non-planar network | Deviation <= 1e-3 mm, valid solid, no folds |
| 2 | Rectangle corners, 2-4 rails | Sharp edges, deviation <= 1e-3 mm |
| 3 | Circles and the [reported closed-profile case](https://forum.freecad.org/t/integrating-gordon-surface-tool-into-surface-wb/85980/84) | Valid solid, seam normal jump <= the Test 3 tolerance |
| 4 | Irregular profiles, rails on corners and mid-side | No folds with rails on corners; mid-side folds detected and rejected |
| 5 | 4 profiles x 5 rails, non-planar | Interpolation and validity checks pass |
| 6 | Two-rail case vs a reference surface | Agrees with the reference within tolerance |
| 7 | Invalid inputs (each rule above) | Rejected with the expected diagnostic |
| 8 | Recompute and save/reload | Same result after reload |
| 9 | Element-map stability: nudge one dimension, then recompute with an attached fillet and sketch | Stable names; attached features survive |
| 10 | OCCT 8.0.0p1, 8.0.1 and 8.0.2 | Results recorded per version |

**Exit criteria**
- PartDesign maintainers have reviewed and agreed on D1-D3 and D6; FPA reviewers have accepted D4.
- A prototype has passed Tests 1-4 (Test 3 with a defined seam tolerance), with results in the Stage 1 report.
- The OCCT version shipped in the target FreeCAD release has been confirmed.
- The list of supported configurations and an implementation plan are published.

**Not yet covered.** OCCT versions before 8.0.1 (where `MultiRail` will be disabled); Linux and macOS.

## References

- OCCT releases: https://github.com/Open-Cascade-SAS/OCCT/releases
- OCCT `GeomFill_Gordon` reference: https://occt3d.com/dev/doc/refman/html/class_geom_fill___gordon.html
- `occ_gordon`: https://github.com/rainman110/occ_gordon
- FreeCAD issue #30464, AdditivePipe fails with a ShapeBinder profile: https://github.com/FreeCAD/FreeCAD/issues/30464
- FreeCAD source, `FeaturePipe.cpp`: https://github.com/FreeCAD/FreeCAD/blob/main/src/Mod/PartDesign/App/FeaturePipe.cpp
- Surface workbench Gordon PR: https://github.com/FreeCAD/FreeCAD/pull/31089
