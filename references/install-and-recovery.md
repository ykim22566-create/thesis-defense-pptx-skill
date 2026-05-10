# Install And Recovery Guide

Use this file when the final PPTX backend is missing.

## Goal

Give the user a concrete recovery path instead of a vague dependency error.

The workflow can still be valuable even before the backend is available because
the outline and design plan are reusable intermediate artifacts.

## What To Tell The User First

State all three points plainly:

1. the missing capability name
2. what has already been completed
3. how to resume after installation

Example structure:

```text
I have already prepared:
- 答辩PPT详细大纲_V1.md
- 答辩PPT风格方案_V1.md

The missing capability is: Presentations

Install it, then rerun this workflow with the same thesis file plus those two
markdown files. I will continue from the final PPTX generation stage instead of
starting over.
```

## Codex Recovery Path

Use this when the user is in Codex but `Presentations` is not available.

### What to say

Tell the user that this workflow's final step requires Codex's presentation
generation capability. If the current session does not expose `Presentations`,
they need to enable or install the Presentations plugin/capability in Codex and
then start a fresh session if necessary so the capability appears in the tool or
plugin list.

### Minimal tutorial

1. Open Codex plugin/integration management.
2. Find `Presentations`.
3. Enable or install it for the current environment.
4. Start a new Codex session if the current one does not refresh capabilities
   automatically.
5. Rerun this skill with:
   - the original thesis `.docx`
   - `答辩PPT详细大纲_V1.md`
   - `答辩PPT风格方案_V1.md`
6. Continue from PPTX generation.

### Important wording

- Do not promise that installation always hot-loads into the current chat.
- Say "start a new session if needed" rather than overpromising in-place refresh.

## Claude-Compatible Recovery Path

Use this when the user is in a Claude-compatible skill environment but a real
`pptx` skill is not available.

### What to say

Tell the user that the workflow is already prepared up to the final generation
stage, but the current Claude environment does not expose a `.pptx` generation
skill. They need to install or enable a Claude-side `pptx` skill/capability in
that environment, reopen the runner if required, and then resume with the same
inputs.

### Minimal tutorial

1. Open the Claude skill or tool management interface used by that environment.
2. Install or enable a `pptx` skill that generates editable PowerPoint files.
3. Reopen the environment if the skill list does not refresh automatically.
4. Rerun the workflow with:
   - the original thesis `.docx`
   - `答辩PPT详细大纲_V1.md`
   - `答辩PPT风格方案_V1.md`
5. Continue from the final PPTX generation step.

### Important wording

- Do not imply that a plain Claude chat automatically supports this.
- Say "Claude-compatible skill runner" if the environment details are unclear.

## Resume Contract

When resuming after installation:

- reuse the approved outline
- reuse the approved design plan
- do not regenerate earlier phases unless the user asks
- update `答辩PPT工作流状态.md` so the current phase is visible
