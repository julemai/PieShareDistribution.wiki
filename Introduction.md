Let's assume you want to share a pie with _N_ people and the size of slices should be randomly drawn while making sure that nobody gets favoured. The size of slices can be interpreted as weights. Each weight need to be between 0 and 1 while all the _N_ weights need to sum up to 1 because we have unfortunately only one cake. 

We are looking for a way to sample weights randomly with all _N_ weights being identically distributed. Means we want the distribution of cake slices to be the same for each of the _N_ people who decided to share the cake.

Mathematically speaking, we look for a linear combination of _N_ alternatives. If we have two options A<sub>1</sub> and A<sub>2</sub>, we are looking for two weights w<sub>1</sub> and w<sub>2</sub> to obtain:
```
      A = w_1 * A_1 + w_2 * A_2
``` 
where w<sub>1</sub> is uniformly sampled between 0 and 1 and w<sub>2</sub> is set to (1-w<sub>1</sub>).

With more options it is more complicated. As an example, we want to sample soil textures. We therefore have the three options (A<sub>1</sub>) sand content, (A<sub>2</sub>) silt, and (A<sub>3</sub>) clay content. The weight for each option is w<sub>1</sub>, w<sub>2</sub>, and w<sub>3</sub>, respectively. The weights need to sum up to 1. The soil texture is then:
```
      texture = w_1 * A_1 + w_2 * A_2 + w_3 * A_3
```
The order of weights should not matter, i.e. a high sand content should be as likely as a high clay or silt content. This means we want to uniformly sample from the sand-silt-clay classification diagram.

### Naïve Sampling Strategy

One strategy could be to sample the first weight _w<sub>1</sub> ~ U[0,1]_. Then sample the next weight in the remaining range _w<sub>2</sub> ~ U[0,1-w<sub>1</sub>]_. The last weight is then set as the remainder _w<sub>3</sub> = 1-w<sub>1</sub>-w<sub>2</sub>_ to obtain a sum of 1. This naïve approach can be extended to any number _N_ of alternatives and weights:
```
      w_1 ~ U[0,1]
      w_2 ~ U[0,1-w_1] 
      w_3 ~ U[0,1-w_1-w_2] 
      w_4 ~ U[0,1-w_1-w_2-w_3] 
      ...
      w_N = 1-w_1-w_2-...-w_(N-1)
```

The problem is that the distribution functions of the weights are not identical, leading to the fact that the order of the alternatives matters (large values of the first alternative/weight are always more likely than large weights of the last alternative). This can be seen in the histograms when three weights are sampled following this approach (Figure 1 Panels A-C). This in turn means for the soil texture example that the sand-silt-clay classification diagram is not sampled uniformly (Figure 1 Panel D).

### Proposed Sampling Strategy

We hence propose the revised sampling strategy from the Pie Share Distribution to obtain _N_ weights for _N_ alternatives that are all identically distributed (see Figure 1 Panels E-G) leading to a uniform sampling of the full domain (See Figure 1 Panel H). The proposed transformation of _(N-1)_ uniformly sampled random numbers _r<sub>i</sub> ~ U[0,1], i=1,..,(N-1)_ is as follows:

```
      w_1 ~ (1)            *(1-(1-r_1)**(1/(N-1)))
      w_2 ~ (1-w_1)        *(1-(1-r_2)**(1/(N-2)))
      w_3 ~ (1-w_1-w_2)    *(1-(1-r_3)**(1/(N-3)))
      w_4 ~ (1-w_1-w_2-w_3)*(1-(1-r_4)**(1/(N-4)))
      ...
      w_N = 1-w_1-w_2-...-w_(N-1)$
```

The _N+1_ weights w<sub>i</sub> are identically distributed with the probability density function:
```
      f<sub>N</sub>(w<sub>i</sub>) = N * (1-w<sub>i</sub>)**(N-1)
```

<figure>
    <p align="center">
    <img src="https://github.com/julemai/PieShareDistribution/wiki/images/figure_4.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 1</b>: The sampling of three weights w<sub>1</sub>, w<sub>2</sub>, and w<sub>3</sub> is shown for a naive approach (row 1) and the proposed strategy (row 2). The distribution of the three weights is not identical using the naive method (A-C) but yields the same distribution for the three weights when the proposed method is applied (E-G). The ternary diagrams (D and H) show that the domain is uniformly sampled only when the proposed method is applied. The naive method favoring small weights for weights w<sub>2</sub> and w<sub>3</sub> which leads to a more dense sampling close to the upper edge of the ternary diagram.
    </figcaption>
    </font>
</figure>

<div class="paragraph"><p><br>
<br></p></div>

<figure>
    <p align="center">
    <img src="https://github.com/julemai/PieShareDistribution/wiki/images/figure_2.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 2</b>: First row (A-C) shows <i>N+1=3</i> and second row (D-H) shows <i>N+1=5</i> sampled weights (discrete histogram) atop of their according continuous PDF f<sub>N</sub>(w<sub>i</sub>). The number of samples drawn is <i>M=10,000</i> in both cases.
    </figcaption>
    </font>
</figure>

<div class="paragraph"><p><br>
<br></p></div>

<figure>
    <p align="center">
    <img src="https://github.com/julemai/PieShareDistribution/wiki/images/figure_3.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 3</b>: The mean absolute error (MAE) of the sampled distribution of the weights w<sub>i</sub> are shown for <i>N+1=3</i> (A-C) and <i>N+1=5</i> (D-H) weights drawing different numbers of samples <i>M</i>. The boxplots are derived by performing <I>N<sub>repl</sub>=100</i> independent sampling experiments where each time <i>M</i> samples of <i>N+1</i> weights have been drawn and compared to the analytical PDF f<sub>N</sub>(w<sub>i</sub>).
    </figcaption>
    </font>
</figure>