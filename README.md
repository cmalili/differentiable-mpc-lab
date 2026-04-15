# differentiable-mpc-lab

Reproduction notes and from-scratch implementation work for:
"Differentiable MPC for End-to-end Planning and Control"

## Goals
1. Reproduce a small CPU-only pendulum/cartpole run locally.
2. Re-implement the forward MPC solver from scratch.
3. Add the fixed-point backward pass.

## Environment setup

Use Python 3.10 and install the dev environment into a local virtualenv:

```bash
python3.10 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip setuptools wheel
pip install -r requirements-dev.txt
```

`requirements-cpu.txt` is configured to pull the CPU PyTorch wheel on Linux.
