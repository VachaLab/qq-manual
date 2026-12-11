# Writing your own qq scripts

> [!TIP]
> Looking for how to run Python scripts as qq jobs instead? See [this section of the manual](interpreters.md).

qq is built on top of `qq_lib`, a Python library that exposes core qq functionality programmatically. You can use it to write your own scripts that do what the qq commands alone cannot, such as submitting many related jobs at once or waiting until a set of jobs has completed. The [official qq scripts](qq_scripts.md) are written in the same way.

## Getting qq_lib

The recommended way to use `qq_lib` is with the [uv package manager](https://docs.astral.sh/uv/getting-started/installation/). The simplest option is a single-file script that lists `qq_lib` in its header. uv then installs `qq_lib` automatically when you run the script, so you only need to make the script executable (`chmod u+x SCRIPT`) and run it (`./SCRIPT`). Start every script with this header:

```python
#!/usr/bin/env -S uv run --script
# /// script
# requires-python = ">=3.15"
# dependencies = ["qq"]
#
# [tool.uv.sources]
# qq = { git = "https://github.com/VachaLab/qq.git", tag = "v0.15.1" }
# ///
```

Use the tag of the qq version you have installed, which you can find out with `qq --version`. qq itself still has to be installed on the cluster, since your jobs are run by it.

If your script is part of a larger project, add `qq_lib` to the project instead:

```bash
uv add git+https://github.com/VachaLab/qq.git --tag v0.15.1
```

> [!NOTE]
> Be aware that `qq_lib` requires Python 3.15 or higher.

## Example: showing the states of jobs

This script prints the state of the newest qq job in each directory you give it. A directory may contain several qq jobs (for example, a loop job between two cycles), so the script uses the newest one.

```python
"""Print the state of the newest qq job in each of the given directories."""

import sys
from pathlib import Path

from qq_lib.core.common import get_info_files
from qq_lib.info import Informer

for directory in map(Path, sys.argv[1:]):
    info_files = get_info_files(directory)
    if not info_files:
        print(f"{directory}: no qq job")
        continue

    # the files are sorted by age, so the last one belongs to the newest job
    informer = Informer.from_file(info_files[-1])
    print(f"{directory}: {informer.get_real_state()}")
```

```bash
$ ./job-states T*
T300: running
T310: running
T320: queued
T330: queued
```

## Example: submitting a series of jobs

This script submits the same job at four temperatures. For each temperature, it creates a directory, copies the script `job.sh` from the current directory into it, writes the temperature into the file `temperature.txt`, which `job.sh` reads, and submits the job. (This is of course a very simplified example.) The options of the submission have the same names as the options of [`qq submit`](commands/qq_submit.md), and the options written in `job.sh` are used as well.

```python
"""Submit the script job.sh once for each temperature, each job in its own directory."""

import shutil
from pathlib import Path

from qq_lib.submit import SubmitterFactory

for temperature in [300, 310, 320, 330]:
    directory = Path(f"T{temperature}")
    directory.mkdir()
    shutil.copy("job.sh", directory)
    (directory / "temperature.txt").write_text(f"{temperature}\n")

    # options are named like the options of qq submit
    script = (directory / "job.sh")
    submitter = SubmitterFactory(script, name=f"T{temperature}")
    job_id = submitter.make_submitter().submit()
    print(f"{directory}: submitted job {job_id}")
```

## Example: waiting for jobs to complete

This script checks the newest job in each directory you give it once a minute and returns when all of them have completed. It then prints their states and exits with an error if any of the jobs did not finish successfully. You can use it to run an analysis only after all your jobs have finished, for example `./wait-for T* && ./analyze.sh`.

```python
"""
Wait until the newest qq jobs in the given directories have completed.
Exit with 1 if any of the jobs did not finish successfully.
"""

import sys
import time
from pathlib import Path

from qq_lib.core.common import get_info_files
from qq_lib.info import Informer
from qq_lib.properties.states import RealState

COMPLETED = {RealState.FINISHED, RealState.FAILED, RealState.KILLED}

directories = [Path(d) for d in sys.argv[1:]]
while True:
    states = {
        d: Informer.from_file(get_info_files(d)[-1]).get_real_state()
        for d in directories
    }

    if all(state in COMPLETED for state in states.values()):
        break

    time.sleep(60)

for directory, state in states.items():
    print(f"{directory}: {state}")

sys.exit(0 if all(s == RealState.FINISHED for s in states.values()) else 1)
```

## Going further

See the [Python API documentation](https://qq.readthedocs.io/en/stable/qq_lib.html) for details on available modules, classes, and functions. The [source code of the official qq scripts](https://github.com/VachaLab/qq/tree/main/src/qq_scripts) shows more complex uses of `qq_lib`.
