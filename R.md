### Sample N weights summing up to 1

The following R commands can be used to create _M_ sets each containing _N_ random values that sum up to 1.0:

```R
source("PieShareDistribution.R")
set.seed(12345)
M <- 3      # number of random number sets
N <- 5      # number of random numbers that need to sum up to 1.0
w <- PieShareDistribution(N,M)
```  

The matrix contains _M=3_ sets each containing _N=5_ values:
```R
> w
          [,1]       [,2]       [,3]       [,4]        [,5]
[1,] 0.2731606 0.37453736 0.06287683 0.28645480 0.002970389
[2,] 0.4063181 0.10918382 0.14508110 0.01172191 0.327695089
[3,] 0.3007902 0.04115058 0.31467161 0.05232317 0.291064429
```

They all sum up to 1.0:   
```R
> rowSums (w, na.rm = FALSE, dims = 1)
[1] 1 1 1
```


### Sample N weights providing (N-1) uniformly sampled random numbers

For most applications such as sensitivity analysis, however, the method is providing the user with random numbers distributed between 0 and 1 that need to be used to perform the analysis. 

Hence, the algorithm allows you to provide a matrix of random numbers _R_ (_M_ rows and _N-1_ columns) that will be transformed into _N_ weights that will sum up to 1.0. 

```R
source("PieShareDistribution.R")
set.seed(12345)
M <- 3      # number of random number sets
N <- 5      # number of random numbers that need to sum up to 1.0
R <- runif((N-1)*M,0,1)
dim(R) <- c(M,N-1); #convert to matrix
w <- PieShareDistribution(N,M,randomnumbers=R)
```

The matrix contains _M=3_ sets each containing _N=5_ values:
```R
> w
          [,1]       [,2]       [,3]       [,4]        [,5]
[1,] 0.2731606 0.37453736 0.06287683 0.28645480 0.002970389
[2,] 0.4063181 0.10918382 0.14508110 0.01172191 0.327695089
[3,] 0.3007902 0.04115058 0.31467161 0.05232317 0.291064429

> rowSums (w, na.rm = FALSE, dims = 1)
[1] 1 1 1   
```