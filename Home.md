Welcome to the `chflow` wiki! Here, we will provide a detail documentation on the various functionalities in `chflow`. To launch the front end of `chflow`, run the shell executable [chflow.sh](https://github.com/paviudes/chflow/blob/master/chflow.sh).
## Functions in `chflow`
The set of all functions in `chflow` can be broadly categorized into those that deal with
1. [Quantum error correcting codes](https://github.com/paviudes/chflow/wiki/Error-correcting-code),
2. [Quantum channels](https://github.com/paviudes/chflow/wiki/Quantum-channels),
3. [Running simulations](https://github.com/paviudes/chflow/wiki/Running-Simulations) and
4. [Plotting results](https://github.com/paviudes/chflow/wiki/Plotting-results).

Click on a category above to view all the associated functions with some background information on quantum error correction whenever necessary.

## Example
As an example, the following plot produced by `chflow` describes the [fidelity](https://github.com/paviudes/chflow/wiki/Measures-of-noise-strength) of a logical qubit [error corrected](https://github.com/paviudes/chflow/wiki/Running-Simulations#running-simulations) for [coherent errors](https://github.com/paviudes/chflow/wiki/Quantum-channels#predefined-channels) \(rotations about Z-axis\) as a function of the angle of the over rotation error.
![rotz](https://github.com/paviudes/chflow/blob/master/docs/rotz.jpg)

The following command set is required to generate the above plot.

```python
Pavithrans-MacBook-Pro:chflow pavithran$ ./chflow.sh
>> sbload 11_04_2018_13_52_37
Simulation data is available for 0% of the channels.
Preparing physical channels... 26 (100%) done. 
>> sbprint
Time stamp: 11_04_2018_13_52_37
 Physical channel
Parameters                     Values                        
Channel                        rtz                           
Noise range                    [ 0.05  0.06  0.07  0.08  0.09  0.1  0.11  0.12  0.13  0.14  0.15  0.16  0.17  0.18  0.19  0.2  0.21  0.22  0.23  0.24  0.25  0.26  0.27  0.28  0.29
  0.3].
Scales of noise rates          [ 1.0]                        
Number of Samples              1                             
Metrics
Logical metrics                fidelity                      
Error correction
QECC                           Steane X Steane               
[[N, K, D]]                    [[49, 1, 9]]                  
Levels of concatenation        2                             
ECC frame                      P                             
Decoder                        0                             
Syndrome samples at level 2    10000                         
Type of syndrome sampling      N                             
 >> ecc
Simulation data is available for 0% of the channels.
Please wait ...
100% done, approximately 0 seconds remaining ...   
done, in 870 seconds.
>> metrics fidelity 
>> collect
Simulation data is available for 100% of the channels.
>> lplot 0 fidelity
>> 
```

## Getting help within `chflow`
In addition to the documentation provided above, one can view command specific usage and description information by invoking the `man` command in `chflow`. The following is an example displaying the usage of `sbload`.
```python
10-236-13-3:chflow pavithran$ ./chflow.sh 
>> man sbload
	"sbload"
	Description: Create a new submission of channels to be simulated.
	Usage
	load [s1(string)]
	where s1 is either a time stamp specifying a submission or a file containing parameters. If no inputs are given, the user will be prompted on the console.
xxxxxx
```