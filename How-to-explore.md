The parameter space we need to explore is very high dimensional, since it is including:

* Level of noise
* Number of fixed points
* Excitatory weight
* Inhibitory weight
* Fixed point excitatory weight
* Fixed point inhibitory weight
* Other parameters

A possible approach to tackle this problem could be to **keep all parameter fixed and change only one**. Following this principle the roadmap would be the following:

## Define a baseline

1. Find the minimum excitatory weight so that the bump ignites
2. Find the minimum inhibitory weight so that the bump is stable
3. Find out the maximum noise so that the network doesn't explode

## Find the fixed points

1. Reduce the number of fixed points
2. Find the minimum excitatory weight so that the bump ignites
3. Find the minimum inhibitory weight so that the bump is stable
4. Find out the maximum noise so that the network doesn't explode
5. Repeat, changing the location of the input, so that the network works within and without the fixed point

## Find a general rule

After we have found all the fixed points, we can check if there is a general update rule to update the weights that we can approximate.

