### Sample N weights summing up to 1

The Python script can be used as follows to create _M_ sets each containing _N_ random values that sum up to 1.0:

```python
import numpy as np

# make sure we get for this example reproducible results
np.random.seed(seed=12345)

M = 3      # number of random number sets
N = 5      # number of random numbers that need to sum up to C

# matrix of random sets (# rows = M, # of columns = N) 
rand = PieShareDistribution(M, N, remainder=True)
```  

The matrix contains _M=3_ sets each containing _N=5_ values:
```python
rand[0,:]    # [ 1.45478257  0.18399595  0.13153194  0.25154563  0.9781439 ]   
rand[1,:]    # [ 0.18915093  0.21120041  0.4866893   0.07378246  0.03917689]
rand[2,:]    # [ 0.29212136  0.21071729  0.24744715  0.24005194  0.00966226]
```

They all sum up to 1.0:   
```python
np.sum(rand[:,:],axis=1)     # [ 1.  1.  1.]
```

### Sample N weights providing (N-1) uniformly sampled random numbers
