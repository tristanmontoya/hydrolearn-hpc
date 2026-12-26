# Learning Activity: Parallel Calibration of a Lumped Hydrologic Model

## 1.6.1 Activity Overview

**Estimated completion time:** 150 minutes, including writing the technical memo.

In this activity, you will take the role of a **research computing specialist advising a hydrologic modeling group** on how to speed up calibration of a lumped hydrologic model for the Bow River watershed upstream of the Banff gauge (`05BB001`) in Alberta, Canada. You will run the serial calibration, parallelize it with Slurm and MPI, and use your scaling results to recommend how the group should run future calibration studies.

The calibration workflow uses [SUMMA](https://github.com/CH-Earth/summa) (Structure for Unifying Multiple Modeling Alternatives) for hydrologic simulation and [OSTRICH](https://github.com/DOI-BOR/ostrich) (Optimization Software Toolkit for Research Involving Computational Heuristics) for model calibration.

In the [guided example](../bow_at_banff_distributed_execution/EXAMPLE.md), you distributed one simulation across spatial units. In this activity, you will distribute independent SUMMA model evaluations across workers as OSTRICH searches for parameter values that best fit observed streamflow in the same watershed.

The activity files, scripts, data, and a list of required software tools are available in the [HydroLearn HPC GitHub repository](../README.md). You can run the calibration workflow on the [virtual HPC cluster](https://github.com/tristanmontoya/vhpc-hydrotools), where the required tools are pre-installed, or on another Slurm cluster with the required software installed. If installing the required software on your own system, we strongly recommend that you use the versions specified in the repository's [README.md](../README.md) file to ensure compatibility with the provided scripts.

Prepare one concise technical memo with your findings and recommendations as a Markdown file or a PDF. Your memo should be self-contained and include the following sections:

1.  Serial Workflow
2.  Parallelization
3.  Performance Evaluation
4.  Recommendation and Reflection
5.  Reproducibility Appendix

This activity assesses [module objectives 1, 2, and 3](../README.md#module-learning-objectives).

See the [Assignment Instructions](#162-assignment-instructions) for what to include in each section of your memo, and use the [rubric](RUBRIC.md) to review your work.

## 1.6.2 Assignment Instructions

### Serial Workflow

Start with the serial OSTRICH calibration of the lumped SUMMA model. The workflow uses dynamically dimensioned search (DDS) to evaluate one candidate parameter set at a time.

Compared with the distributed workflow in [Section 1.5](../bow_at_banff_distributed_execution/EXAMPLE.md), this setup is simplified so that the calibration runs quickly enough for an instructional scaling test. The SUMMA model is configured in lumped form, where all spatial units are aggregated into a single basin representation. A separate routing model, which would normally combine the results from the spatial units to produce a single streamflow hydrograph, is not required in the lumped model.

Figure 11 illustrates the serial calibration pattern: OSTRICH proposes one candidate parameter set, the lumped model simulates streamflow, and the objective function is evaluated by comparing the simulated streamflow to observed streamflow:

<img src="../figures/calibration_lumped.png" alt="From an initial parameter guess, the model simulates streamflow and the optimizer scores the fit to observations. The loop repeats with new parameters until the stopping criterion is met." width="560">

**Figure 11.** In serial calibration, the optimizer waits for the current model evaluation to finish before choosing the next parameter set.

Each SUMMA trial starts with a one-year spin-up period (October 1, 2002, through September 30, 2003) to allow model states to adjust from their initial conditions. The next two water years (October 1, 2003, through September 30, 2005) then constitute the calibration period. Only daily streamflow from this period contributes to KGE′, and the simulation stops on the last day of calibration.

Calibration seeks the parameter vector $\boldsymbol{\theta}^*$ that maximizes the modified Kling-Gupta efficiency (KGE′) between the simulated streamflow $\mathbf{q}_s(\boldsymbol{\theta})$ and the observed streamflow $\mathbf{q}_o$ over the calibration period ([Kling et al., 2012](https://doi.org/10.1016/j.jhydrol.2012.01.011)):

$$
\boldsymbol{\theta}^* = \arg\max_{\boldsymbol{\theta} \in \boldsymbol{\Theta}}\, \mathrm{KGE}^{\prime}\!\left(\mathbf{q}_s(\boldsymbol{\theta}), \mathbf{q}_o\right).
$$

Here, $\boldsymbol{\theta}$ is the vector of parameter multipliers, $\boldsymbol{\Theta} \subset \mathbb{R}^d$ is the bounded parameter domain defined by the lower and upper limits in `ostIn.txt`, and $d$ is the number of parameters being calibrated.

From the login node, return to the `hydrolearn-hpc` directory you used in Section 1.5. For example, on the [`vhpc-hydrotools` virtual cluster](https://github.com/tristanmontoya/vhpc-hydrotools), enter the following command:

```bash
cd /workspace/hydrolearn-hpc
```

If you skipped Section 1.5 and are reusing an older virtual cluster workspace, follow the update instructions in [Section 1.5.3](../bow_at_banff_distributed_execution/EXAMPLE.md#153-running-the-serial-workflow) before continuing.

If you need to clone `hydrolearn-hpc` on another Slurm cluster, first change to a shared directory where your jobs can read and write files, then run the following commands:

```bash
git clone https://github.com/tristanmontoya/hydrolearn-hpc.git
cd hydrolearn-hpc
```

From the `hydrolearn-hpc` directory, enter the lumped calibration case directory:

```bash
cd bow_at_banff_lumped_calibration
```

Before editing anything, read the OSTRICH configuration and the three scripts that launch the calibration, evaluate a parameter set, and save the best result. Run the following commands one at a time:

```bash
cat ostIn.txt
cat scripts/run_ostrich.sh
cat scripts/run_trial.sh
cat scripts/save_best.sh
```

The file `ostIn.txt` defines the OSTRICH calibration workflow, which currently uses `ProgramType DDS`, meaning that the serial dynamically dimensioned search algorithm is used. The `ModelExecutable` line points to `scripts/run_trial.sh`, which runs the SUMMA model and writes the KGE′ value to `results/KGE.txt`. OSTRICH formulates optimization problems as minimization problems, so `ostIn.txt` defines the negative of KGE′ as the cost function and minimizes that value. This is equivalent to maximizing KGE′. The `PreserveBestModel` line points to `scripts/save_best.sh`, which copies the best trial parameter file and simulation output to the `output_archive/` directory.

The `scripts/run_ostrich.sh` shell script runs the entire workflow. The serial executable reads `ostIn.txt` and performs the calibration. On the virtual cluster, use the case-sensitive name `Ostrich` when preparing the batch script:

```bash
#!/usr/bin/env bash
set -euo pipefail

Ostrich
```

Your goal is to first run the unchanged serial calibration through Slurm, then modify the optimizer and launch the parallel calibration with Slurm and MPI. At this stage, focus on the structure of the serial workflow: OSTRICH chooses a candidate parameter set, `scripts/run_trial.sh` evaluates that candidate by running SUMMA and calculating KGE′, and OSTRICH uses the result to choose the next candidate.

Before changing the optimizer, run the serial workflow as a scheduled Slurm job. Do not run the calibration directly on the login or head node because even the serial calibration consumes shared resources for an extended period. Open `scripts/run_ostrich.sh` and modify it so that it remains a serial OSTRICH run, but is submitted through Slurm:

```bash
#!/usr/bin/env bash
#SBATCH --job-name=bow-lumped-calib
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=1
#SBATCH --time=01:00:00
#SBATCH --output=slurm-%x-%j.out
set -euo pipefail

Ostrich
```

The `#SBATCH` lines request one Slurm task for the serial calibration. Submit the serial calibration from the case directory:

```bash
sbatch scripts/run_ostrich.sh
```

Slurm will print a line such as `Submitted batch job 123456`. Then use `squeue` to monitor the job status:

```bash
squeue -u "$USER" --Format=JobID,Name,StateCompact:4,TimeUsed:8,NumTasks:8,NodeList
```

After the job finishes, use the same job ID to inspect the Slurm log and archived best model:

```bash
cat slurm-bow-lumped-calib-123456.out
cat output_archive/KGE.txt
ls output_archive
```

**Deliverable:** the *Serial Workflow* section of your memo must provide a high-level overview of the workflow and address the following questions:

- What would happen if we requested multiple Slurm tasks for the serial run, for example by setting `--ntasks=4`? Would the workflow run faster? Why or why not?
- What opportunities still exist for parallelism when the optimization algorithm itself is serial?
- What must change conceptually in the optimization method to allow parallelism across optimization iterations?

### Parallelization

OSTRICH includes a parallel version of the DDS algorithm, which evaluates multiple candidate parameter sets at the same time. The parallel DDS algorithm uses MPI to distribute the model evaluations across multiple worker ranks. Each worker rank runs a separate instance of the SUMMA model with a different candidate parameter set, and the results are sent back to the coordinator rank, which manages the optimization process. We will now modify the serial workflow to use the parallel DDS algorithm.

Figure 12 illustrates the asynchronous parallel DDS workflow used in this exercise. The coordinator dispatches candidate parameter sets to available workers, and each worker independently executes `scripts/run_trial.sh` to run the lumped SUMMA model and calculate KGE′. When a worker completes an evaluation, the coordinator incorporates the returned objective function value into the search and, if the evaluation budget is not exhausted, dispatches a new candidate to that worker without waiting for the other workers to finish their current evaluations:

![Illustration of a typical asynchronous parallel hydrologic model calibration workflow.](../figures/calibration_lumped_async.png)

**Figure 12.** Illustration of a typical asynchronous parallel hydrologic model calibration workflow.

To use the parallel DDS algorithm, you will first modify the OSTRICH input file `ostIn.txt`, which is initially set up to run the serial DDS algorithm. Three main changes are required to `ostIn.txt` to switch from serial to parallel DDS:

1.  Select the parallel DDS algorithm.
2.  Tell OSTRICH how to create worker directories.
3.  Replace the serial `BeginDDSAlg`/`EndDDSAlg` block that specifies the parameters with a `BeginParallelDDSAlg`/`EndParallelDDSAlg` block using the same parameters.

First, locate the line that selects the serial DDS algorithm:

```text
ProgramType  DDS
```

Replace it with the parallel DDS setting:

```text
ProgramType  ParallelDDS
```

This changes the OSTRICH optimizer without changing the model execution workflow. Next, after the `ModelExecutable ./scripts/run_trial.sh` line, add a `ModelSubdir` line that specifies the prefix for the worker directories:

```text
ModelSubdir ostrich_worker_
```

This tells OSTRICH to create separate working directories such as `ostrich_worker_0`, `ostrich_worker_1`, and so on, for each MPI rank to write to as model simulations run in parallel. After the `EndFilePairs` line, add a `BeginExtraDirs`/`EndExtraDirs` block that specifies the extra directories to copy into each worker directory:

```text
BeginExtraDirs
model
obs
ostrich
scripts
EndExtraDirs
```

Finally, locate the serial `BeginDDSAlg`/`EndDDSAlg` block:

```text
BeginDDSAlg
PerturbationValue 0.20
MaxIterations 40
UseInitialParamValues
EndDDSAlg
```

Replace it with the parallel `BeginParallelDDSAlg`/`EndParallelDDSAlg` block:

```text
BeginParallelDDSAlg
PerturbationValue 0.20
MaxIterations 40
UseInitialParamValues
EndParallelDDSAlg
```

`MaxIterations 40` sets the evaluation budget to 40. OSTRICH may perform additional model execution or output-preservation work after the search, so the total number of model invocations may be slightly greater than this value.

Before choosing the largest worker count, inspect the CPU resources that Slurm can allocate:

```bash
sinfo -N -o "%N %P %c %t"
```

The `-N` option prints one line per node. The `-o` option selects the output columns: `%N` is the node name, `%P` is the partition name, `%c` is the number of CPUs on the node, and `%t` is the node state.

Save the `sinfo` output for the Reproducibility Appendix. Use it to choose the largest MPI task count your allocation can support.

Replace the contents of `scripts/run_ostrich.sh` with the parallel batch script below.

The parallel DDS algorithm uses one coordinator MPI rank in addition to the model-evaluation worker ranks. Therefore, a run with $p$ workers needs $p + 1$ total MPI tasks. The script below is configured for the `vhpc-hydrotools` virtual cluster. It requests 8 total tasks (`--ntasks=8`) by default, which corresponds to seven model-evaluation workers plus one coordinator. In the scaling study that follows, you will override `--ntasks` when submitting each job. If you are using another Slurm cluster, adapt `--ntasks` and `--time` to fit your allocation and the largest worker count you plan to test:

```bash
#!/usr/bin/env bash
#SBATCH --job-name=bow-lumped-calib
#SBATCH --ntasks=8
#SBATCH --time=01:00:00
#SBATCH --output=slurm-%x-%j.out
set -euo pipefail

# Use the submission directory as the source case
case_dir="${SLURM_SUBMIT_DIR:-${PWD}}"

# Run each job in a separate copied case directory
run_dir="${case_dir}/scaling_archive_${SLURM_JOB_ID}"
mkdir -p "${run_dir}"
cp -R "${case_dir}/ostIn.txt" "${case_dir}/model" "${case_dir}/obs" \
    "${case_dir}/ostrich" "${case_dir}/scripts" "${run_dir}/"
cd "${run_dir}"

# Archive best models inside this job directory
export PARALLEL_CALIBRATION_ROOT="${PWD}"
export OUTPUT_ARCHIVE_DIR="${PWD}/output_archive"

# Run the parallel calibration with all allocated tasks
srun --ntasks="${SLURM_NTASKS}" OstrichMPI
```

**Deliverable:** the *Parallelization* section of your memo must address the following questions:

- Why does each worker directory need its own copy of `model`, `obs`, `ostrich`, and `scripts`?
- If `MaxIterations` is kept fixed at 40, we increase the number of MPI ranks, and the random seed is fixed, will the same parameter sets be evaluated in each run?

### Performance Evaluation

From the case directory, use your parallel calibration configuration to submit one job for each worker count. Set `--ntasks` to $p+1$ where $p$ is the number of model-evaluation workers. The command-line `--ntasks` value overrides the default in `scripts/run_ostrich.sh`.

With `--ntasks=2`, one MPI task coordinates the search and one worker evaluates parameter sets. The run may take longer than the serial calibration because of MPI startup and coordination overhead.

Each job writes to a separate directory. On the virtual cluster, jobs that run at the same time compete for your computer's resources, which can affect the measured runtimes.

The following commands request 2 through 8 total MPI tasks (1 through 7 model-evaluation workers). On the virtual cluster, run one line at a time and wait for the job to finish before submitting the next one:

```bash
sbatch --ntasks=2 scripts/run_ostrich.sh
sbatch --ntasks=3 scripts/run_ostrich.sh
sbatch --ntasks=4 scripts/run_ostrich.sh
sbatch --ntasks=5 scripts/run_ostrich.sh
sbatch --ntasks=6 scripts/run_ostrich.sh
sbatch --ntasks=7 scripts/run_ostrich.sh
sbatch --ntasks=8 scripts/run_ostrich.sh
```

On a larger Slurm cluster, you can extend the range if your allocation supports higher task counts. To submit the jobs together, use this loop in place of the individual commands above:

```bash
for ntasks in {2..8}; do
    sbatch --ntasks="${ntasks}" scripts/run_ostrich.sh
done
```

For each of these `sbatch` commands, Slurm will print a line such as `Submitted batch job 123456`, with a different job ID for each submitted job. Then use `squeue` to monitor the job status:

```bash
squeue -u "$USER" --Format=JobID,Name,StateCompact:4,TimeUsed:8,NumTasks:8,NodeList
```

After each job finishes, use the same job ID to inspect the Slurm log and archived best model:

```bash
cat slurm-bow-lumped-calib-123456.out
cat scaling_archive_123456/output_archive/KGE.txt
ls scaling_archive_123456/output_archive
```

To obtain the timing results, run `sacct` for each completed job, replacing `123456` with the corresponding job ID:

```bash
sacct -j 123456.0 --format=JobID,NTasks,Elapsed
```

In [Section 1.5](../bow_at_banff_distributed_execution/EXAMPLE.md), you timed the whole job for the same watershed simulation at every core count. Here, use the `.0` row to record the elapsed time of the `OstrichMPI` step for each job. The two-task run provides the one-worker baseline for calculating speedup.

Based on the Slurm accounting output and the per-job archives, create a table with these columns:

- Slurm job ID
- Total MPI tasks
- Number of model-evaluation workers (`NTasks - 1`)
- Best KGE′ value from `scaling_archive_<job_id>/output_archive/KGE.txt` for that job
- Wall-clock runtime (`Elapsed`)
- Speedup relative to the one-worker case
- Parallel efficiency

Use the following formulas to compute the speedup and parallel efficiency:

- Speedup relative to the one-worker case: $S_p(N) = T_1(N) / T_p(N)$
- Parallel efficiency with respect to model-evaluation workers: $E_p(N) = S_p(N) / p$

Following the notation introduced in Section 1.3.4, $N$ is the fixed evaluation budget of 40, $p$ is the number of model-evaluation workers, and $T_p(N)$ is the runtime with $p$ workers. The coordinator occupies one additional MPI task. To ensure that all runs in the scaling table use the same optimization algorithm, use the one-worker parallel DDS runtime, $T_1(N)$, as the baseline. Exclude the original serial DDS run from the table.

**Deliverable:** the *Performance Evaluation* section of your memo must report the Slurm job IDs, the scaling table, speedup values, and parallel efficiency values. It must also address the following questions:

- Did adding model-evaluation workers improve runtime?
- Was the speedup close to ideal?
- If the speedup was not ideal, what factors might have limited the parallel efficiency of this calibration workflow?
- Is there a point beyond which adding model-evaluation workers no longer meaningfully reduces runtime? If so, identify that point and suggest reasons for the observed performance plateau.

### Recommendation and Reflection

Use your scaling results and understanding of the workflow structure to recommend how the research group should run future calibrations.

**Deliverable:** the *Recommendation and Reflection* section of your memo must address the following questions:

- What is the practical value of parallelizing this calibration workflow, and how might the hydrologic modeling research group benefit from using this capability in their work?
- Why should the different worker counts be submitted as separate Slurm jobs rather than as a single job that runs multiple worker counts in sequence?
- Did the best KGE′ vary across worker counts in your runs? Explain how changing the number of workers can change which parameter sets the optimizer evaluates. What does this mean for your comparison of runtimes?
- For another calibration on the same system with the same evaluation budget, how many model-evaluation workers would you recommend? Compare two worker counts from your scaling table and explain whether the difference in elapsed time justifies requesting the additional cores.

### Reproducibility Appendix

At the end of your memo, include an appendix that contains the information needed to reproduce your results.

**Deliverable:** the *Reproducibility Appendix* section of your memo must include:

- The final `ostIn.txt` and `scripts/run_ostrich.sh`.
- The Slurm resource information from `sinfo -N -o "%N %P %c %t"` used to choose worker counts.

## 1.6.4 References

Clark, M. P., Nijssen, B., Lundquist, J. D., Kavetski, D., Rupp, D. E., Woods, R. A., Freer, J. E., Gutmann, E. D., Wood, A. W., Brekke, L. D., Arnold, J. R., Gochis, D. J., & Rasmussen, R. M. (2015). A unified approach for process-based hydrologic modeling: 1. Modeling concept. *Water Resources Research, 51*(4), 2498-2514. <https://doi.org/10.1002/2015WR017198>

Clark, M. P., Nijssen, B., Lundquist, J. D., Kavetski, D., Rupp, D. E., Woods, R. A., Freer, J. E., Gutmann, E. D., Wood, A. W., Gochis, D. J., Rasmussen, R. M., Tarboton, D. G., Mahat, V., Flerchinger, G. N., & Marks, D. G. (2015). A unified approach for process-based hydrologic modeling: 2. Model implementation and case studies. *Water Resources Research, 51*(4), 2515-2542. <https://doi.org/10.1002/2015WR017200>

Kling, H., Fuchs, M., & Paulin, M. (2012). Runoff conditions in the upper Danube basin under an ensemble of climate change scenarios. *Journal of Hydrology, 424-425*, 264-277. <https://doi.org/10.1016/j.jhydrol.2012.01.011>

Matott, L. S. (2017). *OSTRICH: An optimization software tool, documentation and user's guide, Version 17.12.19*. University at Buffalo Center for Computational Research. <https://www.eng.buffalo.edu/~lsmatott/Ostrich/OstrichMain.html>
