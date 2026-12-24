# Bow River at Banff: Lumped Model Calibration

This directory contains the serial OSTRICH calibration case for a lumped SUMMA model of the Bow River basin upstream of the Banff streamflow gauge `05BB001`. The SUMMA domain contains one grouped response unit (GRU) and one hydrologic response unit (HRU).

SUMMA uses hourly CAMELS-SPAT ERA5 forcing from `CAN_05BB001_lumped_2002_2009.nc`. OSTRICH uses dynamically dimensioned search (DDS) to calibrate the model. Each trial starts from `model/settings/SUMMA/states/coldState.nc` on October 1, 2002. SUMMA simulates the first water year with the candidate parameters so that the model states can adjust before calibration.

The calibration covers October 1, 2003, through September 30, 2005. SUMMA writes the September 30 average at the following midnight, so `fileManager.txt` sets the end time to `2005-10-01 00:00`. The diagnostics shift the daily timestamps back one day to align the 731 calibration days with the observations. OSTRICH minimizes negative KGE′ over this period.

The case requires `Ostrich` and `summa.exe`; see the [repository overview](../README.md#prerequisites) for tested versions. Follow the [Section 1.6 calibration assignment](ASSIGNMENT.md) to run the Slurm experiments and prepare the memo. The [rubric](RUBRIC.md) and [example memo](SOLUTION.md) accompany the assignment.

## Layout

```text
bow_at_banff_lumped_calibration/
├── example_results/
├── ostIn.txt
├── model/
│   ├── forcing/
│   ├── settings/SUMMA/
│   ├── shapefiles/
│   └── simulations/ (created during calibration)
├── obs/
├── ostrich/
├── output_archive/ (created during calibration)
├── results/ (created during calibration)
└── scripts/
```

[`example_results/`](example_results/) contains the best trial from serial DDS job 72 on the virtual cluster. The daily streamflow CSV includes all 1,096 simulated days. The hydrograph and KGE′ (`0.375066`) cover only the 731 calibration days. The example also includes the calibrated SUMMA parameters (`trialParams.nc`) and OSTRICH multiplier names and values (`multipliers.tpl` and `multipliers.txt`).

[The scaling table](example_results/scaling_results.csv) reports the seven parallel DDS runs in Table 7 of the [example memo](SOLUTION.md). Speedup uses the one-worker MPI run as its baseline. Running or clearing the calibration leaves `example_results/` intact.

`obs/` contains observed daily streamflow for station `05BB001`.

`model/forcing/4_SUMMA_input/` contains SUMMA meteorological forcing files. The active file is selected by `model/settings/SUMMA/forcingFileList.txt`.

`model/settings/SUMMA/` contains the SUMMA configuration, attributes, parameter tables, state files, and trial parameter files.

`ostIn.txt` runs `scripts/run_trial.sh` with serial DDS for 40 evaluations, minimizes negative KGE′, and preserves the best trial with `scripts/save_best.sh`.

`ostrich/` contains the multiplier template and current multiplier values.

`scripts/run_ostrich.sh` runs the serial OSTRICH calibration.

## Serial Calibration

For a direct serial run on a local machine or within a suitable compute allocation, run the calibration from this directory:

```sh
./scripts/run_ostrich.sh
```

The command assumes that `python`, `summa.exe`, and `Ostrich` are available. Override executable paths used by calibration trials when needed:

```sh
PYTHON=/path/to/python \
SUMMA_EXE=/path/to/summa.exe \
./scripts/run_ostrich.sh
```

During a run, `model_run.log` records calibration phases, previous `run1` outputs are removed for each trial, regenerated diagnostics are written to `results/`, and the best trial is written to `output_archive/`.

Remove generated SUMMA outputs, diagnostics, OSTRICH worker directories, OSTRICH logs, Slurm logs, timing files, scaling archives, and the best-trial archive with:

```sh
./scripts/clear_outputs.sh
```
