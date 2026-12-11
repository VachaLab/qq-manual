# Runtime files

qq uses four types of runtime files, each with one of the following extensions: `.qqinfo`, `.out`, `.err`, and `.qqout`.

All runtime files of a job are named after the job. By default, the job is named after the submitted script, so a job submitted from `run_script.sh` creates `run_script.qqinfo`, `run_script.out`, and so on. You can choose a different [job name](commands/qq_submit.md#job-name) when submitting the job.

> [!NOTE]
> Since qq v0.14, `.out` and `.err` files count as qq runtime files only if a `.qqinfo` or `.qqout` file with the same name (apart from the extension) exists in the same directory. Other `.out` and `.err` files are left alone by qq commands such as [qq clear](commands/qq_clear.md), because other programs use these extensions for their own output.

### qqinfo files

A `.qqinfo` file (also called a "qq info file") is created after submission by [`qq submit`](commands/qq_submit.md). It stores information used to track the job submitted from that directory. Each qq job requires its own info file for management and control.

> [!CAUTION]
> **Do NOT move, modify, or delete qq info files manually.**
>
> Always use qq commands such as [`qq kill`](commands/qq_kill.md) or [`qq clear`](commands/qq_clear.md) to manage them safely.  
> Moving, editing, or removing a qq info file while a job is running **will** cause the job to crash, and you may lose its data.

### out files

A `.out` file contains the **standard output** from the script executed as a qq job. This file is created when the job starts running in the working directory and is copied to the input directory once the job is completed.

### err files

A `.err` file contains the **standard error output** from the script executed as a qq job. Like the `.out` file, it is created when the job starts running in the working directory and is copied to the input directory once the job is completed.

### qqout files

A `.qqout` file contains the output from the [`qq run`](commands/qq_run.md) execution environment. It includes technical information about the job's progress and internal qq operations. If your batch system is PBS, this file is only placed into the input directory after the job is completed. If your batch system is Slurm, this file is available after the job starts running.
