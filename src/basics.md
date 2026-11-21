# Running a job

This section demonstrates how to run a basic qq job by performing a simple Gromacs simulation on the robox cluster. This assumes that you have already successfully installed qq on the cluster.

## 1. Preparing an input directory

Start by creating a directory for the job on a shared storage (_you can also submit from a local storage on your computer but that is not recommended_). This directory should contain all necessary simulation input files — in this example, an `mdp`, `gro`, `cpt`, `ndx`,`top`, and `itp` files.

## 2. Preparing a run script

Next, prepare a run script that creates a `tpr` file from the input files using `gmx grompp`, and then runs the simulation with `gmx mdrun`. We’ll configure the simulation to use 8 OpenMP threads.

A complete example of a run script:

```bash
#!/usr/bin/env -S qq run

# activate the Gromacs module
module add gromacs/2024.3-cuda
# or metamodule add gromacs/2024.3-cuda, depending on
# whether you have activated the Infinity environment or not

# prepare a TPR file
gmx_mpi grompp -f md.mdp -c eq.gro -t eq.cpt -n index.ndx -p system.top -o md.tpr

# run the simulation using 8 OpenMP threads
gmx_mpi mdrun -deffnm md -ntomp 8 -v
```

> [!IMPORTANT]
> **All qq run scripts must start with the correct shebang line:**
>
> ```bash
> #!/usr/bin/env -S qq run
> ```

> [!TIP]
> You can use the [`qq shebang`](commands/qq_shebang.md) command to easily add the qq run shebang to your script.

Save this file as `run_job.sh` and make it executable:

```bash
chmod u+x run_job.sh
```

## 3. Submitting the job

Submit the job using [`qq submit`](commands/qq_submit.md):

```bash
qq submit run_job.sh -q cpu --ncpus 8 --walltime 1d
```

This submits `run_job.sh` to the `cpu` queue, requesting 8 CPU cores and a walltime of one day. All other parameters are determined by the queue or qq’s default settings.

> [!IMPORTANT]
> **On Karolina and LUMI**, you also have to specify the `--account` option, providing the ID of the project you are associated with.

The batch system then schedules the job for execution. Once a suitable compute node is available, the job runs through [`qq run`](commands/qq_run.md), a wrapper around bash that prepares the [working directory](resources/work_dir.md), copies files, executes the script, and performs cleanup. You can read more about how exactly this works in [this section](job_types/standard_job.md) of the manual.

## 4. Inspecting the job

After submission, you can inspect the job using [`qq info`](commands/qq_info.md), access its working directory on the compute node with [`qq go`](commands/qq_go.md), or terminate it using [`qq kill`](commands/qq_kill.md). For an overview of all qq commands, see [this section](commands/commands.md) of the manual.

## 5. Getting the results

Once the job finishes, the resulting Gromacs output files will be transferred from the working directory back to the original input directory. You can verify that everything completed successfully using [`qq info`](commands/qq_info.md).

If your job failed (crashed) or was killed, only the [qq runtime files](runtime_files.md) are [by default](transfer_modes.md) transferred to the input directory to ensure it remains in a consistent state. In these cases, the working directory on the compute node is preserved, allowing you to inspect the job files directly using [`qq go`](commands/qq_go.md) or to copy them back to the input directory using [`qq sync`](commands/qq_sync.md). On some systems, you may also want to explicitly delete the working directory afterward — to do this, use [`qq wipe`](commands/qq_wipe.md). If you want to try running the failed/killed job again with the same parameters, respawn it using [`qq respawn`](commands/qq_respawn.md).

## Basic rules of qq

qq makes a few assumptions about how you organize and manage your jobs. Following these rules keeps your jobs and directories in a consistent state.

1. **One job per directory.** Each qq job is identified by the [runtime files](runtime_files.md) in its input directory, so every job needs its own directory. qq refuses to submit a job from a directory that already contains runtime files of another job. Even an analysis of a finished simulation should get its own directory (see [Submitting the next job](job_types/standard_job.md#submitting-the-next-job)).

2. **Do not nest jobs.** Do not create a job directory inside the directory of another job. The entire input directory is copied to the working directory, so the nested job and all of its data would be copied along.

3. **Keep input directories small.** The whole input directory is copied to the compute node when the job starts and back when it finishes. Keep large data the job does not need elsewhere, or leave it out with the `--exclude` option of [`qq submit`](commands/qq_submit.md). Loop jobs keep their outputs in the [archive](job_types/loop_job.md#archive-directory), which is not copied. To avoid copying altogether, submit with `--work-dir input_dir` to run the job directly in its input directory (see [Working directory](resources/work_dir.md)). This can be much slower for I/O-heavy jobs.

4. **Do not modify the input directory of a running job.** When the job finishes, its files are copied back to the input directory and replace any files with the same names. Changes you make in the meantime may be overwritten.

5. **Leave the runtime files alone.** Do not edit, move, or delete the `.qqinfo`, `.qqout`, `.out`, and `.err` files of a job manually. To remove them, use [`qq clear`](commands/qq_clear.md), which never deletes the runtime files of active or successfully finished jobs.

---

## Run scripts

For more complex setups — particularly for running Gromacs simulations in loops — [qq provides several ready-to-use run scripts](run_scripts.md). These scripts are fully compatible with all qq-supported clusters, including Metacentrum-family clusters, Karolina, and LUMI.
