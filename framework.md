# autoresearch General Framework

**This document is executable instructions for a code agent.** A new directory contains raw data (or a problem description) + this file. The agent reads it and autonomously completes setup and experimentation.

------

## The Only Prerequisite

autoresearch applies to any problem that satisfies the following condition:

**YOU (the coding agent) can write a function `evaluate(solution) -> float` that computes in reasonable time.**

Examples:

-   Train a model, evaluate returns a validation metric
-   Write a sorting algorithm, evaluate returns benchmark runtime
-   Tune a prompt template, evaluate returns test set accuracy
-   Optimize a compiler pass, evaluate returns execution speed of generated code
-   Search for counterexamples to a mathematical conjecture, evaluate returns the number of counterexamples found
-   Design a scheduling strategy, evaluate returns total completion time
-   Compress a piece of data, evaluate returns compression ratio
-   Tune a configuration file, evaluate returns system throughput
-   etc...

If the problem you face **cannot** produce such a function (requires human judgment, has no clear right/wrong, metrics are not quantifiable), autoresearch does not apply.

------

## Interface Contract

```python
# prepare.py must export:

TIME_BUDGET: int                              # Time budget per experiment (seconds)
def load_data() -> dict                       # Returns a dict, contents are user-defined
def evaluate(solution, data: dict) -> float   # Returns a single scalar
# train.py must follow this skeleton:

from prepare import TIME_BUDGET, load_data, evaluate
import time

t_start = time.time()
data = load_data()

# ... build solution within TIME_BUDGET ...

score = evaluate(solution, data)

print("---")
print(f"score:            {score:.6f}")
print(f"total_seconds:    {time.time() - t_start:.1f}")
```

Notes:

-   `solution` is not necessarily a "model." It can be a function, object, configuration, anything, as long as `evaluate()` knows how to use it.
-   `data` is not necessarily a "dataset." It can be benchmark cases, environment configurations, test inputs, or any context needed for evaluation.
-   The `score:` line must be left-aligned (no leading spaces). `grep "^score:"` relies on this for parsing.

------

## Bootstrap Checklist

Strict order. Do not skip steps.

### Step 0: Environment Probe

Before doing anything, figure out what machine you are running on. Execute the following probe script and record the results:

```bash
echo "=== OS & Architecture ==="
uname -a
cat /etc/os-release 2>/dev/null | head -5

echo "=== Python ==="
python3 --version 2>/dev/null || python --version 2>/dev/null
which python3 2>/dev/null || which python 2>/dev/null

echo "=== GPU ==="
# NVIDIA
nvidia-smi --query-gpu=name,memory.total,driver_version --format=csv,noheader 2>/dev/null \
  || echo "No NVIDIA GPU detected"
# Apple Silicon (MPS)
python3 -c "import torch; print(f'MPS available: {torch.backends.mps.is_available()}')" 2>/dev/null \
  || echo "PyTorch not installed or no MPS"
# ROCm (AMD)
rocm-smi --showproductname 2>/dev/null || echo "No ROCm detected"

echo "=== Memory ==="
free -h 2>/dev/null || sysctl hw.memsize 2>/dev/null  # Linux / macOS

echo "=== Disk ==="
df -h . | tail -1

echo "=== Package Managers ==="
uv --version 2>/dev/null || echo "uv not installed"
pip --version 2>/dev/null
conda --version 2>/dev/null || echo "No conda"
```

Based on probe results, make the following decisions (write to `env_profile.md` for reference):

| Detected                | Decision                                                         |
| ----------------------- | ---------------------------------------------------------------- |
| NVIDIA GPU + CUDA       | Use `torch` (CUDA version) in `dependencies`; use `.cuda()` in train.py |
| Apple Silicon + MPS     | Use `torch` (CPU version, MPS auto-available) in `dependencies`; use `device="mps"` in train.py |
| No GPU                  | Do not install GPU-related packages. For model tasks, use small models or CPU-optimized approaches |
| RAM < 8GB               | Force small batch_size in train.py; avoid large matrices         |
| uv installed            | Use `uv sync` / `uv run`                                        |
| No uv, pip available    | Use `pip install` / run `python` directly                        |
| conda environment exists| Check if already activated; prefer packages from existing environment |

