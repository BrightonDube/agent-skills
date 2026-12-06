---
name: drawing-cartoon-characters
description: Use when creating individual cartoon character assets for animated short films, reusable character poses, transparent PNG sprites, walk cycles, expressions, mouth shapes for lip sync, or character interactions.
---

# Drawing Cartoon Characters for Animation

## Overview

Create production-quality individual character drawings, not decorative contact sheets. Lock identity first; draw real changes in anatomy, expression and perspective; verify every asset before handoff. This applies to humans, animals, robots and imaginary characters in any genre or illustration style.

## Workflow

1. **Define:** establish character role, personality, anatomy, style, palette, clothing, scale, intended camera angles and required actions. Use supplied references as the source of truth. Infer nonessential details and record assumptions.
2. **Lock:** draw a master full-body character and turnaround. Record approved features, proportions, handedness, accessories and lighting in a character bible. Reference the same master in every subsequent generation. For multiple characters, establish relative heights and common art direction.
3. **Plan:** break the storyboard into actions, contact poses, reaction poses, transitions and camera angles. Prioritise reusable assets before episode-specific variations.
4. **Draw:** generate each final pose as its own high-resolution image using an image-generation or illustration tool. Keep reference sheets separate from deliverable sprites. Use the approved master and adjacent frames as references; redraw changed limbs and viewpoints rather than stretching a static figure.
5. **Separate:** export genuine RGBA PNGs with transparent backgrounds, independent props and facial layers where needed. Keep a common canvas, registration point and scale for frames in each sequence.
6. **Verify:** inspect individual assets on light and dark backgrounds and preview motion and dialogue sequences at playback speed. Regenerate defective assets. Deliver files, manifest and any unresolved limitations.

## Asset coverage

| Category | Default production coverage |
|---|---|
| Turnaround | Front, rear, both profiles, both front three-quarter views; rear three-quarter views if needed |
| Acting | Neutral, listening, speaking, pointing, open palm, nod, shrug, thinking, laughing, reaction poses |
| Expressions | Neutral, happy, sad, surprised, angry, worried, confused, determined; independent blink and gaze assets |
| Locomotion | Contact, down, passing, up on both halves of the stride; intermediate drawings for smooth movement; start, stop and turn |
| Props | Grasp, lift, use, release and recovery; separate prop art; accurate contact and occlusion |
| Dialogue | Registered mouth-only overlays or fixed-angle interchangeable lower-face layers; closed-mouth idle and expression variants |
| Interactions | Matching eye lines, facing directions, relative scale and contact poses for each participant |

## Non-negotiable deliverable contract

- One character in one pose per final sprite file. Paired reference drawings and contact sheets are optional previews, never substitutes for individual assets.
- Full body visible for body poses; no cropping of hair, hands, feet or accessories. Use a full-body canvas of roughly 2048 pixels tall or larger where supported, adapting resolution to the intended shot and reporting actual native dimensions. Upscaling alone is not new detail.
- Actual alpha transparency, not white backgrounds or painted checkerboards. Remove stray pixels and edge halos without erasing intentional pale details.
- No text, borders, labels, watermarks, scenery or baked ground shadows on character sprites. Export optional shadows separately.
- Preserve character identity, outfit, line quality, colour, proportions and style. Keep hands, limbs and anatomy plausible for the chosen design.
- For animation sequences, preserve canvas dimensions, ground line, camera angle and anchor. Use real pose changes with stable contact points. Never mirror asymmetric features or text without correction.

## Motion and performance reference

Use eight fundamental walking key poses in order: left contact, left down, left passing, left up, right contact, right down, right passing, right up. Add intermediates to reach 12–16 frames per cycle when useful. Normal walking retains at least one supporting foot; airborne phases belong to running or jumping. Keep the planted foot stable in world space while the body advances. Animate hair, tails, fabric and carried objects with restrained follow-through.

