This repository contains the code and data for Engineering Determinism in Quantum Zeno Photonic Gates (C. M. Vadlamani, D. Lopez, Y. Huang).

A controlled-phase gate based on quantum Zeno blockade in a χ(2) microresonator works cleanly only for the right input pulses; otherwise it leaves the two photons entangled in time. The notebook QZB_gate_design.ipynb:

simulates the gate exactly at the two-photon level;
trains a tree-ensemble surrogate with active learning to screen 306,735 pulse configurations;
verifies every candidate with the exact simulator;
reproduces every table and simulated figure of the paper, including the intrinsic-loss, detuning and nonlinear-coupling analyses.

The results/ folder holds the score of every exactly simulated configuration.

Requirements: Python 3.10 or later, NumPy, SciPy, pandas, scikit-learn, Matplotlib.
