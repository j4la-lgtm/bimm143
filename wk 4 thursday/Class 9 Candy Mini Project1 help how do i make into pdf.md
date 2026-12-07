# Class 9: Candy Mini Project
Julie La

## Importing Candy Data

``` r
url <- "https://raw.githubusercontent.com/fivethirtyeight/data/master/candy-power-ranking/candy-data.csv"
candy <- read.csv(url)

head(candy)
```

      competitorname chocolate fruity caramel peanutyalmondy nougat
    1      100 Grand         1      0       1              0      0
    2   3 Musketeers         1      0       0              0      1
    3       One dime         0      0       0              0      0
    4    One quarter         0      0       0              0      0
    5      Air Heads         0      1       0              0      0
    6     Almond Joy         1      0       0              1      0
      crispedricewafer hard bar pluribus sugarpercent pricepercent winpercent
    1                1    0   1        0        0.732        0.860   66.97173
    2                0    0   1        0        0.604        0.511   67.60294
    3                0    0   0        0        0.011        0.116   32.26109
    4                0    0   0        0        0.011        0.511   46.11650
    5                0    0   0        0        0.906        0.511   52.34146
    6                0    0   1        0        0.465        0.767   50.34755

## What is in the dataset?

> Q1. How many different candy types are in this dataset?

There are 85 types of candy.

``` r
nrow(candy)
```

    [1] 85

> Q2. How many fruity candy types are in the dataset?

There are 38 fruity candy types.

``` r
sum(candy$fruity == 1)
```

    [1] 38

## What is your favorite candy?

``` r
candy <- read.csv(url)
rownames(candy) <- candy$competitorname

candy["Twix", ]$winpercent
```

    [1] 81.64291

``` r
library(dplyr)
```

    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

``` r
candy |> 
  filter(row.names(candy)=="Twix") |> 
  select(winpercent)
```

         winpercent
    Twix   81.64291

> Q3. What is your favorite candy (other than Twix) in the dataset and
> what is it’s winpercent value?

My favorite candy in the dataset is M&M’s. It’s winpercent value is
66.57458.

``` r
library(dplyr)

candy |> 
  filter(row.names(candy)=="M&M's") |> 
  select(winpercent)
```

          winpercent
    M&M's   66.57458

> Q4. What is the winpercent value for “Kit Kat”?

The winpercent value for “Kit Kat” is 76.7686.

``` r
library(dplyr)

candy |> 
  filter(row.names(candy)=="Kit Kat") |> 
  select(winpercent)
```

            winpercent
    Kit Kat    76.7686

> Q5. What is the winpercent value for “Tootsie Roll Snack Bars”?

The winpercent value for “Tootsie Roll Snack Bars” is 49.6535.

``` r
library(dplyr)

candy |> 
  filter(row.names(candy)=="Tootsie Roll Snack Bars") |> 
  select(winpercent)
```

                            winpercent
    Tootsie Roll Snack Bars    49.6535

``` r
library("skimr")
skim(candy)
```

|                                                  |       |
|:-------------------------------------------------|:------|
| Name                                             | candy |
| Number of rows                                   | 85    |
| Number of columns                                | 13    |
| \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_   |       |
| Column type frequency:                           |       |
| character                                        | 1     |
| numeric                                          | 12    |
| \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |       |
| Group variables                                  | None  |

Data summary

**Variable type: character**

| skim_variable  | n_missing | complete_rate | min | max | empty | n_unique | whitespace |
|:---------------|----------:|--------------:|----:|----:|------:|---------:|-----------:|
| competitorname |         0 |             1 |   4 |  27 |     0 |       85 |          0 |

**Variable type: numeric**

