Once the simulations are complete, all of the results -- the average logical channels for all concatenation levels and the the corresponding average logical noise metrics, are stored in the output directory specified in the [submission record file](https://github.com/paviudes/chflow/wiki/Running-Simulations#parameters-that-specify-a-submission-record) along with the keyword `outdir`. The simulations data is stored in a folder, whose name matches the time stamp of the simulation (see the [`timestamp`](https://github.com/paviudes/chflow/wiki/Running-Simulations#identifying-a-simulation-record) keyword of the simulation record file). In the example provided [here](https://github.com/paviudes/chflow/wiki/Running-Simulations#example), the output directory has the following structure.

***Insert image showing the output of the tree command on the output directory***

> *If the simulation was terminated midway, only partial data may be available. However, the rest of the analysis can still be carried out as though the entire simulation has been completed.*

## Plotting results

In order to load the simulation data for plotting purposes, we must use the `collect` command. This gathers all the results into a numpy array in memory and also saves a copy of the same in a text file located in the `results/` subdirectory of the chosen output directory. Finally, a few plotting commands can be used depending upon the desired visualization.

### Threshold plots
The threshold (or pseudo-threshold) of a concatenated code family and the quantum channel can be defined with respect to definitions of the physical and logical noise strengths, as follows. It is the value of the noise strength beyond which higher concatenation levels systematically lead to larger logical fault rates. Conversely, for physical noise rates below this value, the logical fault rate improves with the concatenation levels. In order to visually locate the threshold, it helps to plot the logical fault rate as a function of the concatenation levels, for several physical noise rates. Such a plot can be realized by the `tplot` command. This command can be invoked as: `tplot <physical metric> <logical metric>`. An example is illustrated below.

Every curve in this plot corresponds to a particular physical noise rate and the bifurcaion in the set of curves indicates the physical noise rate interval where the threshold lies.

### Performance plots




the `plot` command can be used to produce plots of logical noise strength vs. physical noise strength. The syntax for involving the `plot` command is: `plot <physical noise metric> <logical noise metric> <xcol> <ycol>`, where the last three inputs are optional.
1. Physical and logical noise metrics must be specified using their [names](https://github.com/paviudes/chflow/wiki/Measures-of-noise-strength). Multiple physical noise measures can be provided -- their names must be separated by `,`. If no information on the logical noise metric is provided, the default, which is infidelity, is used.
2. The last two inputs can be provided when the [noise channel](https://github.com/paviudes/chflow/wiki/Quantum-channels) has multiple parameters and one (or two) of them need to be varied in a plot. These must be integers. When only `xcol` is provided, equal to `c`, the logical noise strength is plotting with respect to variations in the `c`-th independent parameter of the noise model. When both `xcol` and `ycol` are provided, equal to `c` and `d` respectively, a 2D density plot is produced where the logical noise strength is represented by the levels of a colour map with respect to variations in the `c`-th and `d`-th independent parameters of the channel.