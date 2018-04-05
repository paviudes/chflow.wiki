Once the simulations are complete, all of the results -- the average logical channels for all concatenation levels and the the corresponding average logical noise metrics, are stored in the output directory specified in the [submission record file](https://github.com/paviudes/chflow/wiki/Running-Simulations#parameters-that-specify-a-submission-record) along with the keyword `outdir`. The simulations data is stored in a folder, whose name matches the time stamp of the simulation (see the [`timestamp`](https://github.com/paviudes/chflow/wiki/Running-Simulations#identifying-a-simulation-record) keyword of the simulation record file). In the example provided [here](https://github.com/paviudes/chflow/wiki/Running-Simulations#example), the output directory has the following structure.

***Insert image showing the output of the tree command on the output directory***

> *If the simulation was terminated midway, only partial data may be available. However, the rest of the analysis can still be carried out as though the entire simulation has been completed.*

## Plotting results

In order to load the simulation data for plotting purposes, we must use the `collect` command. This gathers all the results into a numpy array in memory and also saves a copy of the same in a text file located in the `results/` subdirectory of the chosen output directory. Finally, a few plotting commands can be used depending upon the desired visualization.

### Threshold plots
The threshold (or pseudo-threshold) of a concatenated code family and the quantum channel can be defined with respect to definitions of the physical and logical noise strengths, as follows. It is the value of the noise strength beyond which higher concatenation levels systematically lead to larger logical fault rates. Conversely, for physical noise rates below this value, the logical fault rate improves with the concatenation levels. In order to visually locate the threshold, it helps to plot the logical fault rate as a function of the concatenation levels, for several physical noise rates. Such a plot can be realized by the `tplot` command. This command can be invoked as: `tplot <physical metric> <logical metric>`. An example is illustrated below.
![tplot](https://github.com/paviudes/chflow/blob/master/docs/tplot.jpg)
Every curve in this plot corresponds to a particular physical noise rate and the bifurcation in the set of curves indicates the physical noise rate interval where the threshold lies.

### Performance plots
Another way to visualize the simulation data is to analyze the logical fault rate of the error correcting scheme as a function of the physical noise strength. To reduce clutter, we will choose to do this in a separate plot for every concatenation level. Such plots can be produced using the `lplot` and `lplot2d` commands. The former can be used to study the variation of the logical error rate with respect to one parameter of the channel, producing a plot for every concatenation level as in the following example for level-2.

<img src="https://github.com/paviudes/chflow/blob/master/docs/lplot.jpg" width="48">

The usage of the `lplot` command is: `lplot <physical metric> <logical metric>`. Here, the physical noise metric can either be one of the [independent parameters](https://github.com/paviudes/chflow/wiki/Quantum-channels) of the channel which can be specified by the index of that parameter or one of the [predefined metrics](https://github.com/paviudes/chflow/wiki/Measures-of-noise-strength).

The latter command `lplot2d` can be used to study the variation of the logical fault rate, represented as a color intensity on a 2D plot, with respect to any two parameters of a quantum channel. 