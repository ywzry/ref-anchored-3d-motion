# 3D Quadruped Motion Troubleshooting & Quantitative QA Checklist

## 1. Six High-Frequency Failure Signatures & Exact Fixes

| Symptom | Common Misdiagnosis | Real Root Cause | Verified Fix |
| :--- | :--- | :--- | :--- |
| **All 4 paws float 10–30 cm above flat ground** | "IK threshold is too small" or "overall body height needs lowering" | **Double sole-offset**: Caller adds ankle-to-pad offset to ground height, and IK solver adds it again | Single-owner coordinate contract: pass **ground pad contact point** to IK; convert to ankle joint inside IK only |
| **Manual clip picker snaps back to Idle** | "Dropdown binding is broken" | `autoGait` loop overwrites manual clip selection every frame | Gate `autoGait` behind explicit mode state; pause auto-override in manual preview |
| **Production build loses all retargeted clips** | "Retargeting code failed" | Runtime fetches motion JSON from `src/motion/`, which Vite does not copy to `dist/` | Place motion JSON in `public/` or import statically so Vite bundles it into `dist/` |
| **Right front toes stretch when jaw opens (Roar)** | "Animation clip corrupted" | Stray jaw bone skinning weights leaked onto foot vertices in source GLB | In-memory vertex weight sanitizer: zero jaw weight on vertices near paw & far from jaw, renormalize remaining leg weights |
| **Native Jump / Walk explodes or stays glued to ground** | "Model has no valid clips" | GLB rotation track declares `float32` accessor but stores 16-bit signed normalized quaternions + padding | Validate byte stride/padding/range on load, decode normalized int16 quaternions, assert `|q| ≈ 1.0` |
| **Sit/Lie paws point skyward (60°–70°) & forearms hover** | "Just lower the paw target" | Blind IK pulls paws back under shoulders & ignores reference limb-folding geometry | Measure **standard-motion reference GLB** (elbow angle, paw-sole inclination, forearm contact order) and rebuild target pose by bone length |

## 2. Quantitative Acceptance Benchmarks (Reference Thresholds)

Use these concrete thresholds to gate production releases instead of eyeballing:

- **Flat Idle Grounding**: All 4 skinned paw-pad minimum distances within `±1 mm` (`0.001 m`) of `y = 0`.
- **Sit/Lie Paw Sole Inclination**: Hind paw sole tilt angle `< 15°` (preventing `65°+` upturned claws).
- **Clip Transition Smoothness**:
  - Single-frame pelvis vertical delta at 24 fps `< 10 cm` across `> 99%` of directed clip-switch pairs.
  - Auto-chain seam first-frame max joint displacement `< 3.5 cm` (down from `24–59 cm`).
- **Paw Anti-Clipping**: `0` cross-leg paw/distal-limb mesh intersections and `0` paw inversions across targeted gait/sit/lie/pounce frames.
- **Tail Secondary Dynamics**: Non-zero inertial lag during jump takeoff (~15–20 cm relative tip lag) and damped rebound on landing, with bone-length drift `< 1%` across 24 / 30 / 60 fps.
- **Terrain Tolerance**: Explicit documented boundary (e.g., `2–3 cm` brief edge overlap acceptable on steep steps/logs, verified via Rapier + skinned vertices).

## 3. Recommended Verification Script Architecture

Split QA into fast, scoped scripts so engineers never waste time running full suites on micro-edits:

1. `npm run verify` — Production `dist/` boot, UI controls, panel hotkeys, mobile viewport (`320px`), asset loading, manual rig-map import.
2. `npm run check:feet` — Deterministic skinned-vertex paw grounding, manual target lift calibration (e.g., `+15 cm` → `14.9 cm`), joint bend direction.
3. `npm run check:transitions` — Directed clip-switch matrix (all pairs × 3 start phases × first 8 frames) + auto-chain seams.
4. `npm run check:tail` — Paired jump vs. non-jump tail tip inertia & bone-length conservation at 24 / 30 / 60 fps.
5. `npm run check:terrain` — Slope, stairs, and log obstacle contact with Rapier collision queries.
6. `scripts/record-comparison.mjs` — Deterministic side-by-side Before/After MP4 capture from two production builds.
