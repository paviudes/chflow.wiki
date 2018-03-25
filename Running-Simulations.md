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

### Description of the error correcting code