| skim_variable | n_missing | complete_rate | mean | sd | p0 | p25 | p50 | p75 | p100 | hist |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---|
| chocolate | 0 | 1 | 0.44 | 0.50 | 0.00 | 0.00 | 0.00 | 1.00 | 1.00 | ▇▁▁▁▆ |
| fruity | 0 | 1 | 0.45 | 0.50 | 0.00 | 0.00 | 0.00 | 1.00 | 1.00 | ▇▁▁▁▆ |
| caramel | 0 | 1 | 0.16 | 0.37 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| peanutyalmondy | 0 | 1 | 0.16 | 0.37 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| nougat | 0 | 1 | 0.08 | 0.28 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▁ |
| crispedricewafer | 0 | 1 | 0.08 | 0.28 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▁ |
| hard | 0 | 1 | 0.18 | 0.38 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| bar | 0 | 1 | 0.25 | 0.43 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| pluribus | 0 | 1 | 0.52 | 0.50 | 0.00 | 0.00 | 1.00 | 1.00 | 1.00 | ▇▁▁▁▇ |
| sugarpercent | 0 | 1 | 0.48 | 0.28 | 0.01 | 0.22 | 0.47 | 0.73 | 0.99 | ▇▇▇▇▆ |
| pricepercent | 0 | 1 | 0.47 | 0.29 | 0.01 | 0.26 | 0.47 | 0.65 | 0.98 | ▇▇▇▇▆ |
| winpercent | 0 | 1 | 50.32 | 14.71 | 22.45 | 39.14 | 47.83 | 59.86 | 84.18 | ▃▇▆▅▂ |

> Q6. Is there any variable/column that looks to be on a different scale
> to the majority of the other columns in the dataset?

Yes the winpercent seems to be a different scale compared to the
majority of the other columns in the dataset.

> Q7. What do you think a zero and one represent for the
> candy\$chocolate column?

One probably means “true” that it does contain chocolate, and 0 probably
means “false”, that it doesn’t contain chocolate.

## Exploratory analysis

> Q8. Plot a histogram of winpercent values using both base R and
> ggplot2.

``` r
candy <- read.csv(url)

hist(candy$winpercent, 
     xlab = "Winpercent values", 
     col = "orange", 
     )
```

![](Class-9-Candy-Mini-Project1-help-how-do-i-make-into-pdf_files/figure-commonmark/unnamed-chunk-10-1.png)

``` r
candy <- read.csv(url)
library(ggplot2)
ggplot(candy) +
aes(x = winpercent) +
geom_histogram(bins=30,fill="orange") 
```

![](Class-9-Candy-Mini-Project1-help-how-do-i-make-into-pdf_files/figure-commonmark/unnamed-chunk-11-1.png)

> Q9. Is the distribution of winpercent values symmetrical?

No, it is not symmetrical and this can be seen especially when observing
the histogram from base R. It seems to have a kind of right-skewed
distribution.

> Q10. Is the center of the distribution above or below 50%?

The center of the distribution is below 50%.

> Q11. On average is chocolate candy higher or lower ranked than fruit
> candy?

The average for chocolate candy (60.92153) is higher ranked than fruit
candy (44.11974).

``` r
mean(candy$winpercent[as.logical(candy$chocolate)])
```

    [1] 60.92153

``` r
mean(candy$winpercent[as.logical(candy$fruity)])
```

    [1] 44.11974

``` r
median(candy$winpercent)
```

    [1] 47.82975

``` r
mean(candy$winpercent)
```

    [1] 50.31676

> Q12. Is this difference statistically significant?

Yes, this difference is statisically significant and we can tell from
the p-value, 2.871e-08, which is less than 0.05.

``` r
chocolate <- (candy$winpercent[as.logical(candy$chocolate)])
fruity <- (candy$winpercent[as.logical(candy$fruity)])

t.test(chocolate, fruity)
```

        Welch Two Sample t-test

    data:  chocolate and fruity
    t = 6.2582, df = 68.882, p-value = 2.871e-08
    alternative hypothesis: true difference in means is not equal to 0
    95 percent confidence interval:
     11.44563 22.15795
    sample estimates:
    mean of x mean of y 
     60.92153  44.11974 

## Overall Candy Rankings

> Q13. What are the five least liked candy types in this set?

The five least liked candy types in this set are Nik L Nip, Boston Baked
Beans, Chiclets, Super Bubble, and Jawbusters.

``` r
head(candy[order(candy$winpercent),], n=5)
```

           competitorname chocolate fruity caramel peanutyalmondy nougat
    45          Nik L Nip         0      1       0              0      0
    8  Boston Baked Beans         0      0       0              1      0
    13           Chiclets         0      1       0              0      0
    73       Super Bubble         0      1       0              0      0
    27         Jawbusters         0      1       0              0      0
       crispedricewafer hard bar pluribus sugarpercent pricepercent winpercent
    45                0    0   0        1        0.197        0.976   22.44534
    8                 0    0   0        1        0.313        0.511   23.41782
    13                0    0   0        1        0.046        0.325   24.52499
    73                0    0   0        0        0.162        0.116   27.30386
    27                0    1   0        1        0.093        0.511   28.12744

