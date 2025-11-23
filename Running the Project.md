Here, we'll discuss how to setup and run the project on your local machine.

# Prerequisites
This project requires that you have installed Julia version 1.12 or higher. It probably works with earlier versions, but I haven't tested them, and you're likely to run into dependency conflicts. If you really want to try running on an earlier version, you can delete the erroring `compat` lines in `Project.toml`.

Additionally, in order to use the provided `Makefile`, you will need to have GNU Make installed on your system. If you don't have it, you can still run the Julia commands manually, but using the `Makefile` is more convenient, so I recommend installing it.

# Setting Up Your Environment
After cloning the repository, run `make setup` in the project directory. This will create a new Julia environment and install all necessary dependencies.

# Configuring the Simulation
When manually running the project, it reads simulation parameters from `SimulationConfig.toml`. By default, this file contains a sample configuration that is likely whatever someone was testing most recently.

> [!NOTE]
> Developers, please avoid committing changes to just `SimulationConfig.toml` to avoid cluttering up the commit history. At the same time, I'm not going to add it to `.gitignore`, since having a sample config file in the repository is useful. Feel free to commit changes to it as part of changes to other parts of the repo.
In general, the config file is divided into the following sections:

## `params` (Simulation Parameters)
This section contains the parameters that define the Hubbard model and simulation setup. The names should be self-explanatory, but for completeness:
| Parameter | Description |
|-----------|-------------|
| `num_colors` | Number of colors (or spin states) to include in the model. |
| `t` | The strength of the hopping term. |
| `U` | The interaction strength. |
| `u_test` | The chemical potential used when computing the ED of the system. Ultimately, this value should cancel-out in the final results, but if you want to change it (e.g., to test numerical stability), you can do so here. |


> [!NOTE]
> The names used in this section correspond to the variable names used in the code. Whenever you see one of the above names used, it is (almost certainly) referring to the value specified in this section of the config file.

## `plot` (Plotting Parameters)
This section contains parameters that control which results are computed and plotted.
| Parameter | Description |
|-----------|-------------|
| `width` | The width of the generated plots (in pixels). |
| `height` | The height of the generated plots (in pixels). |
| `T_min` | The minimum temperature to compute and plot. |
| `T_max` | The maximum temperature to compute and plot. |
| `T_step` | The step size between consecutive temperatures. |
| `u_min` | The minimum chemical potential to compute and plot. |
| `u_max` | The maximum chemical potential to compute and plot. |
| `u_step` | The step size between consecutive chemical potentials. |
| `T_fixed_plots` | A list of fixed temperatures at which to generate plots of observables as functions of chemical potential. |
| `u_fixed_plots` | A list of fixed chemical potentials at which to generate plots of observables as functions of temperature. |
| `overlay_data` | A path to a directory containing CSV files to overlay on the generated plots. (See [TODO]) |
| `observables` | A three-dimensional array specifying which observables to generate plots for. (See [TODO]) Note that regardless of this value, all computed values (for all observables) will be exported to CSV files. (See [TODO]) |

> [!IMPORTANT]
> Throughout the codebase, (including here), temperature refers to the physical temperature in Kelvin multiplied by the Boltzmann constant ($ k_B $). This avoids the need to constantly carry around factors of $ k_B $ everywhere.

> [!CAUTION]
> This page is under construction. I'm committing my changes now, but I still need to finish writing this section. What follows is some notes for myself on what to include:
> graph section
> explination of run vs debug
> explination of the output format
> Fill out the todos from above.
