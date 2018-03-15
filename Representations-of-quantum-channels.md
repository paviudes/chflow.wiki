## Representations for quantum channels
We will consider quantum channels that can be described by completely positive trace preserving (CPTP) maps. A single qubit CPTP map can be represented in one of the following representations.
1. Krauss representation (`krauss`)
2. Choi matrix (`choi`)
3. Pauli Liouville matrix (`process`)
4. Chi Matrix (`chi`)
5. Stinespring dilation (`stine`)

Refer to the document [channelreps.pdf](https://github.com/paviudes/chflow/blob/master/docs/channelreps.pdf) for definitions of the above representations. In chflow, when a channel is defined using the `chan` command, it is stored in the Krauss representation. The storage representation can be altered using the `chrep` command. In order to alter the representation from `<oldrep>` to `<newrep>`, use the command

`chrep <oldrep> <newrep>`.

![Screenshot of chflow interface with the chrep command line.](https://github.com/paviudes/chflow/blob/master/docs/chreps_screen.jpg)

```python
Pavithrans-MacBook-Pro:chflow pavithran$ ./chflow.sh 
>> chan rand 0.2,1
Note: the current channel is in the "krauss" representation.
>> man chrep
	"chrep"
	Description: Convert from its current representation to another form.
	Usage
	chrep s1(string)
	where s1 must be one of "krauss", "choi", "chi", "process", "stine".
xxxxxx
>> chrep choi
>> chprint
Choi representation
[[ 0.398+0.j     0.130-0.049j -0.172-0.006j  0.342-0.108j]
 [ 0.130+0.049j  0.085+0.j    -0.059-0.025j  0.156+0.004j]
 [-0.172+0.006j -0.059+0.025j  0.102+0.j    -0.130+0.049j]
 [ 0.342+0.108j  0.156-0.004j -0.130-0.049j  0.415+0.j   ]]
xxxxxx
>> chrep process
>> chprint
Pauli Liouville representation
[[ 1.0 -0.0327  0.00258 -0.0337]
 [-1.67e-16  0.565  0.266  0.521]
 [ 5.55e-17 -0.165  0.803 -0.194]
 [ 5.55e-17 -0.655  0.0206  0.627]]
xxxxxx
>> chrep chi
>> chprint
Chi representation
[[ 0.749+0.0j -0.00818+0.0537j  0.000645+0.294j -0.00842-0.108j]
 [-0.00818-0.0537j  0.034+0.0j  0.0253-0.00842j -0.0335-0.000645j]
 [ 0.000645-0.294j  0.0253+0.00842j  0.153+0.0j -0.0435-0.00818j]
 [-0.00842+0.108j -0.0335+0.000645j -0.0435+0.00818j  0.0647+0.0j]]
xxxxxx
>> 
```

Check `man chrep` for details.