``` r
candy |> arrange(winpercent) |> head(5)
```

          competitorname chocolate fruity caramel peanutyalmondy nougat
    1          Nik L Nip         0      1       0              0      0
    2 Boston Baked Beans         0      0       0              1      0
    3           Chiclets         0      1       0              0      0
    4       Super Bubble         0      1       0              0      0
    5         Jawbusters         0      1       0              0      0
      crispedricewafer hard bar pluribus sugarpercent pricepercent winpercent
    1                0    0   0        1        0.197        0.976   22.44534
    2                0    0   0        1        0.313        0.511   23.41782
    3                0    0   0        1        0.046        0.325   24.52499
    4                0    0   0        0        0.162        0.116   27.30386
    5                0    1   0        1        0.093        0.511   28.12744

> Q14. What are the top 5 all time favorite candy types out of this set?

The top 5 all time favorite candy types out of this set are Snickers,
Kit Kat, Twix, Reese’s Minatures, and Reese’s Peanut Butter cup.

``` r
candy |> arrange(winpercent) |> tail(5)
```

                  competitorname chocolate fruity caramel peanutyalmondy nougat
    81                  Snickers         1      0       1              1      1
    82                   Kit Kat         1      0       0              0      0
    83                      Twix         1      0       1              0      0
    84        Reese's Miniatures         1      0       0              1      0
    85 Reese's Peanut Butter cup         1      0       0              1      0
       crispedricewafer hard bar pluribus sugarpercent pricepercent winpercent
    81                0    0   1        0        0.546        0.651   76.67378
    82                1    0   1        0        0.313        0.511   76.76860
    83                1    0   1        0        0.546        0.906   81.64291
    84                0    0   0        0        0.034        0.279   81.86626
    85                0    0   0        0        0.720        0.651   84.18029

> Q15. Make a first barplot of candy ranking based on winpercent values.

``` r
library(ggplot2)

ggplot(candy) + 
  aes(x = winpercent, y = competitorname, rownames(candy)) +
  geom_col() 
```

![](Class-9-Candy-Mini-Project1-help-how-do-i-make-into-pdf_files/figure-commonmark/unnamed-chunk-20-1.png)

> Q16. This is quite ugly, use the reorder() function to get the bars
> sorted by winpercent?

``` r
library(ggplot2)

ggplot(candy) + 
  aes(x = winpercent, y = reorder(competitorname, winpercent)) +
  geom_col()
```

![](Class-9-Candy-Mini-Project1-help-how-do-i-make-into-pdf_files/figure-commonmark/unnamed-chunk-21-1.png)

``` r
my_cols=rep("black", nrow(candy))
my_cols[as.logical(candy$chocolate)] = "chocolate"
my_cols[as.logical(candy$bar)] = "brown"
my_cols[as.logical(candy$fruity)] = "red"
ggplot(candy) + 
  aes(x = winpercent, y = reorder(competitorname, winpercent))+
  geom_col(fill=my_cols) +
  ylab("")
```

![](Class-9-Candy-Mini-Project1-help-how-do-i-make-into-pdf_files/figure-commonmark/unnamed-chunk-22-1.png)

``` r
my_cols=rep("black", nrow(candy))
my_cols[as.logical(candy$chocolate)] = "chocolate"
my_cols[as.logical(candy$bar)] = "brown"
my_cols[as.logical(candy$fruity)] = "red"
ggplot(candy) + 
  aes(x = winpercent, y = reorder(competitorname, winpercent))+
  geom_col(col=my_cols) +
  ylab("")
```

![](Class-9-Candy-Mini-Project1-help-how-do-i-make-into-pdf_files/figure-commonmark/unnamed-chunk-23-1.png)

> Q17. What is the worst ranked chocolate candy?

Based on the barplot using fill=my_cols, we see that the worst ranked
chocolate candy is Sixlets.

> Q18. What is the best ranked fruity candy?

The best ranked fruity candy is Starburst.

## Taking a look at pricepercent

