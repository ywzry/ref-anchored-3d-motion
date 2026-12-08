---
name: ref-anchored-3d-motion
description: >-
  Reference-anchored 3D skeletal animation retargeting, IK foot-grounding,
  motion transition smoothing, and quantitative QA workflow for quadrupeds and
  3D characters (Three.js / WebGL / GLB). Use when fixing floating paws, mesh
  interpenetration, unnatural sitting/lying poses, jerky clip transitions,
  flipped/overlapping paws, or rigging/retargeting a 3D animal or character
  model using a standard-motion reference GLB.
---

# Reference-Anchored 3D Motion & Retargeting Workflow

## Core Philosophy

AI fails at 3D character/animal animation when asked to **improvise spatial poses from scratch**. Guessing joint angles, contact thresholds, or sitting/lying postures in open 3D space produces high randomness: floating limbs, upturned paws, knee/elbow inversions, and jerky height pops.

**The cure is Reference-Anchored Engineering:**
1. **Anchor on a Standard-Motion Reference Model** (e.g., a clean rigged reference GLB with verified locomotion, jump, and sit/lie frames) to collapse AI's spatial randomness into measurable geometric constraints.
2. **Isolate Root Causes with 3-Layer Ablation** instead of blind trial-and-error patching.
3. **Verify on Deformed Skinned Vertices & Production Builds**, never trusting dev-server HTTP 200 or bone-origin approximations.
4. **Communicate Visually & Retest Incrementally** with annotated screenshots and side-by-side split-screen videos.

---

## Phase 1: Pre-Flight Audit & Production Parity (Avoid False Greens)

Before tuning any motion parameter, verify the **actual production bundle** (`dist/`), not just dev mode:

1. **Asset & Bundle Integrity**
   - Confirm extracted motion JSONs, rig maps, and GLB assets are copied into `dist/` and requested via valid relative URLs.
   - Run `tsc --noEmit` and full `npm run build` before any visual QA.
2. **UI & Control Binding Sanity**
   - Verify manual clip selectors do not get silently overwritten every frame by an `autoGait` loop.
   - Verify all panel toggles, hotkeys (`Esc`, `H`), and narrow/mobile viewports work in the built bundle.
3. **Source GLB Binary & Skinning Hygiene**
   - **Check animation track encoding**: Some exported GLBs declare rotation tracks as `float32` while storing 16-bit signed normalized quaternions + padding. Validate finite values and unit quaternion norm (`|q| ≈ 1.0`) across all keyframes.
   - **Check stray skinning weights**: Inspect whether distal limb vertices (e.g., toes/paws) accidentally carry weights from distant bones (e.g., jaw/tail) that deform feet during unrelated actions (e.g., roaring). Clean weights in memory without mutating the source GLB.

---

## Phase 2: Reference-Model Anchoring (Eliminating AI Randomness)

Whenever a posture or gait looks "off" (especially complex multi-contact poses like **sitting, lying down, pouncing, or walk-to-run transitions**), **stop guessing angles** and measure a standard-motion reference GLB:

1. **Extract Normalized Geometric Targets from the Reference GLB**
   Measure at the exact matching phase (e.g., settled sit frame, settled lie frame, takeoff/landing frames), normalized by each model's standing shoulder/hip height:
   - **Trunk pitch angle**: Pelvis → chest line pitch (positive = upward, negative = downward).
   - **Limb extension ratio**: Horizontal paw offset relative to upper-arm/hip root divided by standing root height.
   - **Joint interior angles**: 3-point elbow, knee, and hock/tarsus flexion angles (left & right).
   - **Paw sole inclination angle**: Angle between the paw pad plane and ground plane (prevents upturned claws during sit/lie).
   - **Contact order & load-bearing phase**: Which body segment touches ground first (e.g., forearm vs. paw pad in lying down; front paws first then hind tuck in pounce-to-sit).
2. **Adapt by Target Bone Lengths (Never Copy Raw World Positions)**
   - Preserve the reference model's **folding direction, joint angle targets, and contact sequence**, while scaling reach and clearance to the target skeleton's actual bone segment lengths and skin thickness.
   - When the reference lacks a specific pose (e.g., has sit but no full lie), inherit its limb-folding chirality/direction and solve forearm/paw ground contact from the target's skinned mesh.

---

