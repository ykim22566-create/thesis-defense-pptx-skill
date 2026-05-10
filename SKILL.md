---
name: thesis-defense-pptx
description: "Create a high-quality editable thesis defense PPTX from a final thesis .docx, optional project/spec files, and thesis figures. Use when Codex or a Claude-compatible skill runner needs to turn a graduation thesis into a defense-ready slide deck with three hard checkpoints: outline approval, design-plan approval, and final PPTX generation. Also use when the workflow must reuse thesis images, check whether Codex Presentations or Claude pptx capability is available, and stop with explicit install-and-resume instructions when the final PPTX backend is missing."
---

# Thesis Defense PPTX

## Overview

Turn a thesis package into a formal defense PPT workflow that is optimized for
editable `.pptx` delivery rather than HTML slides.

This skill intentionally **internalizes** the useful part of `frontend-slides`:
style discovery, anti-generic design rules, and structured visual planning. Do
not require `frontend-slides` as a runtime dependency.

The final slide build still requires a real PPTX-capable backend:

- In Codex: `Presentations`
- In Claude-compatible environments: a `pptx` skill or equivalent PPTX runner

If the final backend is missing, stop cleanly after producing the outline and
design plan, then follow [install-and-recovery.md](references/install-and-recovery.md).

## Operating Rules

- Treat the thesis `.docx` as the primary source of truth.
- Treat optional `PROJECT_SPEC`, `DEV_SPEC`, handoff notes, or thesis repo docs
  as secondary sources that fill technical detail.
- Reuse thesis figures and tables deliberately. Do not add decorative stock
  imagery.
- Optimize for a real defense setting: selective, paced, and readable under a
  time limit.
- Preserve three hard checkpoints:
  1. outline approval
  2. design-plan approval
  3. final PPTX generation
- Never skip a checkpoint unless the user explicitly says to skip it.
- If details are missing, ask only the minimum blocking question and then
  continue.

## Workflow

### Phase 0: Detect Environment And Final Capability

Start by identifying which execution branch is available.

#### Codex branch

Use the Codex branch when the current environment exposes the `Presentations`
plugin/skill or clearly indicates Codex-native presentation generation.

#### Claude-compatible branch

Use the Claude branch when the environment exposes a `pptx` skill or an
equivalent presentation skill that produces real `.pptx` files.

#### Important constraint

This skill file is authored for Codex installation, but the workflow is written
so it can be copied into a Claude-compatible skill system later. Do not claim
that Codex and Claude skills auto-sync or auto-install across products.

#### If final PPTX capability is missing

Do not fake the last step. Instead:

1. Continue only far enough to produce the outline and design-plan files.
2. Tell the user explicitly which capability is missing:
   - `Presentations` for Codex
   - `pptx` for Claude-compatible runners
3. Give the install-and-resume tutorial from
   [install-and-recovery.md](references/install-and-recovery.md).
4. Tell the user exactly which files are already prepared and that they can
   resume from the PPTX generation phase after installation.

### Phase 1: Gather Inputs

Required input:

- final thesis `.docx`
- cover-slide identity information:
  - name
  - student ID
  - major
  - school/college
  - advisor

Optional but useful inputs:

- extra charts, figures, screenshots, or tables the user wants to upload
- school logo image for the cover slide
- `PROJECT_SPEC.md`
- `DEV_SPEC.md`
- handoff docs
- previous proposal/defense decks
- school template or faculty template
- requested defense duration

If the user did not provide a defense duration, ask for it first. Use that to
derive the target slide count. A practical default is:

- 8 minutes: 11-13 slides
- 10 minutes: 13-15 slides
- 12 minutes: 15-17 slides

Before drafting the outline, explicitly collect or confirm the cover-slide
identity information:

- name
- student ID
- major
- school/college
- advisor

Also ask whether the user wants to provide a school logo image for the cover.
Treat the logo as optional, but remind the user that supplying the official logo
usually improves the final cover slide.

Before drafting the outline, explicitly ask whether the user has any extra
charts, figures, screenshots, or tables that should be considered in addition
to the images already present in the thesis. Do this before locking the outline
so those materials can influence slide selection and pacing.

Read the thesis carefully enough to understand:

- problem background
- practical motivation
- system architecture
- innovation points
- evaluation setup
- key result numbers
- limitations
- which thesis figures and tables should appear on which slides
- whether any uploaded extra visuals should replace or supplement thesis figures

Do not read only extracted text if that would lose figure context. Inspect the
document visually when needed so image reuse decisions are grounded in the real
thesis layout.

Create or update these working files in the user workspace:

