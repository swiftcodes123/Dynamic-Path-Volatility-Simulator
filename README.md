# Dynamic Path Volatility Simulator

A Monte Carlo simulation engine for modeling asset price paths under varying volatility conditions.

## Overview

This simulator generates thousands of stochastic price paths using geometric Brownian motion. It models different volatility regimes including constant volatility, step shocks, and random regime switching. The tool visualizes terminal distributions and calculates risk metrics to help understand tail events and drawdown scenarios.

## Features

- Monte Carlo path generation with configurable parameters
- Multiple volatility regime models
- Terminal distribution analysis with histograms
- Risk metrics: VaR, CVaR, maximum drawdown, probability of loss
- Interactive web interface for parameter adjustment
- Export functionality for simulation results

## Technical Stack

Python, Flask, NumPy, SciPy, Matplotlib, HTML/CSS/JavaScript

## Installation
```bash
pip install -r requirements.txt
python app.py
```

Access the simulator at http://localhost:5000

## Architecture
```
vol_simulator/
├── app.py              # Flask application
├── simulate.py         # Monte Carlo engine
├── models.py           # Stochastic models
├── templates/
│   └── index.html
└── static/
    └── plot.png
```

## Simulation Model

Uses geometric Brownian motion:
```
dS = μS dt + σS dW
```

Discretized as:
```
S(t+Δt) = S(t) × exp[(μ - σ²/2)Δt + σ√Δt × Z]
```

Where Z is drawn from a standard normal distribution.

## Use Case

Demonstrates understanding of stochastic modeling, numerical simulation, risk analysis, and quantitative methods applicable to portfolio management and derivatives pricing.
