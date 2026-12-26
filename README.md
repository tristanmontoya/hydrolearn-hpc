# High-Performance Parallel Computing for Hydrologic Modeling

This repository contains the Bow River at Banff case files for the *High-Performance Parallel Computing for Hydrologic Modeling* module on [HydroLearn](https://hydrolearn.org/), developed by Tristan Montoya, Hongli Liu, and Raymond Spiteri. Work through the following two scenarios in order, corresponding to Sections 1.5 and 1.6 of the HydroLearn module, respectively:

- **[Guided Example: Parallel Execution of a Distributed Hydrologic Model](bow_at_banff_distributed_execution/EXAMPLE.md)** (60 minutes). Run a serial SUMMA-mizuRoute simulation, distribute the 52 GRUs across CPU cores, and compare runtime, speedup, and efficiency.
- **[Learning Activity: Parallel Calibration of a Lumped Hydrologic Model](bow_at_banff_lumped_calibration/ASSIGNMENT.md)** (120 minutes, including the memo). Use SUMMA and OSTRICH to compare calibration runtimes across worker counts and prepare one technical memo with a recommendation. The [rubric](bow_at_banff_lumped_calibration/RUBRIC.md) and [example memo](bow_at_banff_lumped_calibration/SOLUTION.md) accompany this activity.

Plan for about five hours to complete the full module, including the technical memo. Allow extra time for setup and model runs on slower computers.

Much of the content in this repository is based on the original SUMMA parameter estimation workflows provided at https://github.com/CH-Earth/summa_calib, adapted for use in the HydroLearn HPC course and execution on the [virtual HPC cluster](https://github.com/tristanmontoya/vhpc-hydrotools).

## Module Learning Objectives

By the end of the module, learners will be able to:

1. Analyze the computational structure of a hydrologic modeling workflow in order to design a scalable parallel execution strategy that improves runtime and resource utilization.
2. Produce reusable, automated, and well-documented job scripts to implement a given parallel execution strategy on an HPC system.
3. Assess alternative HPC execution strategies in terms of speedup and parallel efficiency, and interpret the results in relation to workflow characteristics and execution strategy.

## Prerequisites

The virtual HPC cluster includes Slurm and the modeling tools below. On another cluster, use a shared working directory and a Slurm installation with MPI support for the calibration activity.

- Python 3.12 for repository scripts (available from [python.org/downloads](https://www.python.org/downloads/) or a version/package manager like `pyenv`, `conda`, or `uv`).
- `summa.exe` for SUMMA model execution (tested with `v3.3.0`; available at [CH-Earth/summa](https://github.com/CH-Earth/summa)).
- `mizuRoute.exe` for routing model execution (tested with `v1.2.3`; available at [ESCOMP/mizuRoute](https://github.com/ESCOMP/mizuRoute)) plus NCO commands `ncks`, `ncap2`, and `ncrcat` for the distributed execution case (available via `apt install nco` on Ubuntu/Debian or `brew install nco` on macOS).
- `Ostrich` for serial calibration and `OstrichMPI` for the parallel DDS worker-count study (tested with source release `v21.03.16`; available at [DOI-BOR/ostrich](https://github.com/DOI-BOR/ostrich), although note that the calibration logs report the version number as the compilation date rather than the source tag).

The Python scripts are tested with Python 3.12, and the required packages are listed in `requirements.txt`. To create a local virtual environment and install the required packages, run:

```sh
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Scripts use `PYTHON` when set, otherwise `python`. SUMMA scripts use `SUMMA_EXE` when set, otherwise `summa.exe`; the distributed routing script also supports `MIZUROUTE_EXE`.

## Acknowledgements

Funding for this project was provided by the National Oceanic and Atmospheric Administration (NOAA), awarded to the Cooperative Institute for Research to Operations in Hydrology (CIROH) through the NOAA Cooperative Agreement with The University of Alabama, NA22NWS4320003.