## Phase 3: 3-Layer Ablation Diagnosis (Never Blind-Patch)

When target motion diverges from the reference, **never tweak IK thresholds blindly**. Always capture a **3-Layer Measurement** at the exact same source timestamp:

| Layer | What It Captures | What Divergence Here Proves |
| :--- | :--- | :--- |
| **Layer 0: Reference GLB** | Ground-truth standard pose & contact order | Baseline target geometry |
| **Layer 1: Retargeted Raw** | Target skeleton immediately after retargeting, **before** body-height & leg IK | Skeleton axis mapping, bind-pose offset, or bone-ratio mismatch |
| **Layer 2: Final Solved** | Target mesh after body-height, leg IK, terrain, and skinning deformation | IK over-pulling, contact threshold bugs, or double-offset errors |

**High-Frequency Root Causes to Check First:**
- **Double Sole-Offset Bug**: Caller adds paw-pad-to-ankle height to the ground target, and the IK solver adds it a second time → limbs float `10–30 cm` above ground. Pass ground contact point once and convert to joint target strictly inside one owner.
- **Hardcoded Absolute Contact Thresholds**: Using a fixed height (e.g., `0.115 m`) to decide stance vs. swing skips IK on taller or differently scaled skeletons. Always normalize thresholds relative to leg/shoulder height.
- **Stance-Swap Pelvis Drop**: Pressing the body root down immediately when a new stance leg cannot reach its target causes `5–10 cm` single-frame drops during straight running. Smooth body-height recovery and preserve stance handoff.
- **Skin vs. Bone-Origin Gap**: Ankle bone origin sits far above the actual paw pad. Measure contact on **actual deformed skinned vertices** of the paw pad, forearm, chest, and rump.

---

## Phase 4: Motion Continuity, Secondary Dynamics & Anti-Clipping

1. **Velocity-Preserving Clip Transitions**
   - Do not blend only the static last pose of the previous clip; carry forward **pelvis vertical velocity** and **stance-foot records** across clip switches so transitions (e.g., run → sit, sit → stand, brake → idle) have continuous momentum.
   - Target metric: Keep single-frame pelvis vertical jump under `10 cm` (at 24 fps) and seam first-frame max joint displacement under `3–4 cm` across all directed clip-switch pairs.
2. **Biological Tail Dynamics**
   - Constrain tail segments to measured bone lengths with graduated stiffness and damping from base to tip.
   - Drive secondary inertia from world-space pelvis/tail-root acceleration, turning yaw, and ground clearance (delayed lift on jump takeoff, follow-through rebound on landing, natural side drape when sitting).
   - Check tail-ground contact via **skinned vertices**, not just tail bone origins.
3. **Paw Overlap, Interpenetration & Flip Prevention**
   - During swing phase, preserve natural toe flexion; flatten paw pad to ground normal only during stance contact.
   - Run cross-leg paw/distal-limb mesh intersection and left/right crossover checks across full gait and transition cycles.

---

## Phase 5: Visual Alignment & Scoped Regression QA

1. **Annotated Screenshot Alignment Before Heavy Rework**
   - When the user reports "something looks weird" in 3D, never guess from text alone. Capture side + front views at the exact problematic frame, draw numbered callouts (`① ② ③ ④`), and confirm which specific anomaly matches the user's perception.
2. **Scoped Incremental Verification**
   - After fixing a localized issue (e.g., sit/lie paws or run paw-crossing), **only re-verify the affected clips/frames** (e.g., 500–1000 targeted frames) instead of rerunning the entire test suite on every minor edit.
   - Reserve full-matrix regression (all clips, 500+ switch pairs, all terrains, mobile/desktop UI) for milestone sign-off.
3. **Side-by-Side Proof Video**
   - Render Before vs. After from actual production builds using **identical camera, model, terrain, input timing, and frame rate**, composited side-by-side so visual improvement is undeniable at a glance.

---

## Reference Guides

- See [references/troubleshooting-checklist.md](references/troubleshooting-checklist.md) for the concrete bug signatures, quantitative thresholds, and verification scripts blueprint.
- See [references/codex-vs-workbuddy-postmortem.md](references/codex-vs-workbuddy-postmortem.md) for the real-world case study comparing why reference-anchored verification succeeded where unanchored trial-and-error failed.
