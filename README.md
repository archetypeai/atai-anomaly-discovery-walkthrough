# Anomaly Discovery Agent: Simple Walkthrough

Build an **Anomaly Detection Agent** that watches a simulated chemical plant and raises
an alarm when it stops running normally. It learns from **normal operation only**: it
never needs examples of faults.

Two names you'll see along the way:

- **Newton** is Archetype AI's world model. It reads raw sensor data and turns it into a
  form physical agents can understand.
- **The Archetype platform** is the service around Newton. Its Agent APIs store your
  files, build the agent and run it.

The three steps, after a one-time setup:

| step | what happens | where it runs | time (free trial) |
|---|---|---|---|
| [Setup](#setup) | Git LFS data, Python environment, API key | this machine | 1-3 min |
| [1 · The data](#step-1-the-data) | what the plant's sensor data looks like, and what each data file is for | nothing runs | - |
| [2 · Build](#step-2-build-the-anomaly-detection-agent) | the platform builds the agent: Newton reads the sensor data, the agent learns what "normal" looks like from it, and the platform picks the best settings | Archetype platform | about a minute |
| [3 · Run](#step-3-run-it) | the agent checks two runs it has never seen, one normal and one with a fault; two charts show when it raised the alarm | Archetype platform, charts on this machine | about a minute |

## Walk through it with a coding agent

The repo carries a walkthrough skill for coding agents,
[`tep-walkthrough`](.claude/skills/tep-walkthrough/SKILL.md), and this README follows
its order: setup, an overview, then the three steps. The agent sets the repo up, runs
each step's script, shows the charts and explains them in plain language, pausing after
each step. About 5 minutes in all. In the repo, ask your coding agent:

```text
Follow .claude/skills/tep-walkthrough/SKILL.md and walk me through this repo.
```

If your agent loads skills from `.claude/skills/`, `/tep-walkthrough` does the same. From
anywhere else (the agent clones the repo first):

```text
Clone https://github.com/archetypeai/atai-anomaly-discovery-walkthrough.git into a new folder and follow .claude/skills/tep-walkthrough/SKILL.md.
```

Agents also find it through [`AGENTS.md`](AGENTS.md). The key is never typed into the
chat: set `ATAI_API_KEY` in your shell first, or run `./setup.sh` in a terminal when the
walkthrough asks.

## Setup

```sh
git clone https://github.com/archetypeai/atai-anomaly-discovery-walkthrough.git   # needs Git LFS
cd atai-anomaly-discovery-walkthrough
./setup.sh
```

`setup.sh` fetches the data (Git LFS), creates `.venv`, installs `requirements.txt`
(numpy, pandas) and writes `.env` with `ATAI_API_KEY`, from your environment or a hidden
prompt. It finds `ATAI_API_ENDPOINT` by asking production and the free trial which one
accepts the key, so the same command works for both. Safe to rerun.

**Python 3.10 or newer** is needed (last tested on 3.12). macOS's built-in `python3` is
3.9, which is too old: install a newer one first (`brew install python`). `setup.sh` uses
the newest Python it finds and says so if there is none.

Then run every script from the repo root with the environment active
(`source .venv/bin/activate`). Each script saves its ids in `fit/out/` or
`walkthrough_out/` and resumes from them; to start again from scratch, move `fit/out/`,
`walkthrough_out/` and `eval_out/` aside.

**On the free trial** (`try.archetypeai.app`) batch jobs run on GPU and serving on CPU;
jobs run 3 at a time and stop after 2 hours. The scripts detect it from the endpoint and say when they change a
default for it.

## Step 1: The data

**What it does:** introduces the data. Nothing runs yet.

The data is a simulated chemical plant, the Tennessee Eastman Process (Downs & Vogel,
1993) in the Rieth et al. (2017) release ([public domain](#data-attribution)): 33
sensors (22 measurements, 11 controller outputs), one reading every 3 minutes. The
original dataset (40 training runs, 20 kinds of fault, 48-hour runs) is cut down to a
small sample (5 training runs, 2 faults, 24-hour runs) to make every step faster. Each
file in `data/roles/` is one role:

| file | role | what's in it |
|---|---|---|
| `tep_library.csv` | **Training:** the agent studies these runs to learn what normal looks like (Step 2). | 5 normal runs, 24.8 h each |
| `tep_validation.csv` | **Choosing the settings:** the platform tries a few settings and keeps the one that best tells normal from faulty here (Step 2). | 2 normal runs + 2 faulty runs (IDV 1, IDV 10), 24 h each |
| `tep_test.csv` | **Testing:** the agent checks runs it has never seen, to show it works on new data (Step 3). | 2 normal runs + 2 faulty runs (IDV 1, IDV 10), 24 h each |

- The Anomaly Detection Agent learns from **normal runs only**. It never sees a fault
  while learning.
- Each faulty run is normal for 8 hours, then a fault starts: **IDV 1** (a step in the
  feed mix; easy to spot) or **IDV 10** (random feed-temperature variation; hard to
  spot).
- No run appears in two files.

More detail:

- **Labels:** validation and test carry a `label` column (`anomaly` from hour 8 of a
  faulty run, `normal` elsewhere).
- **Each file joins its runs** with a one-day gap in the timestamps. The platform marks
  any window across a gap invalid, so no window mixes two runs.
- **Values are z-scored** with the training runs' statistics, so 0 is a sensor's usual
  level.
- **A fourth file,** `tep_delivery.csv` (2 normal runs, IDV 1, IDV 10), has no labels:
  they are held back in `data/roles/labels/`. The walkthrough doesn't use it; see
  [Going further](#going-further-test-deliver-score).

## Step 2: Build the Anomaly Detection Agent

**What it does:** the Archetype platform builds the Anomaly Detection Agent. Newton
reads the sensor data in the training file; the agent learns what normal looks like from
it; and the platform tries 2 settings on the validation file and keeps the one that best
tells normal from faulty.

**How long:** about 50 seconds on the free trial (a few seconds to upload, the rest on
the platform). Longer if the platform is busy.

```sh
python3 .claude/skills/tep-walkthrough/scripts/step2_optimize.py
```

- **On the Archetype platform (through its Agent APIs):** creates a project,
  `AD TEP quickstart`, that holds everything the walkthrough makes; stores the 2 files,
  fits the Anomaly Detection Agent on normal runs only, and scores each setting.
- **Newton, the world model:** turns every 2.4-hour window into a fingerprint (an
  embedding) with Omega, its pretrained sensor encoder. Those fingerprints are what the
  agent learns from.
- **On this machine:** uploads the 2 files, starts the job and reads back the results.

The script prints a link to the optimization in the console, then a summary of the
winner: how many of its alarms were real faults (precision), how many fault windows it
caught (recall), and macro-F1, the overall score out of 1.

Under the hood, the script runs `fit/optimize.py --embeddings`, an optimization on the
project's copy of the `ad` blueprint. Each window's fingerprint is Omega's embedding of
every sensor plus 4 statistics per sensor (`std,range,slope,median`), compressed with
PCA to 16 numbers and scored by a Local Outlier Factor model: the further a window is
from the normal windows it learned, the higher its anomaly score. The settings are
window 48 (2.4 h), step 8 (a verdict every 24 min), L2 and threshold 1.215; only the
number of neighbours is searched, **k = 5** against **k = 10**.

**Expect** from the optimization (free trial, 2026-11-07, 52 s):

```
otr_…  completed {"n_neighbors": 10}  macro_f1 0.8839  foreground_macro_f1 0.8732  detection_recall 0.7750  detection_precision 1.0000
otr_…  completed {"n_neighbors": 5}   macro_f1 0.8532  foreground_macro_f1 0.8310  detection_recall 0.7375  detection_precision 0.9516
```

k = 10 wins. Most missed fault windows are IDV 10's. `--embeddings` pins Omega's
embeddings in the output, which Step 3's map needs. To try other settings, run
`fit/optimize.py` yourself with `--new` and `--window`, `--step`, `--k`, `--metric`,
`--pca`, `--threshold LOW:HIGH`, `--features`, `--trials`.
**Writes:** `walkthrough_out/step2.md`, `walkthrough_out/step2.json`,
`fit/out/optimize_<id>.json`, `fit/out/optimize_state.json`.

## Step 3: Run it

**What it does:** the Archetype platform runs the Anomaly Detection Agent from Step 2 on
data it has never seen. Newton turns every 2.4-hour window into a fingerprint and the
agent scores it: the higher the score, the less it looks like normal.

**How long:** about 50 seconds on the free trial, for both runs together (measured
2026-11-07, before the move to packages, deployments and sessions; not yet rerun).
Longer if the platform is busy.

```sh
python3 .claude/skills/tep-walkthrough/scripts/step3_run.py
python3 .claude/skills/tep-walkthrough/scripts/step3_charts.py
```

- **On the Archetype platform (through its Agent APIs):** saves Step 2's winning setting
  as a reusable Anomaly Detection Agent in the project (a promoted blueprint), packages
  and deploys it in batch, then runs it on 2 test runs it has never seen, both at once:
  one normal and one with fault IDV 1, with their answers removed. They show whether it
  catches the fault.
- **Newton, the world model:** turns every window of both runs into a fingerprint, for
  the agent to score.
- **On this machine:** prepares those inputs, then draws two charts.

The two charts:

- **Embedding map** (`walkthrough_out/step3_pca.svg`): a picture of Newton's embeddings.
  Each dot is one 2.4-hour window from either run, placed by its embedding (the
  fingerprint Newton made of it, with the per-sensor statistics), so windows that
  behaved alike sit close together. A dot is blue where the agent said normal and red
  where it said anomaly. An embedding has thousands of numbers, so the map flattens them
  to two: its axes are the two directions in which the windows differ most (PCA).
- **Anomaly score** (`walkthrough_out/step3_score.svg`): the score over time for both
  runs, against the threshold. Expect the faulty run's first sustained alarm (3 windows
  in a row over the threshold) about 1-1.5 hours after the fault starts. A normal run
  can cross the line now and then: that's a false alarm.

`step3_run.py` prints console links for the deployment and its sessions, and blocks
until both runs are downloaded. If it is interrupted, rerun it: it resumes from
`walkthrough_out/step3/state.json`. `sampling-rate variance` warnings in a run's log are
expected: the test file joins its runs with a one-day gap, and the platform marks any
window across a gap invalid on purpose.
**Writes:** the two charts, `walkthrough_out/step3.md`, `walkthrough_out/step3.json`,
`walkthrough_out/step3/`.

That's the walkthrough: an Anomaly Detection Agent built from normal runs only, and run
on runs it had never seen.

## Going further: test, deliver, score

Steps 1 to 3 build an agent and run it. Before you rely on one, you would want to know
three more things, and the `fit/` scripts answer them for the agent you built in Step 2:

| question | what you do | script |
|---|---|---|
| **How good is it, really?** | Grade it once on runs that played no part in building it. | `fit/test.py` |
| **What does using it look like?** | Hand it new data with no answers attached, as a plant would, and collect its alarms. | `fit/deliver.py` |
| **How did that go?** | Compare those alarms with what actually happened: which faults it caught, how fast, and how often it cried wolf. | `fit/score_delivery.py` |

Run them in this order, after Step 2. The first two take about a minute each on the free
trial; the third runs on this machine in seconds.

### Test it once: how good is it, really?

```sh
python3 fit/test.py
```

Step 2's scores came from the validation file, the same file used to pick the winning
setting, so they flatter the agent a little: it was chosen because it did well there.
The test file has played no part so far, which makes it a fair exam.

1. **Save the winner.** The best setting from Step 2 becomes a reusable agent on the
   platform (a promoted blueprint), the same thing Step 3 does. `--trial otr_…` picks
   another setting.
2. **Grade it.** The platform runs it over the whole test file (2 normal runs, an IDV 1
   run and an IDV 10 run) and compares each verdict with the file's answers.
3. **Double-check.** The script recounts the results from the individual verdicts and
   confirms they match the platform's totals before reporting.

**Expect** (free trial, 2026-11-07, about 1 min):

```
eval evl_…  blueprint ad-otr_…  (window 48, step 8, threshold 1.215; 15 abstained)
  platform: macro-F1 0.7512  anomaly F1 0.6667  recall 0.5000  precision 1.0000
  false alarms, fault-free run             0 /    110  0.0000
  false alarms, faulty runs, first 8 h     0 /     30  0.0000
  window detection per IDV (mean 0.500):
    idv_01     40 /    40  1.000
    idv_10      0 /    40  0.000
```

- **The easy fault is caught every time, the hard one never.** After IDV 1 starts, all
  40 of its windows raise the alarm. IDV 10's 40 windows stay under the alarm line in
  this run, so none do.
- **No false alarms:** not one of the 140 normal windows raised the alarm.
- **Overall score:** macro-F1 0.75 out of 1, against 0.88 on validation. That drop is
  the point of testing on untouched data.
- **The 15 "abstained" windows** span the gap between two runs, and are skipped on
  purpose.

Take this exam **once**. If you change the settings after seeing the result and test
again, the agent has in effect seen the answers, and the score stops being a fair one.
**Writes:** `fit/out/test.json`, `fit/out/test-predictions.ndjson`,
`fit/out/test_state.json`.

### Deliver: what does using it look like?

```sh
python3 fit/deliver.py
```

In real use nobody tells the agent which readings are faults. This step works the same
way: the delivery file (2 normal runs, an IDV 1 run and an IDV 10 run) has no answers in
it. They are kept aside in `data/roles/labels/` for the next step.

1. **Package and deploy** the saved agent on the platform, as in Step 3.
2. **Run** it over `tep_delivery.csv`: one session reads the whole file.
3. **Download** its output: an anomaly score and a normal-or-anomaly verdict for every
   2.4-hour window, one every 24 minutes of plant time.

**Expect:** about a minute on the free trial (measured 2026-11-07, before the move to
packages, deployments and sessions; not yet rerun). The script logs the package, the
batch deployment and the session as it creates them, and ends with
`1 outputs in eval_out/delivery`. `sampling-rate variance` warnings in the run's log are
expected: they come from the one-day gap between joined runs, where windows are skipped
on purpose. Don't raise `sample_rate_interval_tolerance` to silence them.
**Writes:** `eval_out/delivery/ad-output-delivery.csv`, `fit/out/deliver_state.json`.

### Score the delivery: how did that go?

```sh
python3 fit/score_delivery.py
```

Now the kept-aside answers come out, and the script lines them up with the agent's
alarms. Nothing runs on the platform. For each fault it reports:

- **Detection rate (`det%`):** of the windows after the fault started, the share that
  raised the alarm.
- **Runs detected (`sims`):** whether the fault was caught at all. It counts once the
  alarm holds for 3 windows in a row, so a single spike doesn't count.
- **Delay (`delay h`):** how long after the fault started that happened.
- **AUROC:** how well the score separates faulty from normal, whatever the alarm line: 1
  is perfect, 0.5 is a coin flip.

And for the normal windows, the **false-alarm rate:** how often it raised the alarm when
nothing was wrong.

**Expect** (free trial, 2026-11-07):

```
ad-output-delivery.csv: 220 windows, 15 invalid  score median 1.073  p99 7.631  max 7.985

=== AD agent — artifact threshold 1.215, sustain 3 ===
  IDV    type                              det%      sims  delay h  AUROC
  idv_01 step  A/C feed ratio             100.0       1/1     0.00  1.000
  idv_10 rand  C feed temp                 62.5       1/1     6.40  0.851

  false-alarm rate on normal windows: 0.71%  (1 / 140)
  mean detection rate: 81.2%   sims detected: 2/2   macro AUROC: 0.925
```

- **Both faults are caught.** IDV 1 at once. IDV 10 after 6.4 hours, with 62.5% of its
  windows over the alarm line. This IDV 10 run strays further from normal than the one
  in the test file, which was missed: the hard fault is hit and miss.
- **One false alarm** in 140 normal windows (0.71%).
- **Delays come in steps of 24 minutes,** since that is how often the agent gives a
  verdict.

**Writes:** `eval_out/delivery/evaluation.json`.

## Clean up

```sh
python3 fit/cleanup.py           # list what would be deleted, and what stays
python3 fit/cleanup.py --yes     # delete it
```

Deletes what the runs left on the platform: the sessions, deployments and packages from
Step 3 and from the delivery. The project, the saved agent (the promoted blueprint), the
optimization and the test's evaluation stay.

## Repo layout

| path | what it is |
|---|---|
| `setup.sh`, `requirements.txt`, `.env.example` | setup |
| `data/roles/` | Step 1: the role files, their label sidecars and `manifest.json` (Git LFS) |
| `.claude/skills/tep-walkthrough/` | the coding-agent walkthrough: its instructions, talking points and the Step 2 and Step 3 scripts; it writes to `walkthrough_out/` |
| `fit/optimize.py` | Step 2's build |
| `fit/test.py` | going further: the one-shot test; Step 3 uses its promote |
| `fit/deliver.py` | going further: the delivery |
| `fit/score_delivery.py`, `fit/evaluate_detection.py`, `fit/tep_common.py` | going further: scoring the delivery |
| `fit/cleanup.py` | delete what the runs left on the platform |
| `ad_api.py`, `fit/atai.py` | stdlib platform helpers: requests, uploads, polling, resume state |
| `AGENTS.md` | notes for coding agents |

## Licence

The code is under the [Apache License 2.0](LICENSE). The data is the Rieth et al.
release, dedicated to the public domain: see [Data attribution](#data-attribution).

## Data attribution

All process data used here comes from **Additional Tennessee Eastman Process
Simulation Data for Anomaly Detection Evaluation**:

- **Authors:** Cory A. Rieth, Ben D. Amsel, Randy Tran, Maia B. Cook.
- **Dataset:** Harvard Dataverse, 2017,
  [doi:10.7910/DVN/6C3JR1](https://doi.org/10.7910/DVN/6C3JR1).
- **Original process:** Downs, J. J., & Vogel, E. F. (1993). *A plant-wide
  industrial process control problem.* Computers & Chemical Engineering, 17(3),
  245–255.
- **Terms:** a public-domain dedication; the dataset's user agreement allows
  copying, modifying and distributing the work without permission.
- **No endorsement:** neither the authors nor Pacific Science & Engineering
  Group, Inc. are involved in this example or endorse it.

**What was changed** (the files in `data/roles/`): 17 runs were selected and cut to
their first 24 hours (training runs: 496 rows); 33 of the 52 variables were kept; every
channel was z-scored with the training runs' statistics; timestamps were added (180 s
per sample, a day's gap between runs); runs were joined into one file per role, with
labels derived from the documented fault onset.