**Do not install packages you "might need."** Only install those the detected hardware can use AND that the train.py baseline actually imports. If subsequent experiments need new dependencies, note it in that experiment's commit message, install, then run.

Write probe results to the project root:

```bash
cat > env_profile.md << 'EOF'
# Environment Profile (auto-generated, do not edit)
- OS: {fill in}
- Python: {fill in}
- GPU: {fill in, including VRAM}
- RAM: {fill in}
- Disk free: {fill in}
- Package manager: {fill in}
- Compute notes: {any constraints affecting train.py design, e.g., "MPS does not support bf16," "only 4GB VRAM, batch_size upper bound ~32"}
EOF
```

Purpose of this file: during later experiment loops, the agent can review hardware constraints and avoid writing solutions that exceed hardware capabilities.

### Step 1: Understand the Problem

Explore directory contents:

```bash
ls -la
ls data/ 2>/dev/null
file data/* 2>/dev/null
```

If data files exist, inspect contents:

```bash
head -20 data/* 2>/dev/null
wc -l data/*.csv 2>/dev/null
```

Answer this question: **"What form does the solution take? How does evaluate compute?"**

| Solution form           | What evaluate computes       | Example                           |
| ----------------------- | ---------------------------- | --------------------------------- |
| A trained model         | Prediction metric on val set | Classification accuracy, RMSE, BPB|
| A piece of code/function| Quality or speed of output   | Benchmark runtime, correctness    |
| A config/parameter set  | System performance under it  | Throughput, latency, resource use |
| A strategy/agent        | Cumulative reward in env     | Average reward, pass rate         |
| A prompt/pipeline       | Output quality on test set   | Accuracy, F1, BLEU               |

If you cannot determine this, **ask the user**.

### Step 2: Determine Parameters

| Parameter       | How to decide                                                    |
| --------------- | ---------------------------------------------------------------- |
| Metric direction| `lower_is_better` (runtime, loss, error) or `higher_is_better` (accuracy, reward, throughput) |
| Time budget     | Default 300 seconds. If evaluate itself is very fast (<1s), can reduce to 60-120s. If model training is needed, use 300s. |
| Dependencies    | Only install packages that detected hardware can use AND that the baseline actually imports. |

### Step 3: Write `pyproject.toml` and Install

```toml
[project]
name = "autoresearch-{short-name}"
version = "0.1.0"
requires-python = ">=3.10"
dependencies = [
    # Only list what is actually needed
    # GPU packages: choose version based on Step 0 probe results
]
uv sync
```

### Step 4: Write `prepare.py`

This is a **frozen** file. Once written, it must not be modified for the entire experiment process.

Must implement three things:

**TIME_BUDGET**: An integer constant.

**load_data() -> dict**:

-   Returns a dict with user-defined contents, but keys should be semantic (`"train"`, `"val"`, `"benchmarks"`, `"test_cases"`, etc.)
-   If there is a train/val split, must use a fixed seed (`RANDOM_SEED = 42`)
-   If there is no concept of "training data" (e.g., algorithm optimization), the dict can contain only evaluation test cases

**evaluate(solution, data: dict) -> float**:

-   Must be deterministic: same solution + data produces the same score
-   Returns a single float
-   Do not train inside it; do not modify solution
-   Internally knows how to use the solution (call `.predict()`, call the solution function directly, use the solution config to run a benchmark, whatever works)

```python
"""Evaluation and data. This file must not be modified."""

TIME_BUDGET = 300
RANDOM_SEED = 42

def load_data() -> dict:
    # Implement based on your actual situation
    ...

def evaluate(solution, data: dict) -> float:
    # Implement based on your actual situation
    ...

if __name__ == "__main__":
    d = load_data()
    print(f"Data keys: {list(d.keys())}")
    print("prepare.py OK")
```

