Quantum channels can be defined and recalled in `chflow`. 

## Predefined channels
There are a number of predefined quantum channels that can be recalled using their corresponding names. The table below provides the names and their associated channel descriptions. The Krauss operators for the list of channels below are detailed in [channeldefs.pdf](https://github.com/paviudes/chflow/blob/master/docs/channeldefs.pdf).

| Name                    	| Description                                               	| Number of parameters 	|
|-------------------------	|-----------------------------------------------------------	|----------------------	|
| `ad`                      	| Amplitude dampling channel                                	| 1                    	|
| `bp`                      	| Bit flip channel                                          	| 1                    	|
| `pd`                      	| Dephasing channel                                         	| 2                    	|
| `bpf`                     	| Bit-Phase flip channel                                    	| 2                    	|
| `gd`                      	| Generalized damping channel                               	| 3                    	|
| `gdt`                     	| Generalized time dependent damping channel                	| 1                    	|
| `gdtx`                    	| Generalized damping channel with time scales              	| 1                    	|
| `dp`                      	| Depolarizing channel                                      	| 1                    	|
| `pauli`                   	| Generic Pauli channel                                     	| 3                    	|
| `rtx`,`rty`,`rtz`             	| Fixed angle rotations about X, Y and Z axis respectively  	| 1                    	|
| `rtxpert`,`rtypert`,`rtzpert` 	| Random angle rotations about X, Y and Z axis respectively 	| 1                    	|
| `rtnp`                    	| Rotations about a non-Pauli axis                          	| 3                    	|
| `strtz`                   	| Stochastic rotation about Z-axis                          	| 2                    	|
| `pl`                      	| Photon loss channel                                       	| 2                    	|
| `rand`                    	| Random CPTP map                                           	| 2                    	|

The `chan` command can be used to recall any of the predefined channels in the following way: `chan <name> <parameter values separated by commas>`. A few examples are shown in the figure below.
![Predefined channels in chflow](https://github.com/paviudes/chflow/blob/master/docs/chandefs.jpg)

`Pavithrans-MacBook-Pro:chflow pavithran$ ./chflow.sh `
`>> chan rand 0.2,1`
`Note: the current channel is in the "krauss" representation.`
`>> chprint`
`Krauss representation`
`E_1`
`[[ 0.862-0.284j  0.120+0.049j]`
 `[-0.132+0.13j   0.855-0.064j]]`
`E_2`
`[[ 0.014-0.026j  0.121-0.084j]`
 `[ 0.075-0.027j -0.183+0.052j]]`
`E_3`
`[[-0.231+0.055j -0.195+0.106j]`
 `[-0.060+0.002j  0.170-0.153j]]`
`E_4`
`[[ 0.032+0.043j -0.193+0.219j]`
 `[-0.239+0.125j -0.025-0.05j ]]`
`xxxxxx`
`>> `

***
## User defined channels

In addition to the predefined set of channels, it is also possible to define new quantum channels by specifying it in one of the representations. There are two formats to define a quantum channel.
1. An explicit specification of the channel representation in numeric form. The associated description must be stored in a file (numpy formatted file: `.npy` or a text file) along with the representation being used. When unspecified, the default representation for quantum channels is the Pauli Liouville representation. The definition can then be recalled in `chflow` as: `chan <file name>` where file name must include its extension.
2. A symbolic form of the channel representation, an array containing numbers as well as variables or python interpretable expressions of variables. In this case, the list of variables must be provided at first, in the same order as the list of parameters to be input while recalling the channel definition using `chan` (as in the figure above). Here again, the channel description must be contained in a text file, first specifying the variable symbols with the `vars` keyword, as: `vars <v1> <v2> <v3> ...` where `<v1>`, `<v2>`, ... must be replaced by variable symbols. The following lines should contain the array elements, each row spanning a new line and each column entry separated by a space. An example of a text file used to define a quantum channel that performs the Clifford operations S and H with probabilities p and q respectively (see Section 2 of channeldefs.pdf for details), in its process matrix representation is shown in the figure below.
![The above file can also be found in examples/stoqHS.txt](https://github.com/paviudes/chflow/blob/master/docs/filechandef.jpg)
The above file can also be found in [examples/stoqHS.txt](https://github.com/paviudes/chflow/blob/master/examples/stoqHS.txt) Finally, the above quantum channel can be recalled in `chflow` by: `chan ./../examples/stoqHS.txt 0.1,0.3`.