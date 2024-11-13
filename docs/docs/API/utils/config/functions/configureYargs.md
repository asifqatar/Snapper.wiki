**Snapper Project** • **Docs**

***

# Function: configureYargs()

> **configureYargs**(): `CliOptions`

Configures command-line arguments using yargs.

This function sets up the command-line argument parsing using the `yargs`
library. It defines the following options:

- `path`: The path to the project directory. This is a required option.
- `detectors`: An array of detector names to run. This is an optional option.
- `verbose`: A flag to enable verbose logging. This is an optional option.
- `output`: The path to the output file. This is an optional option.
- `logFile`: The path to the log file. This is an optional option.

The function also includes error handling to display a helpful error message
if the provided arguments are invalid, and then exits the process.

## Returns

`CliOptions`

- The parsed command-line arguments.

## Defined in

[utils/config.ts:31](https://github.com/asifqatar/Snapper/blob/c55f03937dabd84a6d52df96347c4326fcb01109/utils/config.ts#L31)
