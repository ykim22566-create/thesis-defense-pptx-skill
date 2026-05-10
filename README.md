# Thesis Defense PPTX

A reusable skill for turning a final thesis `.docx` into:

- a detailed defense-slide outline
- a concrete visual design plan
- a final editable `.pptx` workflow

This skill is designed for thesis-defense use cases rather than generic pitch
decks. It internalizes the useful style-planning ideas from `frontend-slides`,
but the final `.pptx` still requires a real PPTX-capable backend:

- Codex: `Presentations`
- Claude-compatible skill runners: a `pptx` skill

## What It Does

The workflow enforces three checkpoints:

1. Approve the detailed outline
2. Approve the design plan
3. Generate the final `.pptx`

It also prompts for:

- defense duration
- extra uploaded charts or screenshots
- cover-slide information
  - name
  - student ID
  - major
  - school/college
  - advisor
- optional school logo

## Repo Structure

- `SKILL.md`: main workflow
- `agents/openai.yaml`: UI metadata
- `references/design-system.md`: visual-planning rules
- `references/install-and-recovery.md`: install and resume instructions when the final PPTX backend is missing

## Install In Codex

If you use Codex and have the local `skill-installer` system skill available:

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo <owner>/thesis-defense-pptx-skill \
  --path .
```

After installation, restart Codex if the new skill does not appear immediately.

## Use

Invoke the skill with your thesis `.docx` and optional supporting files such as
`PROJECT_SPEC.md`, `DEV_SPEC.md`, extra figures, or a school logo.

If the current environment does not expose a final PPTX backend, the skill
still produces the outline and design-plan files first, then stops with
install-and-resume instructions instead of failing silently.
