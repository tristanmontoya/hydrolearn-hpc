# Bow River at Banff: Distributed Model Execution

This directory contains the serial SUMMA and mizuRoute example for the distributed Bow River basin upstream of the Banff streamflow gauge `CAN_05BB001`. The SUMMA domain contains 52 grouped response units (GRUs), each with one hydrologic response unit (HRU).

The simulation covers the 2004 water year (`2003-10-01` through `2004-09-30`). SUMMA reads hourly CAMELS-SPAT ERA5 forcing from `CAN_05BB001_era5_distributed_2002_2009.nc` and starts from `model/settings/SUMMA/states/coldState_restart_2003093023.nc`. This restart contains the model state after spin-up, so the timed runs skip the warm-up year.

SUMMA writes each daily average at the following midnight. The file manager therefore ends the run at `2004-10-01 00:00` to include September 30. The workflow shifts the daily timestamps back one day before mizuRoute routes `averageRoutedRunoff_mean` through the 52-segment network in `model/settings/mizuRoute/topology.nc`.

Diagnostics compare simulated and observed daily streamflow at the Banff gauge over all 366 days. The serial reference run gave a KGE' of `0.907`.

The case requires `summa.exe`, `mizuRoute.exe`, and NCO; see the [repository overview](../README.md#prerequisites) for tested versions. Follow the [Section 1.5 guided example](EXAMPLE.md) to submit the serial job, split the watershed across CPU cores, and compare the measured runtimes.

## Layout

```text
bow_at_banff_distributed_execution/
├── example_results/
├── model/
│   ├── forcing/
│   ├── settings/
│   │   ├── SUMMA/
│   │   └── mizuRoute/
│   ├── shapefiles/
│   └── simulations/
├── obs/
├── results/ (created during a run)
└── scripts/
```

[`example_results/`](example_results/) contains the reference KGE' (`KGE.txt`), daily simulated streamflow (`streamflow_simulated.csv`), and hydrograph (`obs_vs_sim.png`). Running the model or clearing its outputs leaves these files intact.

`obs/` contains observed daily streamflow for station `CAN_05BB001`.

`model/forcing/4_SUMMA_input/` contains SUMMA meteorological forcing files. The active file is selected by `model/settings/SUMMA/forcingFileList.txt`.

`model/settings/SUMMA/` contains the SUMMA file manager, decisions, output control, attributes, trial parameters, state files, and parameter tables.

`model/settings/mizuRoute/` contains `mizuRoute.control`, `topology.nc`, and `param.nml.default`.

`model/shapefiles/` contains GIS inputs used to build the distributed basin and river network attributes.

`scripts/run_SUMMA_mizuRoute.sh` runs all 52 GRUs in one serial SUMMA process.

## Serial Execution

For a direct serial run on a local machine or within a suitable compute allocation, run the model from this directory:

```sh
./scripts/run_SUMMA_mizuRoute.sh
```

The command assumes that `python`, `summa.exe`, `mizuRoute.exe`, and NCO tools (`ncks`, `ncap2`, and `ncrcat`) are available. Override executable paths when needed:

```sh
PYTHON=/path/to/python \
SUMMA_EXE=/path/to/summa.exe \
MIZUROUTE_EXE=/path/to/mizuRoute.exe \
./scripts/run_SUMMA_mizuRoute.sh
```

During a run, `model_run.log` records phases, previous `run1` outputs are removed, and regenerated diagnostics are written to `results/`.

Remove generated `run1` outputs, diagnostics, and `model_run.log` with:

```sh
./scripts/clear_outputs.sh
```
