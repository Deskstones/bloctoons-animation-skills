---
name: anti-ai-slop
description: >-
  Diagnose and prevent generic AI-video defects such as morphing, drift, foot sliding, unmotivated movement, robotic acting, illogical edits and flicker; use before and after generation.
---

# Anti Ai Slop

## Objective

Replace vague polish requests with observable defects and targeted corrective actions.

## Workflow

1. Before generation: set a clear shot objective, fixed reference IDs, start/end state, camera intent, duration and one main action. Avoid overloading a clip with competing requirements.
2. Review at normal speed to detect narrative or acting problems; review frame-by-frame at difficult contacts, closeups, cuts and effect accents.
3. Classify the failure: identity/geometry, motion/contact, temporal flicker, camera, acting, editorial continuity, sound or style. Identify exact timecode and evidence.
4. Correct cause, not symptoms: simplify shot, lock reference/control, shorten clip, separate effect layer, use held poses, improve anchors, cut earlier or adjust audio alignment.
5. Preserve approved assets and regenerate isolated shots or replace with a motivated insert when a generator cannot honor the request.
6. Recheck both neighboring shots, frame contacts, audio sync and final export. Explicitly flag unverified claims or tool limitations.

## Decision rule and failure modes

Avoid vague 'make it cinematic' retries, endless zoom, texture churn, floating objects and hallucinated branding/text.

## Original worked example

If a walking character floats, use shorter side-track coverage with visible ground contact, clear stance phases and fixed character scale; verify foot placement afterward.

## Acceptance criteria

Defect evidence is timecoded, fixes are testable, approved continuity remains unchanged and the final result is reviewed.

## Further reference

- [Technique and workflow reference](../../references/quality-rubric.md)
- [Body Mechanics](../body-mechanics/SKILL.md)
- [Continuity](../continuity/SKILL.md)
- [Quality Assurance](../quality-assurance/SKILL.md)
