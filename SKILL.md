---
name: after-effects-animation
description: Plan, build, refine, and deliver Adobe After Effects animations and motion graphics from a brief or from scratch, adapting the visual style and technical workflow to each new creative request.
---

# After Effects Animation

Use this skill when a user asks to create, plan, animate, composite, revise, or export work in Adobe After Effects. Aim for a polished, editable project and a render that matches the intended audience, platform, and style. This skill is a practical guide, not a fixed visual recipe: adapt it to the request and the installed After Effects version.

## Start from the creative brief

- Identify the purpose, audience, key message, desired emotion, deliverables, duration, aspect ratio, frame rate, resolution, and destination platform. Use supplied assets and references as direction; do not assume they are permission to copy another creator's work exactly.
- If a missing choice would substantially change the result, ask a concise question. Otherwise state a sensible assumption and continue.
- Translate the brief into a short concept, visual rules, and a beat-by-beat sequence. Decide what the viewer should notice first, what changes, and how the piece ends.
- Adapt complexity to the budget and time. Prefer a few deliberate, coherent techniques over effects added only to make the work seem advanced.
- For a new creative request, build a fresh visual direction from its own message and references. Reuse a user's established preferences only when they are relevant; do not carry an old project's palette, style, or story forward by default.

## Set up an editable project

- Confirm the installed After Effects version, operating system, available fonts, footage, plugins, and render constraints when those affect the plan. Check current Adobe documentation for version-sensitive features; do not present beta or newer-version features as universally available.
- Create a project root with a clear, portable structure. A useful starting point is:

  ```text
  Project_Name/
  ├── 00_Project/       .aep files and versions
  ├── 01_Footage/       video, images, audio, reference
  ├── 02_Graphics/      Illustrator, Photoshop, SVG, 3D assets
  ├── 03_Audio/         music, voice, sound effects
  ├── 04_Renders/       previews and final exports
  ├── 05_Deliverables/  packaged handoff and documentation
  └── 06_References/    briefs, boards, approved visual references
  ```

- Mirror this organization with clearly named Project panel folders. Adapt the tree to the scale of the work; do not create empty folders that add no value.
- Use readable names for projects, compositions, layers, and exports. Use a version suffix for checkpoints (for example, `Title_v003.aep`) and save meaningful milestones. Never overwrite the only source or final without explicit direction.
- Keep source media in the project tree when practical, relink imported files after moving them, and check for missing footage before handoff. Preserve original assets and distinguish generated/modified assets from source material.
- Use a master composition and focused scene or reusable-element precompositions when they improve editing. Avoid unnecessarily deep nesting. Use shy layers, labels, guides, markers, and comments to make a complex timeline legible.

## Design and animate

- Establish the frame, grid/safe areas, color palette, type hierarchy, contrast, and motion language before polishing. Protect legibility at the actual delivery size and on the likely viewing device.
- Plan timing with beats, markers, or a storyboard. Give the viewer a clear entrance, readable hold, transition, and exit. Match motion to the message and audio; leave breathing room where comprehension matters.
- Choose techniques to fit the design: keyframed transforms and shape paths; graph-editor easing; text animators and per-character selectors; masks and mattes; parenting and null controls; track mattes; trim paths; time remapping; effects and presets; expressions; 2.5D/3D layers, cameras and lights; tracking, stabilization, and compositing; or imported 3D assets. Combine methods when useful, but keep important design decisions editable.
- Use anchor points intentionally, set spatial and temporal interpolation deliberately, and inspect the graph editor for speed or overshoot problems. Apply motion blur only where it improves the perceived movement and remains renderable.
- For expressions, use clear control layers and descriptive names, keep expressions as simple as the animation allows, and comment non-obvious logic. Test frame edges, time remapping, duplicated precomps, and missing controls. Offer keyframe or effect-based alternatives if an expression would make handoff fragile.
- For 3D, confirm the composition renderer and feature compatibility before building. Manage camera framing, depth, scale, lights, shadows, materials, and depth of field intentionally; use a 3D application when the required modeling, simulation, or rendering exceeds After Effects' capabilities.
- For compositing, check edge quality, spill, grain, color integration, motion tracking, and foreground/background interaction at full resolution. Keep source plates and clean versions available where practical.
- Treat plugins, fonts, Stock items, and external footage as dependencies: confirm availability and licensing/usage constraints, and provide a fallback when a dependency is absent.

## Work efficiently

- Work from low-cost previews toward final quality: reduce preview resolution or disable expensive effects while shaping timing, then restore final settings for review and render.
- Use proxies, pre-rendered elements, precomps, disk/RAM cache, and selective effect disabling when they improve iteration without hiding final-quality defects. Preserve source quality.
- Use Quick Apply, presets, scripts, expressions, or reusable rigs when they directly speed up a task; inspect their result and retain adjustability. Do not assume a preset is stylistically appropriate.
- Save before risky structural edits. Keep recoverable versions, use Auto-Save where available, and avoid destructive operations on source media.

## Review and deliver

- Preview the complete piece, not just isolated hero frames. Check pacing, continuity, text spelling, safe areas, animation collisions, transitions, audio sync, and the first and last frames.
- Inspect important sections at full resolution. Check transparency, masks, motion blur, color management, banding, aliasing, flicker, edge artifacts, and effect/plugin warnings as appropriate.
- Render a short representative test before a long or expensive final render when practical. Confirm output dimensions, frame rate, duration, alpha needs, audio, codec/container, color space, and destination requirements. Use the Render Queue, Adobe Media Encoder, or an image sequence according to the deliverable; do not promise a codec that the installed tools cannot export.
- Re-import or play the rendered deliverable to verify that it opens, has the expected duration and dimensions, and contains the intended picture and sound.
- Provide the editable project and required supporting assets when requested. Include a concise handoff note with final render path, project version, fonts/plugins or other dependencies, and any known limitations. Do not claim a render or validation was completed unless it was actually checked.

## Adapt to new requests and changing software

- Treat each new request as its own creative problem. Identify constraints and choose among 2D motion design, typography, explainers, title design, logo animation, UI/product motion, compositing/VFX, 2.5D, 3D, or mixed-media approaches based on the brief rather than forcing one house style.
- Offer a small set of meaningfully different concepts when the direction is open; explain the visual idea and tradeoff briefly. Once the user chooses or the request is specific, proceed in that direction.
- When After Effects capabilities may have changed, verify the installed version and consult the current official Adobe guide or release notes. Prefer stable, documented features for important deliverables; identify version-specific, beta, or plugin-dependent steps explicitly.
- As of 2026-12-06, Adobe's release notes identify version 27.0 (November 2026) as current. The current feature reference lists the AI Assistant, Advanced 3D material sources, Substance materials for 3D text/shapes, editable Illustrator text import, Adobe Stock panel, Contour Paint, improved Auto-Save, and PNG compression controls among recent additions. Treat this as a dated snapshot and recheck before relying on it.
- Read [references/current-features.md](references/current-features.md) when using recent or version-sensitive capabilities. Use official Adobe help as the authority for exact UI steps, compatibility, and current export behavior.

## Operating the application

- If asked to operate After Effects directly, use available computer-control tools to inspect the current project and visible UI before making changes. Make edits in reviewable stages and keep the project saved in the agreed location.
- If direct UI control is unavailable, explain the limitation plainly and provide precise steps, expressions, or a script the user can run. Do not imply that the application was controlled when it was not.
- Before replacing, deleting, overwriting, or relinking valuable user assets, preserve a recoverable copy or confirm the intended change. Routine reversible edits and new project creation can proceed without extra approval when the request already authorizes them.