- `答辩PPT详细大纲_V1.md`
- `答辩PPT风格方案_V1.md`
- `答辩PPT工作流状态.md`

Record in `答辩PPT工作流状态.md`:

- thesis source path
- optional supporting source paths
- target duration
- target slide count
- detected environment branch
- whether final PPTX capability is available
- current completed phase

### Phase 2: Build The Detailed Outline

Generate a detailed markdown outline in `答辩PPT详细大纲_V1.md`.

The outline must:

- include a cover slide
- include a directory/agenda slide unless the user explicitly asks to omit it
- fit the requested defense duration
- usually land around 14 slides for a 10-minute thesis defense
- make tradeoffs instead of summarizing the whole thesis evenly
- explicitly indicate which thesis figure/table is reused on each slide
- explicitly indicate when a user-uploaded extra visual is preferred over a
  thesis figure
- distinguish slide title, key message, content bullets, and suggested visual
- surface the numbers the committee should remember
- keep technical rigor without turning into a paper-reading dump

Each slide entry should normally contain:

- slide number
- slide title
- slide goal
- 2-5 bullet points
- image/table reuse note
- extra visual note when applicable
- optional speaker emphasis note

The cover slide entry should additionally record:

- thesis title
- name
- student ID
- advisor
- school/college
- major
- whether a school logo is provided

The directory slide should summarize the major sections of the talk rather than
copying the full paper table of contents.

After drafting the outline:

1. Show the structure to the user.
2. Explicitly tell them this checkpoint directly affects final PPT quality.
3. Ask them to inspect the outline carefully and request edits before any slide
   design or PPTX generation starts.

Stop here until the user clearly approves or requests changes.

### Phase 3: Build The Design Plan

After the outline is approved, generate `答辩PPT风格方案_V1.md`.

This phase should reuse the internalized style-discovery logic from
`frontend-slides`, but adapt it for native PPTX output rather than HTML.

Read [design-system.md](references/design-system.md) before writing the plan.

The design plan must specify:

- overall tone and audience fit
- color palette
- typography
- page grid and margins
- title style
- chart rules
- table rules
- figure usage rules
- per-slide layout guidance tied to the approved outline
- explicit "do not do" constraints that prevent generic or flashy output

The plan should be concrete enough that a downstream PPTX builder can execute
it with little ambiguity, but should not generate the final slides yet.

After drafting the design plan:

1. show it to the user
2. ask for explicit approval
3. do not generate PPTX until the user confirms

Stop here until approved.

### Phase 4: Generate The Final PPTX

Only enter this phase after:

- the outline is approved
- the design plan is approved
- a real PPTX backend is available

Use the thesis and optional spec files as source material. Use the approved
outline and design plan as execution constraints.

Apply these rules:

- Generate a real editable `.pptx`, never HTML as the final deliverable.
- Use thesis figures at original aspect ratio.
- Prefer native text boxes, tables, charts, and shapes over flattened images.
- Keep the deck in `16:9`.
- Reuse the strongest thesis visuals rather than redrawing everything.
- If the outline leaves a detail underspecified, look it up in the thesis/spec
  first; only fall back to code if the needed fact is absent.
- Keep per-slide text tight. Dense pages should still be scannable in a live
  defense.

For the Codex branch, route the actual slide build through `Presentations`.

For the Claude-compatible branch, route the actual slide build through the
available `pptx` skill.

The final output should include:

- final `.pptx`
- a short QA summary

Recommended final filename:

- `<student-name>_毕业答辩_V1.pptx`

If the user provides another naming convention, follow it.

### Phase 5: QA Before Completion

Before claiming completion, verify:

- the file is truly `.pptx`
- all slides fit the intended page bounds
- no thesis figure is stretched
- the core numbers are present and visually emphasized
- the outline/design-plan constraints were followed
- the deck still reads like a thesis defense, not a startup pitch deck

If something is missing, fix it before presenting the result.

## Missing-Capability Behavior

When the environment lacks the final PPTX backend, do not abandon the user with
a vague warning. Be explicit:

- name the missing capability
- say that the workflow has already prepared reusable intermediate files
- point them to [install-and-recovery.md](references/install-and-recovery.md)
- explain how to resume:
  rerun this skill with the same thesis file plus the approved outline and
  design-plan files, then continue from Phase 4

## Resource Files

- [design-system.md](references/design-system.md): the internalized
  `frontend-slides` style method adapted for thesis-defense PPTX work
- [install-and-recovery.md](references/install-and-recovery.md): what to tell
  the user when `Presentations` or Claude `pptx` capability is missing
