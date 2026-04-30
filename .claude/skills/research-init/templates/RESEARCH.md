# Research workflow

This repo uses a markdown-first research workflow maintained by Claude skills. The goal: a queryable, git-versioned record of every claim, run, and decision — without depending on any external tracker.

## Layout

- `research/log/` — weekly journal entries (`YYYY-WW.md`). Decisions, dead-ends, hypotheses-in-progress.
- `research/experiments/` — one `EXP-NNNN.md` card per ML run. Index: [EXPERIMENTS.md](research/EXPERIMENTS.md).
- `research/hypotheses/` — one `H-NNN.md` card per hypothesis. Index: [HYPOTHESES.md](research/HYPOTHESES.md).
- `research/lit/` — paper notes (one file per paper, by bibkey).
- `research/figures/` — JSON sidecars mapping each figure to its source experiment + commit + script.
- `research/notes/` — freeform working notes that don't fit elsewhere.

## Skills

- `/research-init` — scaffold this layout (you've already run it).
- `/experiment-track` — log an ML run with full provenance: git SHA, branch, dirty flag, command, config, hypothesis link, dataset, seed, hardware, tracker URL.
- `/hypothesis-tracker` — register a hypothesis with a falsification criterion, link experiments to it, and update its status as evidence accumulates.

## Conventions

- **IDs are zero-padded:** `EXP-0001`, `H-001`. Increment monotonically; never reuse.
- **Every experiment records git SHA + branch + dirty flag at launch time.** A dirty tree means the SHA is meaningless — `/experiment-track` refuses to register in that state unless explicitly overridden.
- **Every experiment links to a hypothesis** (or is marked `exploratory`). Exploratory runs are fine, but should be rare; if you have many, your hypotheses are too narrow.
- **Hypothesis status changes follow logged evidence**, not memory. Status flips happen via `/hypothesis-tracker` after at least one experiment has finalized.
- **The trackers (W&B/MLflow) own the metrics; the markdown owns the narrative.** Store the tracker URL in the experiment card; do not duplicate per-step metrics here.

## Workflow

1. New idea → register a hypothesis (`/hypothesis-tracker`) with a falsification criterion.
2. Plan a run → register an experiment (`/experiment-track`) linked to the hypothesis. Commit your code first.
3. Run finishes → finalize the experiment (`/experiment-track` again) with metrics and tracker URL.
4. Evidence accumulates → flip the hypothesis status (`/hypothesis-tracker`) when the criterion is met.