``` r
rownames(candy) <- candy[, 1]
ord <- order(candy$pricepercent, decreasing = TRUE)
head( candy[ord,c(11,12)], n=5 )
```

                             sugarpercent pricepercent
    Nik L Nip                       0.197        0.976
    Nestle Smarties                 0.267        0.976
    Ring pop                        0.732        0.965
    Hershey's Krackel               0.430        0.918
    Hershey's Milk Chocolate        0.430        0.918

``` r
library(ggrepel)

# How about a plot of win vs price
ggplot(candy) +
  aes(x=winpercent, y=pricepercent, label=rownames(candy)) +
  geom_point(col=my_cols) + 
  geom_text_repel(col=my_cols, size=3.3, max.overlaps = 5)
```

![](Class-9-Candy-Mini-Project1-help-how-do-i-make-into-pdf_files/figure-commonmark/unnamed-chunk-25-1.png)

> Q19. Which candy type is the highest ranked in terms of winpercent for
> the least money - i.e. offers the most bang for your buck?

The candy type that is the highest ranked in terms of winpercent for the
least money would be Reese’s Miniatures.

> Q20. What are the top 5 most expensive candy types in the dataset and
> of these which is the least popular?

The top 5 most expensive candy types are Nik L Nip, Nestle Smarties,
Ring Pop, Hershey’s Krackel, and Hershey’s Milk Chocolate.

``` r
ord <- order(candy$pricepercent, decreasing = TRUE)
head( candy[ord,c(11,12)], n=5 )
```

                             sugarpercent pricepercent
    Nik L Nip                       0.197        0.976
    Nestle Smarties                 0.267        0.976
    Ring pop                        0.732        0.965
    Hershey's Krackel               0.430        0.918
    Hershey's Milk Chocolate        0.430        0.918

``` r
library(dplyr)
candy |>
  arrange(-pricepercent) |> 
  select(pricepercent, winpercent) |> 
  head(n=5)
```

                             pricepercent winpercent
    Nik L Nip                       0.976   22.44534
    Nestle Smarties                 0.976   37.88719
    Ring pop                        0.965   35.29076
    Hershey's Krackel               0.918   62.28448
    Hershey's Milk Chocolate        0.918   56.49050

``` r
ggplot(candy) +
  aes(pricepercent, reorder(rownames(candy), pricepercent)) +
  geom_segment(aes(yend = reorder(rownames(candy), pricepercent), 
                   xend = 0), col="gray40") +
    geom_point()
```

![](Class-9-Candy-Mini-Project1-help-how-do-i-make-into-pdf_files/figure-commonmark/unnamed-chunk-28-1.png)

## Exploring the correlation structure

``` r
library(corrplot)
```

    corrplot 0.95 loaded

``` r
cij <- cor(candy[, -1]) 

corrplot(cij)
```

![](Class-9-Candy-Mini-Project1-help-how-do-i-make-into-pdf_files/figure-commonmark/unnamed-chunk-29-1.png)

> Q22. Examining this plot what two variables are anti-correlated
> (i.e. have minus values)?

The two variables that are anti-correlated are chocolate and fruity.

> Q23. Use your corrplot result to make a prediction: which variables do
> you expect will have the largest contributions (i.e. loadings) to PC1
> (i.e., drive the most separation between candies along the first
> principal component)?

The variables that would have the largest contributions to PC1 might be
the chocolate and fruity candies. Other variables might be chocolate
bars and the pluribus candies.

## Principal Component Analysis

``` r
pca <- prcomp(candy[, -1], scale=TRUE)
summary(pca)
```

    Importance of components:
                              PC1    PC2    PC3     PC4    PC5     PC6     PC7
    Standard deviation     2.0788 1.1378 1.1092 1.07533 0.9518 0.81923 0.81530
    Proportion of Variance 0.3601 0.1079 0.1025 0.09636 0.0755 0.05593 0.05539
    Cumulative Proportion  0.3601 0.4680 0.5705 0.66688 0.7424 0.79830 0.85369
                               PC8     PC9    PC10    PC11    PC12
    Standard deviation     0.74530 0.67824 0.62349 0.43974 0.39760
    Proportion of Variance 0.04629 0.03833 0.03239 0.01611 0.01317
    Cumulative Proportion  0.89998 0.93832 0.97071 0.98683 1.00000

