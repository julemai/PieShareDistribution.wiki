### Sample N weights summing up to 1

The Python script can be used as follows to create _M_ sets each containing _N_ random values that sum up to 1.0:

```R
# some code
```  

The matrix contains _M=3_ sets each containing _N=5_ values:
```R
# the resulting three sets
```

They all sum up to 1.0:   
```R
# showing that sum is 1.0 for all three sets
```


### Sample N weights providing (N-1) uniformly sampled random numbers

For most applications such as Sensitivity Analysis, however, the method is providing the user with random numbers distributed between 0 and 1 that need to be used to perform the analysis. 

Hence, the algorithm allows you to provide a matrix of random numbers _rr_ (_M_ rows and _N-1_ columns) that will be transformed into _N_ weights that will sum up to 1.0. 

```R
# some code
```

The matrix contains _M=3_ sets each containing _N=5_ values:
```R
# the resulting three sets
```