In order to make it possible to easily generate many different views of the merged datasets, we've developed a custom plotting application. This app takes a generalized configuration in the TOML format which specifies what data to plot and how to style it. By passing this file along with references to all of the relevant results, you can easily generate whatever niche plots suit your needs.

![xkcd #2023 "Y-Axis"](https://imgs.xkcd.com/comics/y_axis.png "We've also developed the semi-semi-log scale, where the Y-axis for the left half of the graph is a log scale but on the right half it isn't.")

<sub>Image Source: [xkcd #2023](https://xkcd.com/2023/) by Randall Munroe [CC-BY-NC 2.5](https://xkcd.com/license.html)</sub>

# Running the Plotter
After you have [setup your environment](Running-the-Project#Setting-Up-Your-Environment), the plotting app can be invoked by running the command `julia --project=. src/Plotter.jl <path to plotting configuration file> <data directories...>` from the base of the repo. The data directories should be folders containing the results of one or more `merge` runs from the main script. Each dataset must have been generated with the same `num_colors` and `t` parameters.

# Specifying the Plotting Configuration
The plot configuration is set by a TOML configuration file. Each top-level section (beginning with `[<key>]`) denotes an individual plot or a collection of plots with similar settings (hereafter referred to as a "figure"). The value of `<key>` is only used as a user-defined identifier for the figure and does not affect the resulting plot(s). It is free to take any value allowed by TOML with the exception of the reserved name `defaults`.

## The `defaults` Section
In order to make it easier to generate several figures with similar parameters, the special section `defaults` is able to serve as a base for more-complex configurations. Any settings defined in `defaults` will be applied to all other figures defined in the config file. E.x.
```toml
[EXAMPLE]
```

If a figure defines a setting with the same name, the figure-specific setting will take effect, making it possible to override the global settings for just a specific figure. The exception is settings which take on dictionary-like data. In this case, the dictionaries are recursively merged in the manner described. This makes it possible to augment such structures like so:
```toml
[TODO: WRITE AN EXAMPLE]
```

## Figure Parameters
Each figure takes the following general parameters
| Name | Type | Default Value | Description |
| ---- | ---- | ------------- | ----------- |
| `title` | [Formatted String](#formatted-strings) | *Required* | Specifies the title to display on the figure. |
| `filename` | [Formatted String](#formatted-strings) | *Required* | Sets the filename to use for the figure. |
| `observables.ids` | Array of Strings | `[]` | Selects the ids of observables to generate plots for. These should match the names as they appear in the generated output files. (e.g. `C_spin` for `C_spin_NLCE_Order_2.csv`) |
| `observables.names` | Dictionary (String -> String) | `{}` | A map of observable ids to display names. If an observable does not have an entry defined in this dictionary, its id will be used as its name. |
| `[T/u/U]_range` | [Axis Range](#axis-ranges) | `[]` | If specified, generates plots with the specified value on the x-axis, clipped to within the given range. |
| `fixed_[T/u]` | [Fixed Range](#fixed-value-ranges) | `[]` | Specifies the fixed value(s) at which to generate plots. |
| `fixed_U` | [Fixed Range](#fixed-value-ranges) | *Inferred from input data* | Specifies the fixed value(s) of U at which to generate plots. |
| `overlay` | [Overlay](#overlaying-data) | *No overlay* | Allows overlaying multiple plots with various selections for one fixed value. If specified, the corresponding `fixed_X` term is not necessary. |
| `atol`/`rtol` | Number | `1e-3`/`0.05` | The absolute/relative tolerance within which plots will be considered converged. (See [Convergence Testing](#convergence-testing)) |
| `name_num_round_digits` | Integer | `3` | The number of digits (after the decimal) to round numbers to in [formatted strings](#formatted-strings). |
| `prefixes` | Dictionary | `{}` | See [Specifying Prefixes](#specifying-prefixes) |
| `color_palette` | String | `coolwarm` | The name of a color scheme from `ColorSchemes.jl` to use for determining overlay-plot colors. This should be used instead of `plot_params.color_palette` |
| `plot_params` | Dictionary | `{}` | Additional parameters to pass to `Plots.jl` when initializing a new figure. |
| `series_params` | Dictionary | `{}` | Additional parameters to pass to `Plots.jl` when plotting each data-series. |

### Formatted Strings
When naming plots, it is often desirable to change the names to reflect the data expressed in the plot. This is especially crucial for `filename`s as if two plots share the same name, one of them will be overwritten. Thus, in order to prevent having to write a new configuration for each name, the `title` and `filename` parameters accept a formatted string. A table of recognized format codes is below:
| Code | Value |
| ---- | ----- |
| `%%` | The literal `"%"` |
| `%oi` | Id of the observable being plotted |
| `%on` | Name of the observable being plotted |
| `%xn` | The variable along the x axis |
| `%log` | "logarithmic" if the x axis is on a log scale; "linear" otherwise |
| `%xmin` | The minimum allowed value for the domain (before convergence testing) |
| `%xmax` | The max-cut value of the x range (before convergence testing) |
| `%f1n` | The variable being used as the first fixed value |
| `%f1v` | The value of the first fixed value |
| `%f2n` | The variable being used as the second fixed value or overlay |
| `%f2v` | The value of the second fixed value or "overlay" if a plot with overlaid values is being generated |
| `%t` | The value of the hopping parameter |
| `%ut` | The value of the test μ used to generate the dataset. *WARNING:* Unlike the other values, the plotter does not check that this value is consistent across all of the input datasets. Use at your own risk. |
| `%nc` | The number of particle colors considered in the simulation |
| `%[T/u/U]` | The value of the given parameter. If the parameter is being used as the x-axis, a string representation of the range will be used. |

In the current implementation, unrecognized escape codes *should* be ignored, but I wouldn't rely on that behavior.

### Axis Ranges
To specify the domain over which data should be plotted, the plotter takes an array of the form `[<min value>, <max value>[, "log"]]`. All values between `<min-value>` and `<max-value>` that pass [convergence testing](#convergence-testing) will be included in the final plot. If a third element is included and matches the string `"log"`, the plot will be generated with a logarithmic x-axis. Otherwise, the axis will be linear.

### Fixed-Value Ranges
Fixed values are also specified as an array, however, rather than being interpreted as a range, they are (by default) interpreted as a list of values. That is `[1, 2]` is parsed as *only* the values `1` and `2`, whereas as an axis, it would be parsed as *all values between* `1` and `2`. If a range is desired, it can be enabled with the syntax `["range", <min>, <step>, <max>]`. **THIS IS A DIFFERENT ORDER THAN PYTHON!** This will create a range containing all values between `<min>` and `<max>` with step-size `<step>`. The semantics are the same as Julia's `<min>:<step>:<max>` syntax.

### Overlaying Data
Overlays allow you to put multiple possible options for a fixed value on the same plot. They take the same form as Fixed-Value Ranges except with an extra leading parameter that specifies which variable should be overlaid. Accepted values are `"T"`, `"u"`, and `"U"`. Thus, an overlay specification may look like `overlay = ["u", 2, 3.5]` or `overlay = ["U", "range", 1, 1, 10]`. The former overlays two plots against each other: One with `μ = 2` and one with `μ = 3.5`. The latter overlays ten plots showcasing values of `U=1` to `U=10` in size `1` increments.

## Specifying Prefixes
The `prefixes` parameter allows you to specify one or more resummation methods to include in the plot. The term "prefix" comes from the fact that the name of the resummation method is prefixed to the order in the filename (e.g. `NLCE` for `C_spin_NLCE_Order_2.csv`).

The value of `prefixes` should be a dictionary mapping prefix names to their settings. At the moment, the only recognized setting is `orders`, which specifies which orders of the given resummation method to include in the plot. This should be an array of integers. (e.g. `prefixes.NLCE.orders = [1, 2, 3]`) The choice to make each prefix a dictionary was made for readability and to allow for future expansion.

All specified prefixes and orders will be shown in the same (every) plot.

## Which figures will be generated?
The plotter generates figures using a matrix method. That is, the plotter will generate every figure which can be generated from the provided information. This means that for every observable, the plotter will attempt to generate a plot for every `X_range` axis specified.

For a plot to generated along a given axis, fixed values must be provided for the other two axes. To determine these, the plotter first checks the `overlay` value. If specified, the second fixed value takes the values specified by the overlay. If the overlay is the along the same variable as the axis, the plot is skipped.

The first fixed value will then take on the values from the `fixed_Y` range. If the relevant `fixed_Y` range is undefined or empty, the plot is skipped. If no overlay is specified, the second fixed value is also decided by this process. (Ignore the fact that the "second" fixed value is the one decided first. To my brain, it makes more sense in the code that the "first" value is always fixed and the second has conditional behavior, even if that makes the names a-bit confusing.)

Now, you may have noticed that I specified that each fixed "value" (singular) is assigned from a range (multiple). This is because once the relevant values have been determined, a plot is generated for every possible observable_id-axis-fixed_value_1-fixed_value_2 configuration. This makes it trivial to view the data over a wide number of configurations.

## Convergence Testing
When plotting with respect to T, the plotter only plots values that it determines are converged. This behavior is controlled by the `atol` and `rtol` value. Firstly, for whichever [prefix-order pair](#specifying-prefixes) is being considered, the plotter searches for another order of the same prefix to compare against. For an order `order` dataset, additional orders are searched in the following order:
1) The next highest order (`order + 1`)
2) The smallest order requested by the user (in `<prefix>.orders`) that is larger than `order`
3) The previous order (`order - 1`)
4) The largest order requested by the user (in `<prefix>.orders`) that is smaller than `order`

If all of those attempts fail, the plotter gives up and skips convergence testing, instead printing a warning.

Once it has an order to compare against, the plotter searches for the smallest T value at which the two datasets can be considered converged. Two values are considered converged if they are within `atol` of each other OR their normalized difference $\left|\frac{v_1 - v_2}{v_1}\right|$ is less than `rtol`. In order to prevent false-positives, the plotter will only consider two values to be converged if this condition is met for the current value AND all values computed at higher values of `T` (within the same dataset). The plot is then clipped to only the converged values.
