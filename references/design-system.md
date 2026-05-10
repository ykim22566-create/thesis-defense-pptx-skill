# Thesis Defense PPTX Design System

Use this file when generating `答辩PPT风格方案_V1.md`.

## Purpose

Internalize the useful part of `frontend-slides` without depending on HTML
slide generation. The goal is to prevent generic, templated, or over-decorated
defense decks while still landing in a native `.pptx`.

## Design Philosophy

- Aim for restrained academic polish, not startup-demo energy.
- Use visual hierarchy to support the talk track, not to show off design.
- Favor editability, clarity, and committee readability over novelty.
- Make each slide feel intentional at thumbnail size and readable at full size.

## Anti-Generic Rules

- Do not use default corporate templates that could fit any unrelated topic.
- Do not use purple-on-white "AI" gradients by default.
- Do not add decorative icons, emojis, or abstract ornaments unless the user
  explicitly asks for them.
- Do not fill every empty area. Leave whitespace.
- Do not treat all slides as the same two-column template.

## Tone And Audience

Default audience assumption for thesis defense:

- mixed committee
- at least one technical evaluator
- limited time
- needs to understand both motivation and engineering substance

This implies:

- clean titles
- a visible storyline
- a small set of memorable numbers
- stronger emphasis on architecture, evaluation, and contribution than on
  generic market framing

## Design-Plan Contents

The generated design plan should lock down:

- style keywords
- audience fit
- page size and aspect ratio
- palette
- typography
- title treatment
- body text sizing guidance
- chart and table grammar
- image treatment
- page footer pattern
- slide-specific layout strategy
- explicit "avoid these mistakes" section

## Palette Guidance

Prefer a small palette:

- 1 primary
- 1 accent
- 1 optional secondary
- 2 neutrals
- 1 background

Do not exceed what the narrative needs.

## Typography Guidance

- Prefer dependable installed fonts over fragile custom fonts.
- Use one Chinese sans family for most text.
- Use a monospace font only for code, metrics, or technical identifiers when it
  materially improves readability.
- Maintain generous line spacing and enough contrast for projectors.

## Slide Rhythm Guidance

Vary layout by slide purpose:

- title/cover
- directory/agenda
- problem framing
- challenge or contribution summary
- architecture hero slide
- innovation slides
- evaluation slides
- demo slide
- conclusion slide
- Q&A

The deck should not feel like the same box repeated 15 times.

## Cover Slide Rules

- The cover slide should clearly show the thesis title and defense identity
  information.
- By default, include:
  - name
  - student ID
  - advisor
  - school/college
  - major
- If the user provides an official school logo, use it on the cover in a clean,
  restrained way.
- Do not invent a logo if one was not provided.
- Keep the cover formal and uncluttered.

## Directory Slide Rules

- Include a directory or agenda slide near the beginning unless the user
  explicitly asks to remove it.
- The directory should reflect the defense narrative, not mirror the thesis
  chapter list mechanically.
- Keep it short, typically 3-5 sections.

## Figure Reuse Rules

- Prefer original thesis figures and tables when they are already strong.
- If the user uploads extra visuals, evaluate them separately rather than
  treating them as automatic replacements for thesis figures.
- Use uploaded visuals when they improve legibility, recency, or demo value for
  oral defense.
- Preserve aspect ratio.
- Crop only when the crop improves legibility and does not distort meaning.
- If a thesis figure is too dense, consider splitting its information across
  multiple slides rather than shrinking it into illegibility.

## Data Display Rules

- Committee members remember a few numbers, not a wall of tables.
- Promote the strongest numbers with larger type and stronger contrast.
- Simplify charts if the full paper version is too dense for oral delivery.
- Use consistent chart colors and labels across slides.

## Visual Restraint Checklist

Before approving the design plan, verify:

- no decorative clutter
- no overuse of gradients
- no excessive color count
- no tiny text walls
- no distorted figures
- no startup-pitch visual language unless the user explicitly asks for it
