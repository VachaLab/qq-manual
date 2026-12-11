# Official qq scripts

The qq scripts are small tools built on top of qq that extend what it can do, but are not part of core qq. To use them, install qq with the `--include-scripts` option as described in [Installing the qq scripts](installation/scripts.md), and then run each script under its own name. Every script describes its options when run with `--help`. The source code of the scripts is in the [qq repository](https://github.com/VachaLab/qq/tree/main/src/qq_scripts).

> [!NOTE]
> The official qq scripts serve several purposes. One purpose is testing new features before they are added to qq itself. Some of the scripts may therefore eventually become part of core qq in some form or other, as happened with [job collections](job_collections.md). Another purpose is extending qq for specific applications, such as `gmx-eta` for Gromacs. These scripts will never become part of core qq, since qq aims to be as general as possible and not tied to any particular software. A third purpose is showing how to use `qq_lib` in your own Python scripts, which is described in some detail in [Writing your own qq scripts](scripting.md).

> [!CAUTION]
> The qq scripts are experimental and not part of core qq. They are largely untested and their functionality can change at any time without any warning or notice.

## gmx-eta

`gmx-eta` estimates the remaining runtime of a Gromacs simulation. Run it in a directory containing a qq job, supply job ID(s), or use the `--all` flag to show the estimate for all your jobs.

```bash
$ gmx-eta 12345
[12345] gromacs_job: Simulation will finish in 06:41:07.
```

> [!IMPORTANT]
> `gmx-eta` requires that your Gromacs `mdrun` command is executed with the `-v` flag.

## loop-eta

`loop-eta` estimates when a qq loop job will finish. Run it in a directory containing a loop job, or supply one or more directories.

For each job, `loop-eta` shows the current cycle, the median queue wait and run time per cycle, the remaining time, and the estimated completion time. The estimate assumes that each remaining cycle waits and runs for the median time. Cycles that ran much longer than the median are listed separately, together with the node they ran on.

> [!IMPORTANT]
> `loop-eta` can only estimate the completion time after at least one cycle of the loop job has finished successfully.
>
> `loop-eta` is not usable if your script can end the loop job early using [`QQ_NO_RESUBMIT`](job_types/loop_job.md#forcing-qq-not-to-resubmit). The estimate assumes that the job runs through all cycles up to the last one.

## resource-usage

`resource-usage` calculates the computational resources used by a collection of qq jobs and writes them into a CSV file (`resources.csv` by default). Run it in a directory containing qq jobs, or supply one or more directories.

The CSV file contains one row per directory and a final row with the totals. For each directory, it lists the number of jobs, the total run time, and the CPU-hours, GPU-hours, and node-hours used. For loop jobs, all cycles stored in the archive are included.

> [!IMPORTANT]
> `resource-usage` only counts jobs that have completed. Queued and running jobs are ignored. Failed attempts of respawned jobs are not counted, since respawning removes their records. For continuous jobs, only the last cycle is counted. The time spent copying input files to the working directory is not included, so the numbers are slightly lower than those reported by the batch system.

## low-cpu-check

`low-cpu-check` reports your running qq jobs with low CPU utilization (below 50 % by default). It is meant to be run periodically as a cron job. It prints nothing unless it finds such a job, so cron only sends you an e-mail when something needs your attention.

A job is only checked after it has been running for a grace period (20 minutes by default), since CPU utilization takes some time to rise after a job starts. Each job is reported at most once every 6 hours by default. The times of the last reports are stored in `~/.local/state/qq/low_cpu_check.json`.

> [!IMPORTANT]
> `low-cpu-check` only works on PBS, because Slurm does not report CPU utilization.

### Setting up the cron job

Open your crontab using `crontab -e` and add the following lines, replacing `/home/<your-username>` with the path to your home directory:

```bash
SHELL=/bin/bash
BASH_ENV=/home/<your-username>/.bashrc

0 * * * * resurrect_kerberos && low-cpu-check -s meta
```

This runs the check at the start of every hour for jobs on the Metacentrum Grid. Use `-s` several times to check jobs on more servers (e.g., `-s robox -s sokar -s meta`).

Cron runs commands with a minimal environment that usually does not include qq, the qq scripts, or the batch system commands. Setting `SHELL` and `BASH_ENV` makes cron load your `.bashrc` before running the command.

Querying the batch system on Metacentrum-family clusters requires a valid Kerberos ticket, which cron jobs do not have. To get one, install [Keep Kerberos Alive](https://github.com/VachaLab/keep_kerberos_alive) and call `resurrect_kerberos` before the script, as in the example above. The installer adds `resurrect_kerberos` to your `.bashrc`, so it is available once cron loads the file.

If your `.bashrc` exits early for non-interactive shells (for example with `[[ $- != *i* ]] && return`), make sure that your `PATH` is set and Keep Kerberos Alive is loaded before that line. The block added by the qq installer is placed at the top of `.bashrc`, so it is loaded before such a line.