### Step 5: Verify `prepare.py`

```bash
uv run python -c "from prepare import load_data, evaluate, TIME_BUDGET; d = load_data(); print('OK, keys:', list(d.keys()))"
```

**Expected output**: `OK, keys: [...]`. If it errors, fix until it passes.

### Step 6: Write `train.py` (Baseline)

This is the only file the agent is allowed to edit. Requirements for the initial version:

1.  **Runs without crashing**
2.  **Completes within TIME_BUDGET**
3.  **Calls prepare.py's evaluate()**
4.  **Output contains a `score:` line**
5.  **As simple as possible**: the baseline should be the most naive approach
6.  After implementing the baseline, in subsequent rounds the LLM Agent (YOU) should become a domain expert, exhaustively brainstorming every possible approach to improve results, continuously experimenting. You may also use multi-agent to distribute tasks, but be careful with git.

```python
"""This file is the only file the agent may modify."""
import time
from prepare import TIME_BUDGET, load_data, evaluate

t_start = time.time()
data = load_data()

# === Your baseline solution ===
# Model training? Write a simple model.
# Algorithm? Write a naive implementation.
# Config optimization? Use defaults.
# The key is to run successfully and get a score.

solution = ...  # Your baseline

score = evaluate(solution, data)

print("---")
print(f"score:            {score:.6f}")
print(f"total_seconds:    {time.time() - t_start:.1f}")
```

### Step 7: Verify Full Pipeline

```bash
uv run train.py > run.log 2>&1
grep "^score:" run.log
```

**Expected output**: `score:            X.XXXXXX`

If empty, it crashed. `tail -n 50 run.log` to see the error. Fix train.py until it passes.

**Do not enter the experiment loop if the baseline does not run.** If you cannot fix it in 3 attempts, stop and tell the user.

### Step 8: Write `program.md`

```bash
cat > program.md << 'HEREDOC'
# autoresearch

## Goal

Optimize `score` ({DIRECTION} is better).

## Rules

**CAN:** Modify `train.py` — everything inside is fair game.
**CANNOT:** Modify `prepare.py`, install new packages, change evaluation.

## Experiment loop

LOOP FOREVER:

1. Read `results.tsv` and `git log --oneline -10`. Think of an experiment idea.
2. Modify `train.py`
3. `uv run train.py > run.log 2>&1`
4. `grep "^score:" run.log`
   - Empty → crash. `tail -n 50 run.log` to debug. Go to step C1.
5. Extract: `SCORE=$(grep "^score:" run.log | awk '{print $2}')`
6. Decide keep or discard by comparing SCORE to best so far.

### A: keep (score improved)
```

git add train.py printf '%s\t%s\t%s\t%s\n' "$(git rev-parse --short HEAD)" "$SCORE" "keep" "description" >> results.tsv git add results.tsv git commit -m "keep: description score=$SCORE"

```
### B: discard (score worse or equal)
```

git checkout -- train.py printf '%s\t%s\t%s\t%s\n' "$(date +%s | tail -c 8)" "$SCORE" "discard" "description" >> results.tsv git add results.tsv git commit -m "discard: description score=$SCORE"

```
### C1: crash (fixable)
```

# train.py is still in its modified state; fix the bug directly and rerun step 3.

# Maximum 2 fix attempts. If still broken → C2.

```
### C2: crash (give up)
```

git checkout -- train.py printf '%s\t%s\t%s\t%s\n' "$(date +%s | tail -c 8)" "NaN" "crash" "description" >> results.tsv git add results.tsv git commit -m "crash: description"

```
**Timeout**: >10 min → kill, treat as crash (C2).

**NEVER STOP.** Human may be asleep. Run until manually interrupted.

## Simplicity

Equal score → simpler code wins. Removing code with same score = always keep.
HEREDOC
```

