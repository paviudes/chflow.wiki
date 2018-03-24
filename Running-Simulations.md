# Parameters for a simulation

| keyword    	| description                                                      	|
|------------	|------------------------------------------------------------------	|
| timestamp  	| Time stamp                                                       	|
| ecc        	| Quantum error correcting code                                    	|
| channel    	| Physical noise channel                                           	|
| repr       	| Representation of the quantum channel                            	|
| noiserange 	| Noise rate exponents. The actual noise rate is (scale)^exponent. 	|
| scale      	| Scale of the noise range.                                        	|
| samples    	| Number of samples of the physical noise model.                   	|
| scheduler  	| Schedule of simulating different input parameters.               	|
| current    	| Index of the node.                                               	|
| decoder    	| Type of decoding strategy to be used.                            	|
| frame      	| Logical frame for error correction                               	|
| levels     	| Number of concatenation levels                                   	|
| stats      	| Number of syndromes to be sampled at top level                   	|
| importance 	| Importance sampling methods for gathering syndrome samples.      	|
| metrics    	| Metrics to be computed on the logical channels.                  	|
| cores      	| Load distribution on cores                                       	|
| host       	| Name of the host computer                                        	|
| job        	| Simulation batch name.                                           	|
| wall       	| Maximum wall time for the simulation.                            	|
| queue      	| Submission queue (Available options: see goo.gl/pTdqbV)          	|
| outdir     	| Output directory                                                 	|
| email      	| Email address for notifications on completion of the simulation. 	|