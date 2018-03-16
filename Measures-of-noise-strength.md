Several measures for noise strength have been defined in chflow. The below table summarizes the names and descriptions of the noise metrics.

| name    	| Description                                                                                                                                     	|
|---------	|-------------------------------------------------------------------------------------------------------------------------------------------------	|
| dnorm   	| Diamond distance of the input channel from the identity channel                                                                                 	|
| infid   	| 1 - (Fidelity of the input channel's Choi matrix to the Bell state)                                                                             	|
| frb     	| L2 - distance of the input channel's Choi matrix to the Bell state                                                                              	|
| trn     	| Trace norm distance between the input channel's Choi matrix and the Bell state                                                                  	|
| nonu    	| 1 - Unitarity of the input channel, as defined in                                                                                               	|
| bd      	| Bures distance between the input channel and the identity channel                                                                               	|
| errp    	| A measure of error probability of the input channel, proposed in                                                                                	|
| entropy 	| Von Neumann entropy of the input channel's Choi matrix                                                                                          	|
| uhl     	| Uhl-Josza fidelity of the input channel to the identity channel                                                                                 	|
| np1     	| L2 norm of the difference between the channel's Chi matrix and it's twirled approximation.                                                      	|
| np2     	| Least fidelity between the channel's Choi matrix and any bell state.                                                                            	|
| np4     	| Maximum "amount" of Pauli channel that can be subtracted from the input Pauli channel, such that what remains is still a valid quantum channel. 	|


## Calibrate a quantum channel

The metrics defined above can be evaluated on a set of quantum channels using the `chcalib` command, producing a plot as in the figure below (for the case of the Amplitude damping channel with various damping rates, cf. [here](https://github.com/paviudes/chflow/wiki/Definitions-for-quantum-channels)).

![](https://github.com/paviudes/chflow/blob/master/docs/calib_ad.png)