Replace `{DIRECTION}` with `lower` or `higher`.

>   **Key change note**: The experiment loop **no longer commits train.py before running an experiment.** Instead, after running, decide based on results:
>
>   -   keep → `git add train.py results.tsv` and commit together
>   -   discard → `git checkout -- train.py` to revert, commit only results.tsv
>
>   This way, results.tsv gets committed regardless of the path and cannot be accidentally killed by `git reset`. On discard, the commit hash field uses the last 8 digits of the Unix timestamp (since no new commit is created), serving only as an identifier in results.tsv.

### Step 9: Initialize Experiment

```bash
git add -A && git commit -m "init: baseline setup"
git checkout -b autoresearch/$(date +%b%d | tr '[:upper:]' '[:lower:]')
echo -e "commit\tscore\tstatus\tdescription" > results.tsv
uv run train.py > run.log 2>&1
SCORE=$(grep "^score:" run.log | awk '{print $2}')
printf '%s\t%s\t%s\t%s\n' "$(git rev-parse --short HEAD)" "$SCORE" "keep" "baseline" >> results.tsv
git add results.tsv && git commit -m "baseline: score=$SCORE"
```

### Step 10: Begin Experiment Loop

Execute according to `program.md`'s LOOP FOREVER. From this point on, no human intervention is needed.

------

## Debugging When Baseline Fails

```bash
tail -n 50 run.log
```

| Error                   | Where to fix                                      |
| ----------------------- | ------------------------------------------------- |
| `ModuleNotFoundError`   | Add dependency to pyproject.toml, then `uv sync`  |
| `FileNotFoundError`     | Data path in prepare.py                            |
| `KeyError`              | Column name/key in prepare.py                      |
| `OutOfMemoryError`      | Reduce batch_size in train.py                      |
| score is `nan`/`inf`    | Lower learning rate in train.py, check data for NaN|
| `score:` has leading spaces | Ensure `print(f"score:` is left-aligned in train.py |

After fixing, rerun Steps 5 through 7. Only proceed when each step passes.

------

## Design Principles

| Principle                        | Why                                                          |
| -------------------------------- | ------------------------------------------------------------ |
| **Only prerequisite: a computable scalar** | This is not a "ML task" framework; it is an "anything with an evaluate function" framework. |
| **Freeze evaluate**              | Prevents the agent from modifying evaluation to "improve" metrics. |
| **Fixed time budget**            | Experiments are directly comparable regardless of how the agent changes its approach. |
| **One editable file**            | Small diffs, auditable, zero-cost `git checkout`.            |
| **Git as experiment management** | Each experiment = one commit. results.tsv retains all attempts in full (including discards and crashes). |
| **results.tsv always appends**   | Regardless of keep/discard/crash, every experiment result is recorded. Discard only reverts train.py, not the log. |
| **Never stop**                   | For example, 5 min/run ≈ 12 runs/hour ≈ 100 runs/8 hours. (This time is set by the code agent YOU, not necessarily 300 seconds. Note this time is not fixed at 5 minutes.) |

------

## When It Does Not Apply

-   **evaluate cannot be computed**: Requires human judgment, no clear right/wrong, metrics are not quantifiable.
-   **evaluate is too slow**: A single evaluation takes hours. Only a few runs per night; too inefficient.
-   **Search space is too small**: Only 3 parameters. Grid search is faster. The agent's advantage lies in code-level search.

------

## Quick Start

```bash
mkdir my-experiment && cd my-experiment
# Place data or problem description
mkdir data && cp /path/to/raw/* data/
# Place FRAMEWORK.md
cp /path/to/FRAMEWORK.md .
# Initialize
git init && git add -A && git commit -m "init"
# Launch Claude Code
claude
# "Read FRAMEWORK.md, analyze the contents of data/, set up the experiment environment, then start running the experiment loop."
```
