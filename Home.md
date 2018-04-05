
Welcome to the `chflow` wiki! Here, we will provide a detail documentation on the various functionalities in `chflow`.

## Downloading and installing
The latest version of `chflow` can be obtained by either [cloning this github repository](https://help.github.com/articles/cloning-a-repository/) or directly downloading the source zip file by following the ![clone](https://github.com/paviudes/chflow/blob/master/docs/clone.jpg) link in the home page.
First, let us see how to install and run this software. The following dependencies, along with their recommended versions desirable for the smooth compiling and execution of `chflow`.

| Software     	| Recommended version 	| Reference                                   	|
|--------------	|---------------------	|---------------------------------------------	|
| Python       	| 2.7                 	| https://www.python.org/downloads/           	|
| NumPy, SciPy 	| 1.1.0               	| https://www.scipy.org/install.html          	|
| PICOS        	| 1.1.2               	| http://picos.zib.de/intro.html#installation 	|
| CVXOPT       	| 1.1.9               	| http://cvxopt.org/install/index.html        	|
| Cython       	| 0.25.2              	| https://docs.anaconda.com/anaconda/install/ 	|

## Functions in `chflow`
The set of all functions in `chflow` can be broadly categorized into those that deal with
1. [Quantum error correcting codes](https://github.com/paviudes/chflow/wiki/Error-correcting-code),
2. [Quantum channels](https://github.com/paviudes/chflow/wiki/Quantum-channels),
3. [Running simulations](https://github.com/paviudes/chflow/wiki/Running-Simulations) and
4. [Plotting results](https://github.com/paviudes/chflow/wiki/Plotting-results).

Click on a category above to view all the associated functions with some background information on quantum error correction whenever necessary.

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