For gestures and prop use, draw anticipation, action/contact, hold and recovery. A writing hand must grip the pen and its tip must meet the writing surface. For conversation, draw the speaker facing the listener, with separate listener reactions. Preserve gaze, handedness and prop continuity across cuts.

## Lip-sync assets

Use a fixed head angle and identical registration for each mouth set. Do not regenerate or replace the entire head for each phoneme: that causes face and hair jitter. Separate eyes, brows, jaw/mouth and body where the animation workflow permits. Draw a compatible closed-mouth base and ensure overlays cover the original mouth without visible seams. For digital faces, keep the faceplate fixed and animate mouth graphics independently.

If using Rhubarb Lip Sync, match its mouth cue convention:

| Cue | Drawing |
|---|---|
| X | Relaxed closed mouth / silence |
| A | Closed lips for M/B/P |
| B | Slightly open, teeth close together |
| C | Medium-open vowel |
| D | Wide-open AH |
| E | Rounded open vowel |
| F | Puckered OO/W |
| G | Upper teeth on lower lip for F/V |
| H | Tongue raised for L |

Use all extended cues when supported. Match the actual lip-sync engine's mapping if using another tool. Generate cues from the final audio and review against speech, especially closures and silence. Facial emotion is a separate animation channel; do not substitute laughing or surprised faces for phonetic mouth shapes.

## Generation request template

> Draw ONE isolated [character ID] in [approved style], using the attached master reference. Exact camera angle: [angle]. Pose/action: [anatomical description, weight-bearing foot, hand positions, gaze, expression]. Keep all identity details unchanged. Full figure with margin, fixed scale and registration relative to the sequence reference. High-resolution transparent RGBA background. No labels, borders, other characters or scenery. Produce a genuine new drawing of this pose, not a warped copy.

For a mouth overlay, specify the exact cue, fixed reference face and overlay bounds instead of requesting a full-body sprite.

## File layout and handoff

```text
characters/<character-id>/
  reference/character-bible.md
  reference/turnaround.png
  poses/standing-3q-right.png
  motion/walk-right/0001.png
  faces/3q-right/mouth-A.png
  faces/3q-right/mouth-X.png
  props/
  previews/
  manifest.json
```

Manifest fields: asset ID, relative path, character ID, category, view, facing direction, action, sequence/frame, canvas size, anchor coordinates, native resolution, source/reference version, usage rights, and QA status. Record timing for animated sequences. Keep editable layered sources when available; never claim a flattened PNG is a rig.

## Acceptance checks

- Inspect PNG alpha channels and confirm transparent exterior, opaque interior and clean edges.
- Compare each asset against the master at equal scale. Inspect eyes, hands, clothing, accessories and anatomy.
- Check sequence registration and preview a full loop for jumps, sliding, discontinuities or unintended changes in identity.
- Preview mouth swaps on a stationary head and a spoken line using final audio. Mouth motion must not change head position or alter unrelated facial features.
- Inspect contact poses and interaction eyelines. Confirm the manifest points to existing files.
- Report actual file counts, dimensions, failed checks and missing assets. If image tools are unavailable, provide a production plan and prompts, not a claim of completed art.

## Common mistakes

| Failure | Correction |
|---|---|
| A labelled pose sheet delivered as production art | Export separate clean sprites at useful native resolution |
| Background appears transparent but is baked in | Inspect alpha and composite on contrasting colours |
| Walking created by sliding or stretching one pose | Draw anatomical keyframes and register the feet |
| Head flickers during speech | Use fixed-angle, registered mouth layers |
| Character design changes between frames | Reuse locked references and reject drifting frames |
| Deadline pressure leads to incomplete assets | Deliver verified partial assets and explicitly list missing ones |

## Example

For a restaurant manager talking to a robot, draw each character independently in matching three-quarter views. Register the manager's closed-mouth head and mouth overlays, draw separate clipboard writing and listening poses, and animate the robot's digital mouth on its fixed faceplate. Verify that the pen contacts paper and both characters look toward each other. Deliver individual files, not the reference board.
