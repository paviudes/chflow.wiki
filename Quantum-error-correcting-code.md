This page describes how to specify a quantum error correcting code in `chflow` and perform some basic operations on them.
## Defining a quantum error correcting code
The types of quantum error correcting codes that can be handled by `chflow` include any [stabilizer code](https://arxiv.org/abs/quant-ph/9705052). A stabilizer code is a (+1) eigenspace of a commuting set of Pauli operators, that form an abelian subgroup of the Pauli group called the _stabilizer group_. Hence, in order to specify the code, it suffices to specify a generating set for the associated stabilizer group, viz a viz the stabilizer generators. Besides, one can provide a name for the code, by which it can be recalled in future in the `chflow` interface. A stabilizer code described by n-k mutually commuting n-qubit stabilizer generators, describes a k-dimensional subspace of the Hilbert space, thereby encoding k-logical qubits. The values of n and k must also be specified while describing the code. In addition to these parameters, one can choose (or not) to specify the distance of the stabilizer code, see [here](https://arxiv.org/abs/quant-ph/9705052) for details.

### Representations for stabilizer generators
A list of stabilizer generators can be specified in two ways. One, as a string of Pauli operator symbols with `I`, `X`, `Y`, `Z` denoting the respective [Pauli matrices](https://en.wikipedia.org/wiki/Pauli_matrices). By a string of Pauli symbols, we mean the tensor product of the corresponding Pauli matrices. Below is a set of 4 stabilizer generators that whose eigenspace encodes one logical qubit.
`X Z I Z X`
`X X Z I Z`
`Z X X Z I`
`I Z X X Z`
The resulting stabilizer code is commonly known as the [_5 qubit code_](https://arxiv.org/abs/quant-ph/9602019).

### Examples of error correcting codes

Hence, the complete definition of a stabilizer code should be provided in the form of a text file that is placed in codes/