# PyBaMM-SPM-Voltage-dQdV-exploration

## What this is
A small exploration of physics-based battery simulation with PyBaMM,
using the Single Particle Model (SPM) and the Chen2020 parameter set.

## What I did
![SPM voltage curves at different C-rates](spm_voltage_curves_c_rates.png)
![dQ/dV at C/10](dqdv_c10.png)
- Simulated discharge at different C-rates
- Compared voltage curves and polarization with increasing C-rate
- Computed dQ/dV from the simulated curves and interpreted the peaks

## What this is not
This is exploration, not calibration. No parameters were fitted to
experimental cell data, and no degradation mechanisms were modelled.

## Why it matters
It connects electrochemistry with data analysis: the same dQ/dV
signatures used to diagnose real cycling data appear here from
first principles, which helps interpret experimental features.

## How to run
```bash
pip install pybamm matplotlib
pybamm-spm-crate-dqdv.ipynb
```
