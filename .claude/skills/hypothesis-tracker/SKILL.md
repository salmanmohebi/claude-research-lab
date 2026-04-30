---
name: hypothesis-tracker
description: Register a research hypothesis with an explicit falsification criterion, link experiments to it, and update its status (open / supported / refuted / inconclusive / abandoned) as evidence accumulates. Use when the user proposes a hypothesis ("I think X causes Y", "let's test whether…"), wants to review where a hypothesis stands ("did our hypothesis about… hold up?"), or wants to flip a hypothesis's status after experiments have finalized.
---

# hypothesis-tracker

Maintains hypothesis cards (`research/hypotheses/H-NNN.md`) and the index (`research/HYPOTHESES.md`). Three modes: **register**, **review**, **flip**.

## Preconditions

1. `research/hypotheses/` must exist. If not, offer to run `/research-init` first.

## Mode: register (new hypothesis)

Trigger phrases: "I think X causes Y", "new hypothesis", "let's test whether…", "register a hypothesis".

### 1. Press for a falsification criterion

The single most important field. If the user only states a vague claim, ask: *"What result would convince you this is wrong?"* A hypothesis without a falsification criterion is not registerable — it's a vibe. Push back politely until you get one. Concrete forms:

- A metric threshold ("if val_acc on held-out set < baseline + 1pp across 3 seeds, refuted")
- A directional comparison ("if method X is not faster than Y under condition Z, refuted")
- An ablation ("if removing component C does not degrade metric M by more than ε, the component's contribution is refuted")

Vague forms ("if it doesn't seem to help") are not acceptable.

### 2. Assign next ID

List `research/hypotheses/H-*.md`, take max + 1, zero-pad to 3 digits. Start at `H-001` if none.

### 3. Gather fields

- **Claim** — one-line statement of what the user believes.
- **Falsification criterion** — see above.
- **Why it matters** — one or two sentences. What would change about the project if this is true vs. false?
- **Prior** — informal probability the user gives it (e.g. "60% it holds"). Optional but useful for calibration later.
- **Related work** — bibkeys or arXiv IDs of papers that bear on this. Optional.

### 4. Write the card

Read `templates/hypothesis.md` (sibling of this SKILL.md), substitute fields, write to `research/hypotheses/H-NNN.md`. Initial status: `open`. Linked experiments: empty.

### 5. Update the index

Append a row to `research/HYPOTHESES.md`. Tell the user the file path and suggest registering an experiment via `/experiment-track` linked to `H-NNN`.

## Mode: review (status check)

Trigger phrases: "where does H-NNN stand?", "did the hypothesis about… hold up?", "review hypotheses".

### 1. Read the card and its evidence

Read `research/hypotheses/H-NNN.md`. Read each linked experiment card to confirm status (do not trust just the in-card evidence list — verify against the experiment's actual status).

### 2. Summarize for the user

- Current status
- Linked experiments grouped by status (done / failed / running / planned)
- Net evidence: N supporting, M refuting, K inconclusive
- Whether the falsification criterion has been met
- Recommendation: keep `open`, flip status, or run more experiments (and what kind)

Do not flip status in review mode. Only summarize and recommend.

## Mode: flip (status change)

Trigger phrases: "flip H-NNN to supported", "mark H-NNN refuted", "close out H-NNN".

### 1. Verify the evidence supports the flip

Read the card and linked experiments. The flip must be defensible from the evidence:

- **`supported`** — at least one experiment with status `done` clearly meets the supporting side of the falsification criterion, ideally across multiple seeds, and no `done` experiment refutes it.
- **`refuted`** — at least one experiment with status `done` clearly meets the refuting side of the falsification criterion.
- **`inconclusive`** — multiple experiments are `done` but evidence is mixed or underpowered (e.g. single seed, noisy metric).
- **`abandoned`** — the user is dropping it for project reasons, regardless of evidence. Capture *why* in the card.

If the flip is not defensible, explain the gap and ask whether to (a) keep `open` and run more experiments, (b) flip anyway with the user's explicit override (record the override in the card), or (c) abandon.

### 2. Update the card

- Change `status` in frontmatter.
- Append a "Status change" entry under a "History" section: date, old → new status, one-line justification, list of decisive experiment IDs.

### 3. Update the index

Update the row in `research/HYPOTHESES.md` (status + evidence columns).

### 4. Tell the user

Confirm the change. If `refuted` or `abandoned`, suggest also adding a note to the most recent `research/log/` weekly journal — refuted hypotheses are exactly the kind of negative result that gets lost.

## Notes

- Never auto-commit.
- Hypothesis cards are append-mostly. Don't rewrite history; add a History entry instead.
- A hypothesis with zero linked experiments after weeks is a smell — surface that gently if asked to review.
