# Installing the qq scripts

The [qq scripts](../qq_scripts.md) are small tools built on top of qq that are not part of core qq. They are included in every qq installation, but they are not available as commands unless you ask for them. To make them available, add the `--include-scripts` option to the installation command. For example, on Robox, run:

```bash
curl -fsSL https://github.com/VachaLab/qq/releases/latest/download/qq-robox-install.sh | bash -s -- --include-scripts
```

The option works the same way with the installers for all clusters, including the [manual installer](manual.md#installing-a-pre-built-version), and it can be combined with the `--zsh` and `--fish` options. When updating qq, use the option again, otherwise the scripts will no longer be available.

To learn what the individual scripts do and how to use them, see [Official qq scripts](../qq_scripts.md).

> [!CAUTION]
> The qq scripts are experimental and not part of core qq. They are largely untested and their functionality can change at any time without any warning or notice.
