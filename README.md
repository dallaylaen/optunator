# optunator

Run an [optuna](https://optuna.org/) hyperparameter study over any shell
command. `optunator` suggests parameter values, substitutes them into a
command template, runs it, and feeds the command's output back into optuna
as the trial's score.

## Requirements

- Python 3
- `optuna` (`pip install optuna`)

## Usage

```
optunator [options] TEMPLATE WEIGHT [WEIGHT ...]
```

### Template

`TEMPLATE` is a shell command (run with `shell=True`, so pipes work) that
contains a `%j` placeholder:

- `%j` is replaced with the suggested parameters for that trial, encoded as
  a single, shell-quoted JSON object.
- `%%` produces a literal `%` character.

```
optunator -n 50 -t 5 "./bench --alpha %j" alpha=0.0:1.0 beta=1:100:log
```

### Weights

Each `WEIGHT` argument describes one tunable parameter:

| Spec              | Meaning                                            |
|-------------------|-----------------------------------------------------|
| `name=low:high`     | linear (uniform) float parameter                   |
| `name=low:high:log` | logarithmic float parameter (`low` must be `> 0`)   |
| `name=1:10`         | linear integer parameter (both bounds are integers) |
| `name=1:10:log`     | logarithmic integer parameter                       |
| `name=value`        | fixed parameter, always set to this constant value  |

Fixed parameters (`name=value`, no colon) still show up in the progress
output and the final JSON result, but their value never changes between
trials — useful for passing through constants or temporarily pinning a
parameter without removing it from the command line.

### Scoring

The command must print **exactly one floating-point number** on stdout —
this becomes the trial's score. Anything else is treated as a failed trial
and penalized with a very bad score instead of crashing the study:

- non-zero exit code
- timeout (`-t`/`--trial-timeout`)
- stdout that isn't a single parseable float

### Options

| Option                        | Description                                                                 |
|--------------------------------|------------------------------------------------------------------------------|
| `-n, --n-trials N`             | number of trials to run                                                    |
| `-t, --trial-timeout SECONDS`  | per-trial command timeout                                                  |
| `--study-timeout SECONDS`      | overall study time budget                                                  |
| `-j, --jobs N`                 | run N trials in parallel; `-1` uses all CPU cores (default: `1`)           |
| `--direction {maximize,minimize}` | optimization direction (default: `maximize`)                           |
| `--penalty VALUE`              | magnitude of the penalty score for failed/timed-out trials (default `1e9`) |
| `--seed SEED`                  | random seed for the sampler                                               |
| `-w, --warmup N`               | initial random trials before the optimizer starts using its model (default: optuna's own default, currently `10`) |
| `-W, --warmup-factor N`        | scale warmup by tunable parameter count: `warmup = ceil(N x num_params)` |
| `--shell PATH`                 | shell executable to run the command with                                  |
| `--study-name NAME`            | name for the optuna study                                                  |
| `-q, --quiet`                  | suppress optuna's own logging output                                      |

At least one of `-n/--n-trials` or `--study-timeout` must be given.

### Warmup

`-w`/`--warmup` controls how many trials are spent purely on random
exploration before the optimizer (TPE) starts using what it's learned to
guide its suggestions — think of it like a cache or service warmup period.
Optuna's default is a fixed `10` regardless of how many parameters you
have, which can be too little for searches with many parameters (e.g.
20+); raising `--warmup` gives the model more data to work with before it
starts exploiting.

`-W`/`--warmup-factor` scales the warmup count by the number of *tunable*
(non-fixed) parameters instead of a flat number: `warmup = ceil(factor x
num_params)`. This is handy when the parameter count varies between runs
(e.g. you add/remove a `WEIGHT`) and you don't want to recompute the
warmup count by hand each time. Fixed parameters (`name=value`) don't
count toward `num_params`, since they never need exploring.

If both `-w` and `-W` are given, the larger of the two resulting counts is
used.

### Parallel trials

`-j`/`--jobs` runs multiple trials concurrently using optuna's thread-based
`n_jobs` support. This works well here even though Python threads share a
GIL, because each trial mostly just blocks waiting on an external
subprocess rather than doing CPU work in Python — the GIL is released
while waiting, so the underlying commands genuinely run in parallel.

Caveats:

- Progress lines from concurrent trials may interleave in stderr.
- Per optuna's own documentation, Ctrl+C handling is less clean when
  `--jobs` is greater than `1` — an interrupted trial's state may not be
  properly recorded.

## Output

Progress is reported to stderr as the study runs, one line per trial:

```
[trial 0] score=0.873 params={'alpha': 0.42, 'beta': 7.1}
[trial 1] FAILED (exit 1) params={'alpha': 0.11, 'beta': 3.0} stderr='...'
[trial 2] TIMEOUT params={'alpha': 0.95, 'beta': 42.0}
```

If more than 10% of trials failed or timed out, a warning is printed to
stderr in red before the final result, flagging that the system under test
may be fragile or inconsistent:

```
WARNING: 6/20 trials (30%) failed or timed out. The system under test may be fragile or inconsistent.
```

Finally, the best parameter set found is printed to stdout as JSON:

```json
{
  "value": 0.9123,
  "params": {
    "alpha": 0.418,
    "beta": 11.2
  },
  "trial": 17
}
```
