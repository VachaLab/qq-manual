# qq wipe

The `qq wipe` command is used to delete working directories of qq jobs. It has no direct equivalent in Infinity.

> [!TIP]
> It can be tricky to remember the difference between `qq wipe` and [`qq clear`](qq_clear.md). This might be useful: **W**ipe affects the **W**orking directory.

### Description

Deletes the working directories of the specified qq jobs, or of all qq jobs in the specified directories.

```bash
qq wipe [OPTIONS] JOB_ID...
```

**JOB_ID** — One or more IDs of jobs whose working directories should be deleted. Optional.

If no `JOB_ID` and no directory are specified, `qq wipe` searches for qq jobs in the current directory.

By default, `qq wipe` prompts for confirmation before deleting the working directory for each job.

Without the `--force` flag, it will only attempt to delete working directories of jobs that have failed or been killed. When the `--force` flag is used, `qq wipe` attempts to wipe the working directory of any job regardless of its state, including jobs that are queued, running or successfully finished. You should be very careful when using this option as it may delete useful data or cause your job to crash!

> [!NOTE]
> If the working directory matches the input directory, `qq wipe` will never delete it, even if you use the `--force` flag, to protect you from accidentally removing your data.

#### Options

- `-d`, `--dir` — One or more directories to search for qq jobs in. Supports globs.

- `-r`, `--recursive` — Also search all subdirectories of the given directories (or of the current directory), except those inside a qq job's directory. See [Searching subdirectories](../job_collections.md#searching-subdirectories).

- `-y`, `--yes` — Delete the working directory without confirmation.

- `--force` — Delete the working directory of the job forcibly, ignoring its current state and without confirmation.

### Examples

```bash
qq wipe 123456
```

Deletes the working directory of the job with ID `123456` located on the default batch server. If the job is located on a [different batch server](../servers.md#qq-info-qq-go-qq-kill-qq-sync-qq-wipe-qq-respawn), you need to use the full ID including the server address.

Upon running the command, you will be prompted to confirm the termination by pressing `y`. This command only works if the specified job is a qq job with a valid and accessible info file, and the batch server must be reachable from the current machine.

***

```bash
qq wipe 123456 144844 156432
```

Deletes the working directories of the jobs `123456`, `144844` and `156432`. You will be asked to confirm each deletion individually.

***

```bash
qq wipe
```

Deletes the working directories of all suitable qq jobs whose info files are present in the current directory. You will be asked to confirm each deletion individually.

***

```bash
qq wipe 123456 -y
```

Deletes the working directory of the job with ID `123456` without asking for confirmation (assumes 'yes').

***

```bash
qq wipe 123456 --force
```

Forcefully deletes the working directory of the job with ID `123456`. This deletes the working directory no matter the state of the job. **This is dangerous — only use the `--force` flag if you are absolutely sure you know what you are doing!**

****

```bash
qq wipe -d /path/to/dir
```

Deletes working directories of all suitable qq jobs whose info files are present in direcotry `/path/to/dir`. Asks for confirmation before deleting each working directory.

***

```bash
qq wipe -d /path/to/job* -y
```

Deletes working directories of all suitable qq jobs located in directories matching the glob pattern `/path/to/job*` (e.g., `/path/to/job1`, `/path/to/job2`, `/path/to/job3`) without asking for confirmation (assumes 'yes').
