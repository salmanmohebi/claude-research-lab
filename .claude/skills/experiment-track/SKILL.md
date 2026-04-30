---
name: experiment-track
description: Log an ML experiment as a markdown card with full provenance — git SHA, branch, dirty flag, exact command, config diff, hypothesis link, dataset version, seed, hardware, tracker URL (W&B/MLflow). Use when the user is about to launch a run, says "log this experiment", "track this run", "starting a new experiment", "I'm running X", or wants to record final results of a finished run.
---

# experiment-track

Records an ML experiment so it is reproducible later. Two phases: **register** (before launch) and **finalize** (after the run finishes). Same skill, two modes — pick based on user intent.

## Preconditions (both modes)

1. `research/experiments/` must exist. If not, tell the user and offer to run `/research-init` first.
2. The repo must be a git repo. If not, refuse — the whole point is recording the SHA.

## Mode: register (before launch)

Trigger phrases: "log this experiment", "I'm about to run X", "register a new experiment", "track this run".

### 1. Capture git state

Run in parallel:
- `git rev-parse HEAD` — full SHA
- `git rev-parse --short HEAD` — short SHA
- `git branch --show-current` — branch
- `git status --porcelain` — dirty check

If `git status --porcelain` produces output, the tree is dirty. **Refuse to register** unless the user explicitly says "dirty ok" or "--dirty". Explain why: a dirty SHA is unreproducible. Suggest: commit, stash, or tag the WIP first.

### 2. Assign next ID

List `research/experiments/EXP-*.md`, parse the numeric portion, take max + 1, zero-pad to 4 digits. If none exist, start at `EXP-0001`.

### 3. Gather fields from the user

Ask only what isn't already obvious from the conversation. Skip fields the user already mentioned. Required:

- **Hypothesis link** — `H-NNN`, or `exploratory`. If the user gives a hypothesis ID, verify the file exists; if not, offer to create it via `/hypothesis-tracker`.
- **One-line description** — what this run is testing.
- **Command** — exact CLI as it will be invoked.
- **Config** — file path (e.g. `configs/foo.yaml`); if it diffs from a baseline config, capture the diff.
- **Dataset** — name + version or hash.
- **Seed(s)** — single or list.
- **Hardware** — e.g. "1× A100 80GB", "8× H100", "M2 Max CPU".
- **Estimate** — expected wall time and cost (rough is fine).

Optional:
- **Tracker URL** — W&B/MLflow run URL if known up-front.

### 4. Write the experiment card

Read `templates/experiment.md` (sibling of this SKILL.md). Substitute fields. Write to `research/experiments/EXP-NNNN.md`. Initial status: `planned` (or `running` if the user says it's already launched).

### 5. Update indexes

- Append a row to `research/EXPERIMENTS.md` (preserve existing rows, insert before any closing comments).
- If linked to a hypothesis, append the experiment ID under the "Linked experiments" section of `research/hypotheses/H-NNN.md` (create the section if missing).

### 6. Tell the user

Confirm the card was written, show the path, and remind them to invoke `/experiment-track` again with "finalize EXP-NNNN" when the run completes. Do not commit.

## Mode: finalize (after the run)

Trigger phrases: "finalize EXP-NNNN", "the run finished, results are…", "EXP-NNNN done", "log results".

### 1. Locate the card

If the user names an ID, use it. If ambiguous, list the most recent `planned`/`running` experiments and ask.

### 2. Update fields

Ask for / extract from context:
- **Status** — `done`, `failed`, or `abandoned`.
- **Final metrics** — what the user reports.
- **Actual duration / cost.**
- **Tracker URL** — if not already filled.
- **Notes** — what surprised, what to remember.
- **Follow-ups** — IDs of planned next experiments, or one-line ideas.

Update the experiment card in place. Update the row in `research/EXPERIMENTS.md` (status + outcome columns).

### 3. Record evidence on the linked hypothesis

If the experiment links to `H-NNN`, append a one-line evidence entry to `research/hypotheses/H-NNN.md` under an "Evidence" section. Format:

```
- EXP-NNNN (done, YYYY-MM-DD): one-line outcome — supporting | refuting | inconclusive
```

**Do not flip the hypothesis status here.** That is `/hypothesis-tracker`'s responsibility — it considers the full evidence set, not just this one run.

### 4. Tell the user

Confirm the update. If the linked hypothesis now has enough evidence to flip status (≥2 strong supports, or ≥1 clear refutation against the falsification criterion), suggest invoking `/hypothesis-tracker` to review.

## Notes

- Never auto-commit. Researchers commit experiment cards together with whatever else they're committing.
- If the user is launching a run *without* a clear hypothesis, that's allowed (`exploratory`), but flag it gently — too many exploratory runs is a smell.