``` r
plot(pca$x[,1:2])
```

![](Class-9-Candy-Mini-Project1-help-how-do-i-make-into-pdf_files/figure-commonmark/unnamed-chunk-31-1.png)

``` r
plot(pca$x[,1:2], col=my_cols, pch=16)
```

![](Class-9-Candy-Mini-Project1-help-how-do-i-make-into-pdf_files/figure-commonmark/unnamed-chunk-32-1.png)

``` r
# Make a new data-frame with our PCA results and candy data
my_data <- cbind(candy, pca$x[,1:3])
```

``` r
p <- ggplot(my_data) + 
        aes(x=PC1, y=PC2, 
            size=winpercent/100,  
            text=rownames(my_data),
            label=rownames(my_data)) +
        geom_point(col=my_cols)

p
```

![](Class-9-Candy-Mini-Project1-help-how-do-i-make-into-pdf_files/figure-commonmark/unnamed-chunk-34-1.png)

``` r
library(ggrepel)

p + geom_text_repel(size=3.3, col=my_cols, max.overlaps = 7)  + 
  theme(legend.position = "none") +
  labs(title="Halloween Candy PCA Space",
       subtitle="Colored by type: chocolate bar (dark brown), 
       chocolate other (light brown), 
       fruity (red), other (black)",
       caption="Data from 538")
```

![](Class-9-Candy-Mini-Project1-help-how-do-i-make-into-pdf_files/figure-commonmark/unnamed-chunk-35-1.png)

``` r
library(plotly)
```

    Attaching package: 'plotly'

    The following object is masked from 'package:ggplot2':

        last_plot

    The following object is masked from 'package:stats':

        filter

    The following object is masked from 'package:graphics':

        layout

``` r
ggplotly(p)
```

![](Class-9-Candy-Mini-Project1-help-how-do-i-make-into-pdf_files/figure-commonmark/unnamed-chunk-36-1.png)

> Q24. Complete the code to generate the loadings plot above. What
> original variables are picked up strongly by PC1 in the positive
> direction? Do these make sense to you? Where did you see this
> relationship highlighted previously?

Fruity, pluribus, and hard are picked up strongly by PC1 in the positive
direction. These do make sense to me, especially when we think about
candies like Starburst and Skittles that fulfill this criteria. We saw
this relationship highlighted previously by the corrplot, where we see
this correlation with fruity and pluribus or fruity and hard. However,
as answered in question 22, we also saw this anti-correlation between
fruity and chocolate which is also clearly highlighted in this ggplot
with PC1, with chocolate having a strong negative direction in contrast
to fruity, with a strong positive direction.

``` r
ggplot(pca$rotation) +
aes(x = PC1, y = reorder(rownames(pca$rotation), PC1)) +
geom_col() +
xlab("PC1 Loading Score") +
ylab("") 
```

![](Class-9-Candy-Mini-Project1-help-how-do-i-make-into-pdf_files/figure-commonmark/unnamed-chunk-37-1.png)

## Summary

> Q25. Based on your exploratory analysis, correlation findings, and PCA
> results, what combination of characteristics appears to make a
> “winning” candy? How do these different analyses (visualization,
> correlation, PCA) support or complement each other in reaching this
> conclusion?

A combination of characteristics that appear to make a “winning” candy
would be a chocolate that may be a chocolate bar, nougat, caramel,
peanutyalmondy, and/or a crispedricewafer. These different analyses
support or complement each other in reaching this conclusion as we can
use how the variables are grouped together in PC1, like how all these
characteristics associated with chocolate are within this range of a
negative PC1 loading score. We can also observe the winpercent for the
candies like from question 14 and also the graph comparing winpercent vs
pricepercent or the graph from question 16 that looked at winpercent on
different candies. Here, we had seen the top 5 favorite candies were
Snickers, Kit Kat, Twix, Reese’s Minatures, and Reese’s Peanut Butter
cup, all which are chocolate and share these combination of
characteristics. With the corrplot, we again see correlation between
chocolate and these range of characteristics by observing a positive
value. Chocolate is shown having a positive win percent, whereas fruity
has a negative value for win percent. Our conclusion is further
supported when comparing characteristics specifically grouped with being
a fruity candy versus a chocolate candy and the differences in their
winpercents.
