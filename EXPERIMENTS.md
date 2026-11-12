# AI Cell fabric — every experiment, and where it lives

All results are simulation (chip-design simulation or software models). None is an FPGA or silicon measurement.

| # | Experiment | Headline result | File |
|---|---|---|---|
| 1 | Chip design vs reference model (RTL regression) | 354 of 354 runs match | `celos-hw-package-v0.4.zip` → `tb/`, `tb/regression_summary.txt` |
| 2 | Coordinated lying cells (framing attacks), with the "proof beats hearsay" rule | Honest cell wrongly offline cut from 18–37% to 1.5% or less | `celos-hw-package-v0.4.zip` → `golden/framing_bench.py`, `golden/framing_hw_results.txt` |
| 3 | Healing stress tests, with and without liars | Damaged regions repaired; results in the text files | `celos-hw-package-v0.4.zip` → `golden/stress*.py`, `golden/stress_*.txt` |
| 4 | FPGA build files and synthesis estimate | Top-level, UART and Arty A7 pin file; synthesis log for one cell | `celos-hw-package-v0.4.zip` → `fpga/`, `synth/` |
| 5 | AI training under faults, 16 cells | 96.3% accuracy, 0 restarts (checkpoint + restart: 95.4%, 2.5 restarts) | `celos-ai-tests-v2.zip` → `celos-training/` |
| 6 | Handwritten digit recognition on 16 self-healing cells | In `RESULTS.md` | `celos-ai-tests-v2.zip` → `celos-digits/` |
| 7 | Real-time customer workloads, 16 cells (space, defence, drones/robots, energy) | Celos + spares within 1% of fault-free on all four | `celos-ai-tests-v2.zip` → `celos-realtime/` |
| 8 | **AI training at scale, 16 to 4,096 cells** | Celos keeps 100% of training time at every size; checkpoint + restart falls to 5% at 1,024 and fails at 4,096 | `celos-scale-tests.zip` → `celos_training_scaled.cpp`, `t*.txt` |
| 9 | **Real-time workloads at 256 and 1,024 cells** | Celos within about 1% of fault-free; TMR falls to 47–92% | `celos-scale-tests.zip` → `celos_realtime_scaled.cpp`, `r*.txt` |
| 10 | **Data-centre what-if** (Meta Llama 3 failure log) | Job stops 419 → about 173; about 1M GPU-hours saved | `celos-scale-tests.zip` → `dc_replay.py`, `dc_results.txt` |
| 11 | Neural-network fault spread: shared brain vs cells | In `tests/test*_results.json` | `celos-tests.zip` → `test1.py`, `test2.py` |
| 12 | Byzantine (lying) cells, mesh speed, simulated month | In `tests/test*_results.json` | `celos-tests.zip` → `test3_parallel.py`, `test4.py` |
| 13 | Multi-agent learning experiment and live heal demo | In `marl_experiment_results.json` | `celos-live-demo.zip` |
| 14 | Spiritus self-healing stress benchmark | In `bench/stress_heal_results.json` | `spiritus-lang-v0.2.zip` → `bench/` |

Known limit (experiment 9): in live CPU simulation at 1,024 cells, the 100 frames-per-second
drone workload missed 10% of deadlines, because one CPU checks every cell in turn. To be confirmed on FPGA.
