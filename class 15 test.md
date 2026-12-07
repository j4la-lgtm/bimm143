# Class 15: Using AWS Instances
Julie La

Nano is a simple text editor. Some key UNIX commands include

- pwd: Print Working Dir (where are we)
- cd: Change Directory (move around)
- ls: list files in current Dir
- mkdir: Make a new Dir (new folder)
- less: Pager to display/read txt files (q to exit)
- rm: ReMove, i.e. delete BE CAREFUL!!!

> Q. Can you list out all PDF files in your Downloads?

ls ~/Downloads/\*.pdf

> Q. Can I create a new dir in my ~/Downloads dir called pdfs

mkdir ~/Downloads/pdfs

> Q. Can I move all my Downloads pdf files to my new pdfs dir? (i.e tidy
> up all my PDF files…)

Change the permissions on our AWS keyfile:

chmod 400 “~/Downloads/bimm143_j4la.pem”

KEY=“/c/Users/julil/Downloads/bimm143_j4la.pem”

SERVER=ubuntu@ec2-35-85-227-59.us-west-2.compute.amazonaws.com
KEY=“/c/Users/julil/Downloads/bimm143_j4la.pem”
SERVER=ubuntu@ec2-34-209-220-111.us-west-2.compute.amazonaws.com

Connect to remote machine ssh -i \$KEY \$SERVER

scp -i \$KEY \$SERVER:

## Inspect Sequences

> Q1. What does the star character accomplish in gunzip \*.faa.gz
> command here? Ask Barry, or your class neighbor, if you are not sure!

Wild card, matches anything…

> Q2. How many sequences are in this mouse.1.protein.faa file? Hint: Try
> using grep to figure this out…

57055

> Q3. What happens if you run the above head command without the \>
> mm-first.fa part?

It prints it out onto the terminal.

> Q4. What happens if you were to use two ‘\>’ symbols (i.e. \>\>
> mm-first.fa)?

It keeps the previous lines from \>mm-first.fa but also prints
additional ones at the bottom.

## Running command line BLAST + more BLAST jobs

> Q5. How would you determine how many sequences are in the mm-second.fa
> file?

I would determine how many sequences by doing grep-c “\>” mm-second.fa ,
in which, I got 95 sequences.

## Analyze your results in R

> Q6. From reading your results into R how many alignments did we
> generate statistics for in total? Tip: Useful functions here will
> include read.delim() and colnames() to set the missing column names.
> Our TSV file has no header line, so we need header=FALSE (what happens
> to the first alignment if you leave this out?).

We generated statistics for 52447 alignments. If we left the
“header=FALSE” out, we would lose the first alignment, and when using
nrow(res), it would tell us we have 52446 alignments instead of 52447.

``` r
"mm-second.x.zebrafish.tsv"
```

    [1] "mm-second.x.zebrafish.tsv"

``` r
res <- read.delim("mm-second.x.zebrafish.tsv", header=FALSE)

# Set the colnames
colnames(res) <- c("qseqid", "sseqid", "pident",
                   "length", "mismatch", "gapopen",
                   "qstart", "qend", "sstart",
                   "send", "evalue", "bitscore")
head(res)
```

           qseqid         sseqid pident length mismatch gapopen qstart qend sstart
    1 NP_034603.2 XP_002663941.1 44.444     90       46       1    644  733    295
    2 NP_034603.2 XP_021335885.1 41.667     96       46       2    644  733    295
    3 NP_034603.2 XP_087079376.1 33.333     90       33       2    644  733    295
    4 NP_036084.2 XP_073785644.1 24.265    136       97       1     87  216     18
    5 NP_036084.2 NP_001032795.1 23.392    171      124       2     52  216     53
    6 NP_036084.2 NP_001032763.1 26.573    143       98       3     87  224     87
      send   evalue bitscore
    1  380 4.71e-20     94.4
    2  386 3.44e-18     88.6
    3  357 5.03e-11     66.2
    4  153 1.72e-07     50.4
    5  222 1.74e-07     51.6
    6  227 1.83e-06     48.5

``` r
nrow(res)
```

    [1] 52447

> Q7. Using the ggplot2 package make a histogram of the bitscore values.
> What do you notice here? Recall that larger bitscores are better. What
> are the 6 number summary statistics of these bitscore values?

We notice that the bitscores especially around the 200-300 range have
the highest frequencies (one even exceeding 15,000 hits), while the
bitscores from the 0-100 range and beyond 400 have the lowest
frequencies. Much of the data is clustered in the lower bitscores
values. The 6 number summary statistics of these bitscore values are
minimum: 26.2, 1st quartile: 184,0, median: 225.0, mean: 223.3, 3rd
quartile: 266.0, and maximum: 897.0.

``` r
summary(res$bitscore)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
       26.2   184.0   225.0   223.3   266.0   897.0 

``` r
library(ggplot2)
hist(res$bitscore)
```

![](class-15-test_files/figure-commonmark/unnamed-chunk-5-1.png)

> Q8. From a new plot determine if there is a straightforward
> relationship between percent identity (pident) and bitscore (bitscore)
> for the alignments we generated (i.e. a plot of pident vs bitscore)?

No, there isn’t a straightforward relationship seen from the graph, as
bitscores consider both percent identity as well as alignment length.

``` r
ggplot(res) + aes(pident, bitscore)+
geom_point(alpha=0.2)
```

![](class-15-test_files/figure-commonmark/unnamed-chunk-6-1.png)

> Q9. Finally, generate the following plot with associated trend line?
> Hint: The “alignment length” is in the length column. You could also
> estimate it from qend - qstart; why are these two not quite the same?

The two aren’t quite the same as we see more spread when using
qend-qstart along with smaller values on the x-axis. With
pident\*length, we have a more detailed and linear relationship between
bitscore.

``` r
ggplot(res) + aes(x=pident*length,y=bitscore) + 
geom_point(alpha=0.2) + geom_smooth(method="lm", col="red")
```

    `geom_smooth()` using formula = 'y ~ x'

![](class-15-test_files/figure-commonmark/unnamed-chunk-7-1.png)

``` r
ggplot(res) + aes(x=qend-qstart, y=bitscore) +
geom_point(alpha=0.2) + geom_smooth(method="lm", col="red")
```

    `geom_smooth()` using formula = 'y ~ x'

![](class-15-test_files/figure-commonmark/unnamed-chunk-8-1.png)

> Q10. Can you generate a similar plot with -log(evalue) on the y-axis?
> Why do we typically work with -log values in this case? Note that an
> E-value of exactly 0 gives Inf here, so those points will be dropped
> from your plot.

We do this to see a more linear relationship and to more clearly
recognize statistically significant values. Flipping the y axis also
helps as the trend line and data points are from an increasing
viewpoint, making them easier to read.

``` r
ggplot(res) + aes(x=pident*length,y=-log(evalue)) + 
geom_point(alpha=0.2) + geom_smooth(method="lm", col="red")
```

    `geom_smooth()` using formula = 'y ~ x'

    Warning: Removed 284 rows containing non-finite outside the scale range
    (`stat_smooth()`).

![](class-15-test_files/figure-commonmark/unnamed-chunk-9-1.png)
