# Productive Struggle in LLMs

Experiment data from a study on whether token-constrained reasoning at inference time produces a persistent behavioral shift in LLMs.

## Notebooks

**struggle_difficulty_experiment_claude_haiku.ipynb** — Initial experiment using Claude Haiku as the solver across three difficulty levels (Easy, Normal, Hard) and three token limits (50, 150, 300 tokens).

**struggle_lightweight_experiment.ipynb** — Replication using Llama 3.1 8B Instruct as the solver to test whether the effect generalizes to a different model family.

## Conditions

- **Group B** — solves an initial batch of problems under a strict token limit
- **Group A2** — solves a filler batch of problems with no token constraint
- **Group C** — solves new problems with no constraint, carrying forward a history of Group B's constrained responses
- **Group D** — solves the same new problems with no history and no constraint
- **Group E** — solves the same new problems with no constraint, carrying forward a history of Group A2's unconstrained responses

The core comparison is C vs E — both groups see 13 prior responses as context, but only C's history was generated under constraint. A positive transfer effect means C used fewer tokens than E on identical problems.
