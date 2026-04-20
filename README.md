# RL-MOTS: Reinforcement Learning-Based Multi-Objective Task Scheduling

This repository contains the supplementary code for the manuscript
*Reinforcement Learning-Based Multi-Objective Task Scheduling for Energy-Efficient and Cost-Effective Cloud-Edge Computing*.

## Structure
- `rlmots/` Core implementation (DQN agent, environment, baselines).
- `scripts/` Run simulations and training.
- `examples/` Example configs.
- `data/` VM and Task setup (from manuscript Table 1 and 2).

## Quick Start
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python scripts/run_simulation.py --config examples/example_config.yaml --episodes 50 --output out/
```

Results will be saved as CSV and figures in `out/`.

## License
MIT
