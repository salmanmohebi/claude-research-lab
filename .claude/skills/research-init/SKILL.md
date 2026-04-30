---
name: research-init
description: Scaffold a markdown-first research-project layout (research/log, research/experiments, research/hypotheses, research/lit, research/figures, research/notes) with index files, a RESEARCH.md README, and an ML-aware .gitignore. Use when the user asks to initialize, set up, or scaffold a research repo, or when another research-* skill needs the layout but research/ is missing.
---

# research-init

Scaffolds the layout used by the research-* skill family. Idempotent: safe to re-run; never overwrites user content.

## Steps

1. **Check state.** Run `ls research/` (or check via Read). If `research/` exists, list its contents and ask the user whether to (a) skip, (b) fill in only missing files, or (c) abort. Default to (b).

2. **Create directories** (only those missing). Use `mkdir -p`:
   - `research/log/` — weekly journals
   - `research/experiments/` — `EXP-NNNN.md` cards
   - `research/hypotheses/` — `H-NNN.md` cards
   - `research/lit/` — paper notes
   - `research/figures/` — figure provenance sidecars
   - `research/notes/` — freeform

3. **Write index + README files** (only if missing). Templates live next to this SKILL.md:
   - `templates/RESEARCH.md` → repo root as `RESEARCH.md`
   - `templates/EXPERIMENTS.md` → `research/EXPERIMENTS.md`
   - `templates/HYPOTHESES.md` → `research/HYPOTHESES.md`

   Read each template, then Write to its destination. Do not modify template content.

4. **Update `.gitignore`** at repo root.
   - If `.gitignore` doesn't exist, create it from `templates/gitignore-block.txt`.
   - If it exists, read it; for each line in the template block that is not already present, append it under a `# ML artifacts` section header. If `.gitignore` is non-trivial (>50 lines) or has unusual content, show the user the diff and ask before applying.

5. **Do not commit.** Tell the user what was created and remind them to review and commit themselves.

## Output to the user

After writing, show a tree of what was created (only the new paths) and a one-line next-step suggestion: `Try /experiment-track to log your first run, or /hypothesis-tracker to register a hypothesis.`
