# autoresearch

Autonomous experiment runner for code agents. You give it a problem with a measurable score, it iterates toward the best solution overnight while you sleep.

## How it works

autoresearch turns any optimization problem into a loop: modify code, run, measure, keep or discard, repeat. The entire process is driven by a coding agent (e.g. Claude Code) following `framework.md` as executable instructions. You set up the problem, the agent does everything else.

The only requirement: **your problem must have a computable scalar score.** If you can write `evaluate(solution) -> float`, autoresearch applies. If the quality of the solution requires human judgment, it doesn't.

What counts as a "solution" is intentionally broad. A trained model, a sorting algorithm, a prompt template, a compiler pass, a scheduling policy, a configuration file. Anything the evaluate function knows how to score.

## Setup

```bash
mkdir my-experiment && cd my-experiment
git init
```

Put your raw data (or problem description) in a `data/` directory:

```bash
mkdir data
cp /path/to/your/stuff data/
```

Copy `framework.md` into the project root:

```bash
cp /path/to/framework.md .
```

Commit:

```bash
git add -A && git commit -m "init"
```

## Running

Launch your coding agent and point it at the framework:

```
Read framework.md, analyze data/, set up the experiment environment, then start running the experiment loop.
```

That's it. The agent will:

1. Probe the hardware (GPU, RAM, disk, package managers)
2. Understand the problem and decide what "solution" and "evaluate" mean
3. Write `prepare.py` (data loading + evaluation function, frozen after creation)
4. Write a naive `train.py` baseline and verify it runs
5. Enter an infinite experiment loop: modify `train.py`, run, measure, keep or discard

You do not need to intervene after launch. The agent runs until you stop it.

## What you get

**`results.tsv`** records every experiment, including failures:

```
commit    score       status    description
a3f1e2c   0.7234      keep      baseline
b8d4f1a   0.7189      discard   larger hidden dim
93847261  NaN         crash     tried bf16 on MPS
c9e2a1b   0.7412      keep      add dropout 0.3
```

**`git log`** preserves the code for every kept improvement. You can check out any past version.

**`train.py`** always represents the current best solution.

**`env_profile.md`** documents the hardware constraints the agent is working within.

## What you should provide

At minimum, put enough in `data/` for the agent to understand the problem. This could be:

- A CSV, JSON, or other data file for ML tasks
- A set of benchmark inputs for algorithm optimization
- A problem description in a text file if there's no external data
- Reference implementations or papers if the problem domain is specialized

The more context you give, the better the agent's first guess at `prepare.py` will be. If the agent can't figure out what the solution shape or evaluation metric should be, it will ask you.

## Project structure after setup

```
my-experiment/
  framework.md        # instructions for the agent (read-only reference)
  program.md           # generated experiment protocol
  env_profile.md       # hardware profile
  prepare.py           # data + evaluation (frozen, never modified)
  train.py             # the solution (only file the agent edits)
  results.tsv          # full experiment log
  run.log              # output from the latest run
  data/                # your raw data or problem inputs
  pyproject.toml       # dependencies
```

## Key constraints

**`prepare.py` is immutable.** The evaluation function and data loading are locked after creation. This prevents the agent from gaming the metric.

**`train.py` is the only mutable file.** Every experiment is a modification to this single file. This keeps diffs small and makes `git checkout` a one-command undo.

**Time budget is fixed.** Each run of `train.py` must complete within `TIME_BUDGET` seconds (default 300). This makes all experiments directly comparable.

**Results are append-only.** Every experiment is logged in `results.tsv` regardless of outcome: kept improvements, discarded regressions, and crashes. Nothing is erased.

## When not to use this

- **No computable metric.** If quality requires human judgment (creative writing, UI design, subjective preference), there's no evaluate function to write.
- **Evaluation is too slow.** If a single evaluate call takes hours, you'll get maybe 3 runs overnight. Not enough iterations to be useful.
- **Search space is trivial.** If you only have 3 knobs to tune, grid search is simpler and faster. autoresearch's advantage is code-level search over a large space of possible implementations.

## Tips

**Write a clear problem description.** If the agent has to guess what you're optimizing, it might guess wrong. A sentence or two in a `README` or `problem.txt` in `data/` goes a long way.

**Check the baseline before walking away.** The framework requires the baseline to run successfully before entering the experiment loop. But glance at the first score to make sure it's sensible. A baseline that "runs" but produces a degenerate score (always predicts the same class, returns a constant) will waste the agent's time.

**Review `prepare.py` before the agent moves on.** This file is frozen forever. If the train/val split is wrong, the metric is off, or the data loading drops important columns, every subsequent experiment inherits that mistake. Take 30 seconds to read it.

**Let it run.** The value of autoresearch is compound iteration. 10 runs rarely find anything surprising. 50+ runs is where non-obvious improvements start appearing.
