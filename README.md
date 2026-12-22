# Daily Python for Wireless Communications

A hands-on, beginner-friendly Jupyter notebook series for students, wireless engineers and researchers who want to turn mathematical communication models into reproducible Python simulations.

## Start here

Each lesson is designed for **20–30 minutes** and contains a learning objective, mathematical explanation, practical exercise, hint, runnable solution, expected output, checks, and an optional challenge. Start from Day 1 and work through the notebooks in order.

## Current lessons

| Day | Topic |
| --- | --- |
| 1 | [Variables and received signal power](notebooks/day_001_received_power.ipynb) |
| 2 | [Data types and signal-to-noise ratio](notebooks/day_002_snr.ipynb) |
| 3 | [Conditional statements and outage detection](notebooks/day_003_outage_detection.ipynb) |
| 4 | [Lists and multi-user wireless channels](notebooks/day_004_multi_user_channels.ipynb) |
| 5 | [Loops and multi-user SNR analysis](notebooks/day_005_loops_and_snr.ipynb) |
| 6 | [Dictionaries and tuples for wireless user management](notebooks/day_006_wireless_user_database.ipynb) |

## Planned roadmap

1. Python fundamentals: variables, data structures, loops, functions, and debugging.
2. Numerical computing: NumPy, SciPy, Pandas, Matplotlib, probability, linear algebra, and Monte Carlo.
3. Digital communications and signal processing: modulation, AWGN, fading, and BER.
4. Advanced wireless systems: MIMO, OFDM, channel estimation, and beamforming.
5. Integrated sensing and communication (ISAC): sensing metrics, physical-layer security, secrecy rate and optimization.
6. Machine learning and deep learning for wireless systems, reinforcement learning, and LLMs/AI agents.

The first six lessons are available now. Later topics are planned, not yet implemented.

## Run locally

Requirements: Python 3.10+ and JupyterLab.

```bash
python -m pip install -r requirements.txt
python -m jupyter lab
```

Open the `notebooks/` directory, select a lesson and run the code cells from top to bottom. Try the task before looking at the solution. The included check cell verifies key results.

## Modeling assumptions

Early exercises use synthetic deterministic channel coefficients, positive noise powers, and independent links. Thresholds and parameter values are illustrative; later exercises will introduce realistic channel and noise models, random seeds, and statistical validation.

Feedback, corrections, and suggestions for future exercises are welcome.
