# claude-research-lab

A small set of [Claude Code](https://claude.com/claude-code) skills for ML researchers. Markdown-first, git-aware, designed to fill the gap where W&B / MLflow stop.

> Existing trackers own **the run row**. They don't own **the graph between rows** — hypothesis ↔ experiment ↔ figure ↔ paper claim. That graph is where research debt accumulates, and it's exactly what a markdown + git + Claude workflow is good at.

## What's in the box

Three skills, all project-scoped (`.claude/skills/`):

| Skill | Purpose |
|-------|---------|
| [`/research-init`](.claude/skills/research-init/SKILL.md) | Scaffold a research-repo layout: `research/{log,experiments,hypotheses,lit,figures,notes}/`, index files, `RESEARCH.md`, ML-aware `.gitignore` block. Idempotent. |
| [`/experiment-track`](.claude/skills/experiment-track/SKILL.md) | Log an ML run with full provenance — git SHA + branch + dirty flag, exact command, config, hypothesis link, dataset, seed, hardware, tracker URL. Two phases: **register** before launch, **finalize** after. |
| [`/hypothesis-tracker`](.claude/skills/hypothesis-tracker/SKILL.md) | Register hypotheses with explicit falsification criteria, link experiments to them, flip status (`open` → `supported` / `refuted` / `inconclusive` / `abandoned`) only when the evidence defensibly supports it. |

## Why

The skills are built around a few opinions formed from reading the reproducibility literature (Sculley et al. on hidden technical debt, Karpathy's training-recipe essay, NeurIPS reproducibility reports, the "Embracing Negative Results in ML" position paper):

- **Every claim should have a falsification criterion.** Hypotheses without one don't get registered.
- **Every experiment should pin a git SHA against a clean tree.** The card refuses to register a dirty SHA without an explicit override.
- **Status changes follow logged evidence**, not memory. `experiment-track` records evidence; `hypothesis-tracker` flips status — separately.
- **The tracker (W&B/MLflow) owns the metrics; the markdown owns the narrative.** Cards store the tracker URL, not duplicated per-step metrics.
- **Markdown is queryable, diffable, and survives tool churn.** Trackers come and go; `git log research/` outlasts them.

## Install

The skills are project-scoped here so they travel with the testbed. To use them in another repo, pick one of:

### A. User-scoped (recommended for regular use)

Install once, available in every project:

```bash
git clone https://github.com/salmanmohebi/claude-research-lab /tmp/crl
mkdir -p ~/.claude/skills
cp -r /tmp/crl/.claude/skills/* ~/.claude/skills/
```

### B. Project-scoped (for a single repo)

Vendor the skills into one repo so collaborators inherit them:

```bash
cd path/to/your-research-project
git clone https://github.com/salmanmohebi/claude-research-lab /tmp/crl
mkdir -p .claude/skills
cp -r /tmp/crl/.claude/skills/* .claude/skills/
git add .claude/skills && git commit -m "Add research skills"
```

## Quick start

In a fresh research repo (any language; the skills don't care):

```
1. /research-init
   → scaffolds research/{log,experiments,hypotheses,...}/, RESEARCH.md, .gitignore additions

2. /hypothesis-tracker
   → "I want to test whether scaling the LR by 3x improves convergence on the
      smaller dataset. Falsification: if val_loss across 3 seeds is not
      lower than baseline by more than 1 std, refuted."
   → writes research/hypotheses/H-001.md

3. (commit your code so the SHA means something)
   git add -A && git commit -m "Baseline LR sweep config"

4. /experiment-track
   → register a run linked to H-001
   → writes research/experiments/EXP-0001.md with git SHA, command, config, etc.

5. (run training; W&B / MLflow logs metrics)

6. /experiment-track
   → "finalize EXP-0001: val_loss 2.31, val_acc 0.847, took 4h"
   → updates the card; appends one-line evidence to H-001

7. /hypothesis-tracker
   → "review H-001"
   → summarizes evidence; recommends flip or more runs

8. /hypothesis-tracker
   → "flip H-001 to supported"
   → verified against evidence, status flipped, History entry appended
```

## What gets created in your project

After `/research-init`:

```
your-research-project/
├── RESEARCH.md                     # conventions + skill index
├── .gitignore                      # ML-artifact entries appended
└── research/
    ├── EXPERIMENTS.md              # table index of all runs
    ├── HYPOTHESES.md               # table index of all hypotheses
    ├── log/                        # weekly journals (YYYY-WW.md)
    ├── experiments/                # EXP-NNNN.md per run
    ├── hypotheses/                 # H-NNN.md per hypothesis
    ├── lit/                        # paper notes (future skill)
    ├── figures/                    # figure provenance (future skill)
    └── notes/                      # freeform
```

See [`RESEARCH.md`](.claude/skills/research-init/templates/RESEARCH.md) (the template) for the full set of conventions.

## Roadmap

Designed but not yet implemented. Build order is roughly leverage-ordered:

| Skill | Purpose |
|-------|---------|
| `result-diff` | Pairwise experiment comparator: config diff + code diff between SHAs + metric deltas + one-paragraph causal narrative. W&B compare-panels stop at hyperparams. |
| `figure-provenance` | JSON sidecar per figure (experiment ID, SHA, script path, data hash, command). Reverse-lookup any plot to its source. |
| `claim-audit` | Pre-submission paper verifier. Walks a draft, demands every numerical claim link to an experiment + figure provenance + seed-variance note. Flags single-seed claims. |
| `negative-results-log` | First-class registry of dead-ends with structured fields (what, why expected, why failed, confidence dead, conditions to revisit). |
| `metric-bisect` | `git bisect run` driver wrapped around an eval script + metric threshold; finds the commit that broke a metric, writes a postmortem. |
| `compute-budget` | Pre-flight GPU-hour estimate before launch, reconciliation after, attribution per hypothesis. |
| `data-lineage` | Per-dataset card + reverse index "which models trained on v3?". |
| `onboarding-brief` | Generates `ONBOARDING.md` from log + open hypotheses + recent experiments + active questions. |
| `reviewer-response` | Maps reviewer comments → required experiments → status; auto-updates rebuttal draft as evidence comes in. |
| `lit-track` | Paper notes per-bibkey with topic index. Triggers on arXiv links / "I read…". |
| `research-log` | Append-only weekly journal (currently a passive directory; the skill will structure entries). |

## Contributing

Issues and PRs welcome. A few notes:

- **Keep skills narrow.** Each skill should be triggered by one clear intent. Resist combining.
- **Templates live in `templates/`** next to `SKILL.md`, never inlined in the skill body.
- **Dogfood before merging.** New skills should be used on a real run before the PR lands. The point of these is that they survive contact with reality.
- **Falsification criteria, even in design.** If you propose a new skill, state what it should *fail to do* — what's out of scope.

## License

MIT — see [LICENSE](LICENSE).
