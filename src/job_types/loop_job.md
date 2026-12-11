# Loop jobs

Loop jobs are jobs that automatically submit their continuation at the end of execution while tracking the current cycle and archiving output files. This section describes how they differ from standard jobs. Please read the section about [standard jobs](standard_job.md) first — otherwise, this may be difficult to follow.

To turn a job into a loop job, you must set two [`qq submit`](../commands/qq_submit.md) options:

- `job-type` to `loop`, and
- `loop-end` to specify the last [cycle](#loop-job-cycles) of the loop job.

> [!TIP]
> Do loop jobs seem unnecessarily complex for your use-case? Do you just want a job that submits its own continuation without worrying about archival and cycle tracking? Take a look at [continuous jobs](continuous_job.md)—they might be what you need.

## Loop job cycles

Each loop job consists of multiple cycles. Every cycle is a separate job from the batch system's perspective. Before a cycle finishes, it submits the next one and then ends. The next cycle continues where the previous one left off.

You can control the starting cycle using the `loop-start` submission option (defaults to 1). To set the final cycle, use the `loop-end` option. The cycle specified as `loop-end` will be the last one executed.

Each cycle has the cycle number appended to the [job name](../commands/qq_submit.md#job-name). A loop job submitted from `run_script.sh` runs as `run_script+0001.sh`, `run_script+0002.sh`, and so on, while a loop job submitted with `--name equil` runs as `equil+0001`, `equil+0002`, and so on. The runtime files of each cycle are named accordingly. The job name does not affect the names of archived files, which are set by the `archive-format` option described below.

## Archive directory

Each loop job creates an archive directory inside the input directory. This directory is **not** copied to the job's working directory, so it can safely hold large amounts of data. In loop jobs, the archive serves two main purposes:

- to identify and initialize the current cycle of the loop job,
- to store data from previous cycles without copying them to the working directory.

You can control the archive directory's name using the `archive` submission option (default: `storage`).

Archived files should follow a specific filename format that includes the job cycle number they belong to. You can define this format using the `archive-format` submission option (default: `job%04d`). The format is a [printf format string](https://en.wikipedia.org/wiki/Printf#Format_specifier) in which `%04d` is replaced by the cycle number — for example, `job0001` for cycle 1, `job0002` for cycle 2, `job0143` for cycle 143 and so on. Other kinds of formats are deprecated and will not be supported in qq v0.15.

## Working with the archive

You typically should not transfer files from and to the archive directly inside your submitted script. If you follow the proper naming etiquette, the [`qq run`](../commands/qq_run.md) environment will handle all archiving operations for you.

At the start of each cycle, after copying files from the input directory to the working directory, `qq run` checks the archive and automatically copies all files associated with the **current cycle** into the working directory. For example, if the current cycle number is 8 and `archive-format` is `job%04d`, any file in the archive containing `job0008` in its name will be automatically copied to the working directory. These files can then be used to initialize the next cycle of the job.

After the submitted script finishes successfully, qq moves **all** files matching the `archive-format` (for any cycle) to the archive directory. For example, if the 8th cycle produces the files `job0008.txt`, `job0008.dat`, and `job0009.init`, and the archive format is `job%04d`, all three files will be moved to the archive. Only after these files are archived are the remaining files in the working directory moved to the input directory. This ensures that archived files don't clutter the input directory or get copied to the next cycle's working directory.

In summary, unlike with Infinity, you do not need to explicitly fetch files from and to the archive, you just need to name them accordingly and qq will archive them automatically.

> [!TIP]
> Since v0.13, qq provides the [environment variables](../env_vars.md) `QQ_ARCHIVE_CURRENT` and `QQ_ARCHIVE_NEXT`, which contain the `archive-format` pattern expanded for the current and the next cycle. With `archive-format` set to `job%04d` and the current cycle being 8, `QQ_ARCHIVE_CURRENT` is `job0008` and `QQ_ARCHIVE_NEXT` is `job0009`. Use these variables to name your files intended for archival. These variables are only set if `archive-format` is a printf pattern.

If the script fails or the job is killed, no archival is performed. As with standard jobs, all files remain in the working directory and only [qq runtime files](../runtime_files.md) are copied to the input directory. Note that this behavior can be changed by providing a non-default [archival mode](../transfer_modes.md#archive-modes).

> [!IMPORTANT]
> Be aware that if your input directory contains a file whose name matches the archive format, it **will** be copied to the storage and either just sit there uselessly or potentially overwrite something important. Make sure that files you do **not** want placed into the archive are named differently than the files for archival.

## Resubmitting

After the current cycle finishes the execution of the submitted script, archives the relevant files, and copies the other files to the input directory, qq resubmits the job. This means that the next cycle is submitted from the original input directory. By default, the resubmission occurs from either the original input machine or the current main execution node, depending on the batch system. You can [customize this behavior](../resubmit_hosts.md) using the `--resubmit-from` option of [`qq submit`](../commands/qq_submit.md).

The new job (the next cycle) waits for the previous one to finish completely before starting. When it begins, even before creating its working directory, qq archives runtime files from the previous cycle, renaming them according to the specified `archive-format`.

If the current cycle of the loop job corresponds to `loop-end`, no resubmission is performed.

## Extending a loop job

Sometimes, after a job completes _N_ cycles, you may realize you need _M_ more. To extend the job, simply submit it again from the same input directory with `loop-end` set to _N + M_, either on the command line or in the submission script.

The extended job must have the same [name](../commands/qq_submit.md#job-name) as the previous cycles, otherwise `qq submit` refuses to submit it. If you submitted the job with `--name`, you have to use the same `--name` again. Setting the name with the `# qq name` directive in the script avoids this problem, since the name is then the same in every submission.

> [!TIP]
> You do not need to [delete any runtime files](standard_job.md#submitting-the-next-job) from the previous cycle — and you probably shouldn't. `qq submit` can detect that you are extending an existing loop job and will handle the continuation correctly. This has the added benefit that the runtime files from the Nth cycle will be properly archived.

## Forcing qq not to resubmit

You can manually force qq **not** to submit the next cycle of a loop job, even if the current cycle number has not yet reached `loop-end`, by returning the value of the environment variable `QQ_NO_RESUBMIT` from within the script:

```bash
#!/usr/bin/env -S qq run

# qq job-type loop
# qq loop-end 100
# qq archive storage
# qq archive-format md%04d

...

# if a specific condition is met, do not resubmit but finish successfully
if [ -n "${SOME_CONDITION}" ]; then
    exit "${QQ_NO_RESUBMIT}"
fi

exit 0
```

If qq detects this exit code, it will not submit the next cycle of the loop job. The current cycle will still be marked as successfully finished (exit code 0).

## Data flow in a loop job cycle

The following diagram shows how files are transferred between the input directory, the working directory, and the archive in loop jobs.

![Data flow in a loop job cycle](../img/qq_loop_job_lifecycle.png)

---

> [!TIP]
> Still confused about how to actually _write_ a loop job script? Check out the [Writing loop job scripts tutorial](../loop_jobs_tutorial.md).
