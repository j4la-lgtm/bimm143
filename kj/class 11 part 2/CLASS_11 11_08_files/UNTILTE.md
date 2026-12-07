# HW Class17 Pt.2 (Population analysis)


``` r
expr <- read.table("rs8067378_ENSG00000172057.6.txt")
head(expr)
```

       sample geno      exp
    1 HG00367  A/G 28.96038
    2 NA20768  A/G 20.24449
    3 HG00361  A/A 31.32628
    4 HG00135  A/A 34.11169
    5 NA18870  G/G 18.25141
    6 NA11993  A/A 32.89721

``` r
nrow(expr)
```

    [1] 462

``` r
summary(expr)
```

           sample           geno          exp        
     Length   :462   Length   :462   Min.   : 6.675  
     N.unique :462   N.unique :  3   1st Qu.:20.004  
     N.blank  :  0   N.blank  :  0   Median :25.116  
     Min.nchar:  7   Min.nchar:  3   Mean   :25.640  
     Max.nchar:  7   Max.nchar:  3   3rd Qu.:30.779  
                                     Max.   :51.518  

> Q13: Read this file into R and determine the sample size for each
> genotype and their corresponding median expression levels for each of
> these genotypes. Hint: The read.table(), summary() and boxplot()
> functions will likely be useful here. There is an example R script
> online to be used ONLY if you are struggling in vein. Note that you
> can find the medium value from saving the output of the boxplot()
> function to an R object and examining this object. There is also the
> medium() and summary() function that you can use to check your
> understanding.

The sample size for each genotype is 108 for A/A, 233 for A/G, and 121
for G/G.The median value for A/A is 31.24847, the median value for A/G
is 25.06486 and the median value for G/G is 20.07363.

``` r
expr <- read.table("rs8067378_ENSG00000172057.6.txt")
head(expr)
```

       sample geno      exp
    1 HG00367  A/G 28.96038
    2 NA20768  A/G 20.24449
    3 HG00361  A/A 31.32628
    4 HG00135  A/A 34.11169
    5 NA18870  G/G 18.25141
    6 NA11993  A/A 32.89721

``` r
table(expr$geno)
```

    A/A A/G G/G 
    108 233 121 

``` r
library(dplyr)
```

    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

``` r
expr %>%
  group_by(geno) %>% 
  summarize(median(exp))
```

    # A tibble: 3 × 2
      geno  `median(exp)`
      <chr>         <dbl>
    1 A/A            31.2
    2 A/G            25.1
    3 G/G            20.1

> Q14: Generate a boxplot with a box per genotype, what could you infer
> from the relative expression value between A/A and G/G displayed in
> this plot? Does the SNP effect the expression of ORMDL3? Hint: An
> example boxplot is provided overleaf – yours does not need to be as
> polished as this one.

We see that the expression value of G/G is lower compared to the other
genes, especially A/A, where A/A is associated with higher expression of
ORMDL3. On the other hand, A/G falls in the middle. The SNP does affect
the expression of ORMDL3 as a G/G in this particular location seems to
correlate with reduced expression of ORMDL3.

``` r
library(ggplot2)
boxplot <- ggplot(expr) + aes(x=geno,y=exp, fill=geno) +
  geom_boxplot()
boxplot
```

![](UNTILTE_files/figure-commonmark/unnamed-chunk-7-1.png)
