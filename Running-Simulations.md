# Parameters for a simulation

| keyword    	| description                                                      	| Optional 	| Default                     	|
|------------	|------------------------------------------------------------------	|----------	|-----------------------------	|
| timestamp  	| Time stamp                                                       	| No       	|                             	|
| ecc        	| Quantum error correcting code                                    	| No       	|                             	|
| channel    	| Physical noise channel                                           	| No       	|                             	|
| repr       	| Representation of the quantum channel                            	| Yes      	| process                     	|
| noiserange 	| Noise rate exponents. The actual noise rate is (scale)^exponent. 	| No       	|                             	|
| scale      	| Scale of the noise range.                                        	| Yes      	| 1                           	|
| samples    	| Number of samples of the physical noise model.                   	| Yes      	| 1                           	|
| scheduler  	| Schedule of simulating different input parameters.               	| No       	|                             	|
| current    	| Index of the node.                                               	|          	|                             	|
| decoder    	| Type of decoding strategy to be used.                            	| Yes      	| 0                           	|
| frame      	| Logical frame for error correction                               	| Yes      	| P                           	|
| levels     	| Number of concatenation levels                                   	| No       	|                             	|
| stats      	| Number of syndromes to be sampled at top level                   	| Yes      	| 1000                        	|
| importance 	| Importance sampling methods for gathering syndrome samples.      	| Yes      	| N                           	|
| metrics    	| Metrics to be computed on the logical channels.                  	| Yes      	| fidelity                    	|
| cores      	| Load distribution on cores                                       	| Yes      	| 1,1                         	|
| host       	| Name of the host computer                                        	| Yes      	| local                       	|
| job        	| Simulation batch name.                                           	| Yes      	| noname                      	|
| wall       	| Maximum wall time for the simulation.                            	| No       	|                             	|
| queue      	| Submission queue (Available options: see goo.gl/pTdqbV)          	| Yes      	| qwork                       	|
| outdir     	| Output directory                                                 	| No       	|                             	|
| email      	| Email address for notifications on completion of the simulation. 	| Yes      	| pavithran.sridhar@gmail.com 	|


### Identifying a simulation record
A simulation record can be loaded and recalled using its time stamp information. This is denoted along with the keyword `timestamp` in the submission text file. The value given to `timestamp` can technically be any string, however, the date and time are provided in the format `DDMMYYYYHHMMSS`.

### Description of the physical noise model
A submission can involve the simulation of many physical noise models, all of which are defined in the same form but with different values for the parameters. The type of channel is specified by the keyword `channel` and its value must be one of the names in [the list of channels](https://github.com/paviudes/chflow/wiki/Quantum-channels#defining-a-quantum-channel). 
The values for the parameters of the noise model are specified in the form of a range, along with the keyword `noiserange`. If there are many parameters, a range for each parameter must be specified. The format for noise range is the same as that required by the [`chcalib` command](https://github.com/paviudes/chflow/wiki/Measures-of-noise-strength#calibrate-a-quantum-channel). For several reasons, it is sometimes desirable to scan the noise parameter range in the logscale. This is made possible by specifying a value b, along with the keyword `scale`. When b != 1, the physical noise rate is calculated as b^x where x lies in the noise range. Moreover, the value, N, accompanying the `samples` keyword ensures that a set of N physical channels are generated for every distinct value for the noise parameters.

When a simulation is loaded using `sbload`, the physical noise models are generated and stored in a particular representation, that is specified by the value accompanying the `repr` keyword. By default channels are stored as their [Pauli Liouville matrix](https://github.com/paviudes/chflow/wiki/Quantum-channels#representations-for-quantum-channels). Every distnct value of the noise parameters results in a new quantum channel that is saved to a file in physical/ whose name is formatted as: `<channel name>_<parameter values separated by "_">.npy`.

### Description of the error correcting code


### Running simulations on Compute Canada servers
