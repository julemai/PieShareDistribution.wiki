Let's assume you want to share a pie with _N_ people and the size of slices should be randomly drawn while making sure that nobody gets favoured. The size of slices can be interpreted as weights. Each weight need to between 0 and 1 while all the _N_ weights need to sum up to 1 because we have unfortunately only one cake. 

We are looking for a way to sample weights randomly were all _N_ weights are identically distributed. The distribution of cake slices is the same for every of the _N_ people who decided to share the cake.

Mathematically speaking, we look for a linear combination of _N_ alternatives. If we have two options A<sub>1</sub> and A<sub>2</sub>, we are looking for two weights w<sub>1</sub> and w<sub>2</sub> to obtain:
```
f = w<sub>1</sub> * A<sub>1</sub> + w<sub>2</sub> * A<sub>2</sub>
``` 
where w<sub>1</sub> is uniformly sampled between 0 and 1 and w<sub>2</sub> is set to (1-w<sub>1</sub>).

With more options more complicated. As an example, we want to sample soil textures and have the three options (A<sub>1</sub>) sand content, (A<sub>2</sub>) silt, and (A<sub>3</sub>) clay content. The weight of each option are w<sub>1</sub>, w<sub>2</sub>, and w<sub>3</sub>. They need to sum up to 1. The order of weights should not matter, i.e. a high sand content should be as likely as a high clay or silt content. We hence want to uniformly sample from the sand-silt-clay classification diagram.

* one common approach strategy (references) is to sample the first weight $w_1 \sim \mathcal{U}[0,1]$. then sample the next weight in the remaining range $w_2 \sim \mathcal{U}[0,1-w_1]$. The last weight is then set as the remainder $w_3 = 1-w_1-w_2$ to obtain a sum of 1. 
* This approach can be extended to any target constant $c$: <br> $w_1 \sim \mathcal{U}[0,c]$, $w_2 \sim \mathcal{U}[0,c-w_1]$, $w_3 = c-w_1-w_2$
* And can also be extended to $N$ alternatives and weights:  <br>
      $w_1 \sim \mathcal{U}[0,c]$,  <br>
      $w_2 \sim \mathcal{U}[0,c-w_1]$,  <br> 
      $w_3 \sim \mathcal{U}[0,c-w_1-w_2]$,  <br> 
      $w_4 \sim \mathcal{U}[0,c-w_1-w_2-w_3]$,  <br> 
      $\ldots$ <br> 
      $w_N = c-w_1-w_2-\ldots-w_{N-1}$
* The problem is that the distribution functions of the weights are not identical, leading to the fact that the order of the alternatives matters (large values of the first alternative/weight are always more likely than the large weights of the last alternative). See Figure 1 Panels A-C.
* This in turn means for the soil texture example that the sand-silt-clay classification diagram is not sampled uniformly. See Figure 1 Panels D.
* We propose a sampling strategy to obtain N weights for N alternatives that are all identically distributed (see Figure 1 Panels E-G) leading to a uniform sampling of the full domain (See Figure 1 Panels H) 

<figure>
    <p align="center">
    <img src="https://github.com/julemai/PieShareDistribution/wiki/images/draft_figure_1.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 1</b>: The sampling of three weights w<sub>1</sub>, w<sub>2</sub>, and w<sub>3</sub> is shown for a naive approach (row 1) and the proposed strategy (row 2). The distribution of the three weights is not identical using the naive method (A-C) but yields the same distribution for the three weights when the proposed method is applied (E-G). The ternary diagrams (D and H) show that the domain is uniformly sampled only when the proposed method is applied. The naive method favoring small weights for weights w<sub>2</sub> and w<sub>3</sub> which leads to a more dense sampling close to the upper edge of the ternary diagram.
    </figcaption>
    </font>
</figure>