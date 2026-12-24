# Simulator measurements

Scripts that record and plot runs in the contest simulator. `record_run.py` logs `/odom`, `/cmd_vel` and `/imu`. Timing starts when the robot moves and ends when it is back at the start position.

```bash
python3 analysis/record_run.py --run-id my_run_01
python3 analysis/summarize_runs.py --data-dir analysis/data
python3 analysis/plot_runs.py --data-dir analysis/data --figures-dir analysis/figures
```

There are two separate runs in `data/`: `run_01` (28.4 m in 420.5 s) and `run_02` (28.3 m in 500 s). `run_01_baseline` is a copy of `run_01`, and `collector_round_005` is a copy of `run_02`.
