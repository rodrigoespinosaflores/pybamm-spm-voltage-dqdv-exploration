# PyBaMM-SPM-Voltage-dQdV-exploration

## What this is
A small exploration of physics-based battery simulation with PyBaMM,
using the Single Particle Model (SPM) and the Chen2020 parameter set.

## What I did
![SPM voltage curves at different C-rates](spm_voltage_curves_c_rates.png)
![dQ/dV at C/10](dqdv_c10.png)
- Simulated discharge at C/10, 1C and 2C with the SPM and Chen2020 parameters
- Voltage curves: as C-rate increases, polarization grows and usable capacity drops before the 2.5 V cutoff. This shows how kinetics and transport limit the cell, not just thermodynamics
- dQ/dV at C/10: the peaks mark phase transitions in the electrodes. The same signatures are used in experimental data to diagnose loss of lithium inventory and loss of active material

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
