# Notes for coding agents

Archetype AI's anomaly discovery quickstart on the Tennessee Eastman Process (a simulated
chemical plant): an Anomaly Detection Agent fitted on normal operation only, built and run on Newton,
Archetype's platform. [README.md](README.md) describes every stage.

## Walking someone through it

If you're asked to set up, try, demo or walk someone through this quickstart, follow
[.claude/skills/tep-walkthrough/SKILL.md](.claude/skills/tep-walkthrough/SKILL.md). It is
written as a skill, in plain instructions and scripts any coding agent can follow: setup, then
an overview (Step 0), then three steps (data, build, run) with charts, pausing for the user between steps.

- **Charts:** the scripts write SVG files to `walkthrough_out/`. Show them inline if you
  can; otherwise give the user the paths.
- **Long runs:** each platform script blocks for 3 to 5 minutes on the free trial, longer
  than many command timeouts (often 2 minutes). Run them in the background or in a
  terminal, and wait for the line that marks the end:

  | Script | About | Done when it prints |
  |---|---|---|
  | `scripts/step2_optimize.py` (Step 2) | 3 min | `--- walkthrough_out/step2.md` |
  | `scripts/step3_run.py` (Step 3) | 3.5 min | `2/2 runs done`; then run `scripts/step3_charts.py` |
  | `fit/test.py` | 3 min | `platform: macro-F1` (not the earlier `eval evl_…: 1 test file(s)` line, which comes seconds after it starts) |
  | `fit/deliver.py` | 3 min | `1 outputs in eval_out/delivery` |
  | `fit/app_blueprint.py` (optional, after the test) | ~5 min (not timed) | `app-serving blueprint:` |

  If a run is cut off anyway (a timeout, a dropped connection), rerun the same command.
  Each script saves its platform ids before it waits, so a rerun goes back to checking the
  same optimization, eval or sessions instead of starting new ones: Step 2 from
  `fit/out/optimize_state.json`, Step 3 from `walkthrough_out/step3/state.json`, the test
  from `fit/out/test_state.json`, the delivery from `fit/out/deliver_state.json` and
  `fit/app_blueprint.py` from `fit/out/app_blueprint_state.json`.

## Working in this repo

- **Setup:** `./setup.sh` (Git LFS data, `.venv`, requirements, `.env`). Run every script
  from the repo root with `.venv/bin/python`.
- **API key:** never print it, paste it, or ask for it in chat. If `./setup.sh` exits with
  status 2, ask the user to run `./setup.sh` in their own terminal and type the key at its
  hidden prompt. It finds the right endpoint (production or free trial) from the key.
- **Data:** `data/roles/` is a mini dataset, one file per role (5 training runs; IDV 1
  and IDV 10 in 24 h runs), cut from the Tennessee Eastman Process data (see the README).
- **Saved runs:** scripts write state to `fit/out/` and `eval_out/` (both gitignored) and
  resume from the ids in them.
- **Platform cost:** the stages create jobs on Newton under the user's key. Run them when
  asked, and say how long they'll take first. `fit/cleanup.py --yes` deletes the sessions,
  deployments and packages they leave.
