# 02456 Deep Learning — Project 1: Physics-Informed Neural Networks

**Technical University of Denmark (DTU)**  
**Course:** 02456 Deep Learning  
**Semester:** Fall 2026

## Project Overview

This repository contains the implementation and experimental results for Project 1, focused on Physics-Informed Neural Networks (PINNs).

The project consists of three tasks:

- **Task 1 — Analytical Network Derivatives:** Derivation of input gradients and Hessians for a shallow neural network, including computational complexity considerations.
- **Task 2 — Damped Harmonic Oscillator:** Comparison of data-only neural networks and PINNs, manual gradient derivation and validation, Adam versus L-BFGS-B optimization, and soft versus hard initial-condition enforcement.
- **Task 3 — One-Dimensional Heat Equation:** PINN implementation for heat diffusion, residual scaling, comparison with an analytical solution, and a classical finite-difference benchmark.

## Repository Contents

- `PINNs_Task2.ipynb` — Oscillator experiments, optimization comparisons, and gradient validation.
- `PINNs_Task3.ipynb` — Heat-equation experiments, PINN evaluation, and finite-difference benchmark.
- Project report (PDF), if included in the repository.

## Requirements

The notebooks use Python with NumPy, PyTorch, Matplotlib, and SciPy.

They can be executed in Google Colab or in a compatible local Python environment.

## Reproducibility

The notebooks document the experimental configurations, random seeds, network architectures, optimization settings, and evaluation procedures.

The experiments use fixed seeds for reproducibility. The reported results do not constitute a multi-seed robustness study.

The finite-difference benchmark in Task 3 provides an independent numerical reference for the one-dimensional heat equation.

## Main Findings

- Physics-informed training improves extrapolation compared with data-only fitting in the oscillator experiment.
- L-BFGS-B achieved lower training losses than Adam under the tested configurations.
- Hard initial-condition enforcement reduced extrapolation errors in the reported experiments.
- Residual scaling substantially improved the heat-equation PINN's accuracy.
- The classical finite-difference solver was more accurate for the fully specified heat-equation forward problem, although computational runtimes were not compared.

## Authors

Michelle Sánchez Ortiz (s261698)  
Marcelo Sánchez Rodríguez (s262086)

Technical University of Denmark — DTU Compute
