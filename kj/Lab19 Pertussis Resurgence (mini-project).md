# Lab19 Pertussis Resurgence (mini-project)


## Investigating pertussis cases by year

``` r
cdc <- read.csv("pertussis.csv")
cdc$Cases <- as.numeric(gsub(",", "", cdc$Cases))
head(cdc)
```

      Year  Cases    Status
    1 1922 107473 Finalized
    2 1923 164191 Finalized
    3 1924 165418 Finalized
    4 1925 152003 Finalized
    5 1926 202210 Finalized
    6 1927 181411 Finalized

> Q1. Using either the archival file (pertussis.csv) or the most recent
> data on the NNDSS assign the CDC pertussis case number data to a data
> frame called cdc and use ggplot to make a plot of cases numbers over
> time. To this plot add a line for the introduction of the first
> pertussis vaccine in 1946. You can use the geom_vline() function to
> add this line. See example below.

``` r
library(ggplot2)
ggplot(cdc) +
  aes(x=Year,y=Cases) +
    geom_line() + geom_point() +
  geom_vline(xintercept=1946, col="blue", linetype="dashed") +
  scale_y_continuous(labels = scales::label_comma()) +
  labs(title= "Pertussis Cases by Year 1922-2025", y="Number of cases", x="Year")
```

![](Lab19-Pertussis-Resurgence--mini-project-_files/figure-commonmark/unnamed-chunk-2-1.png)

> Q2. Using the ggplot geom_vline() function add lines to your previous
> plot for the 1992 switch to the aP vaccine (DTaP), along with the
> roll-out of “booster shots” in 2005 (Tdap). You can also add a line
> for your birthday or any other notable event that you think might be
> relevant. See example in the hint below. What do you notice about case
> numbers around these events?

We notice that case numbers around these events have decreased
significantly compared to the previous years, where in 1992, there is
only a several thousand cases. However observing the years 1992 to 2005,
there is an increase shown, jumping to 25,000 cases but it is still far
from the number of cases in 1946 and earlier years. Also, after the
vaccine in 2005, the number of cases increase again. At some years,
these cases reach almost 50,000, but other years, there is a decrease,
showing this mixed trend of increased and decreased cases each year.

``` r
ggplot(cdc) +
  aes(x=Year,y=Cases) +
    geom_line() + geom_point() +
  geom_vline(xintercept=1946, col="blue", linetype="dashed") + 
  annotate("text", x=1952.5, col="blue", y=265629, label= "wP(1946)") +
  geom_vline(xintercept=1992, col="red", linetype="dashed") +
  annotate("text",x=1998,col="red", y=265629, label= "aP(1992)") + 
  geom_vline(xintercept=2005, col="darkgreen",linetype="dashed") +
  annotate("text",x=2011,col="darkgreen", y=265629, label= "ap(2005)")+ 
  scale_y_continuous(labels = scales::label_comma()) +
  labs(title= "Pertussis Cases by Year 1922-2025", 
       y="Number of cases", x="Year")
```

![](Lab19-Pertussis-Resurgence--mini-project-_files/figure-commonmark/unnamed-chunk-3-1.png)

> Q3. Describe in your own words what happened after the introduction of
> the aP vaccine? Do you have a possible explanation for the observed
> trend? Discuss this with your classmates and/or instructor.

After the introduction of the aP vaccine, the number of cases begin to
rise again. A possible explanation for the observed trend could be the
bacteria mutating over time and evolving immunity from the vaccine, or
maybe the vaccine wasn’t targeting the right bacteria in the first
place.

``` r
library(jsonlite)
```

``` r
subject <- read_json("https://www.cmi-pb.org/api/subject", simplifyVector = TRUE) 
head(subject, 3)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          2          wP         Female Not Hispanic or Latino White
    3          3          wP         Female                Unknown White
      year_of_birth date_of_boost      dataset
    1    1986-01-01    2016-09-12 2020_dataset
    2    1968-01-01    2019-01-28 2020_dataset
    3    1983-01-01    2016-10-10 2020_dataset

> Q4. How many aP and wP infancy vaccinated subjects are in the dataset?

There are 87 aP and 85 wP infancy vaccinated subjects in the dataset.

``` r
table(subject$infancy_vac)
```

    aP wP 
    87 85 

> Q5. How many Male and Female subjects/patients are in the dataset?

There are 112 female and 60 male subjects/patients in this dataset.

``` r
table(subject$biological_sex)
```

    Female   Male 
       112     60 

> Q6. What is the breakdown of race and biological sex (e.g. number of
> Asian females, White males etc…)?

There is 1 American Indian/Alaska Native male, 32 Asian females, 12
Asian males, 2 black or African American females, 3 black or African
American males, 15 females that are more than one race, 4 males that are
more than one race, 1 native Hawaiian or other Pacific Islander female,
1 native Hawaiian or other Pacific Islander male, 14 females that have
an unknown or not reported race, 7 unknown males with an unknown or not
reported race, 48 white females, and 32 white males.

``` r
table(subject$race, subject$biological_sex)
```

                                               
                                                Female Male
      American Indian/Alaska Native                  0    1
      Asian                                         32   12
      Black or African American                      2    3
      More Than One Race                            15    4
      Native Hawaiian or Other Pacific Islander      1    1
      Unknown or Not Reported                       14    7
      White                                         48   32

``` r
# Complete the API URLs...
specimen <- read_json("https://www.cmi-pb.org/api/v5_1/specimen", simplifyVector = TRUE) 
titer <- read_json("https://www.cmi-pb.org/api/v5_1/plasma_ab_titer", simplifyVector = TRUE) 
```

``` r
library(dplyr)
```

    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

``` r
meta <- inner_join(specimen,subject, by="subject_id", keep=TRUE)
dim(meta)
```

    [1] 1503   14

``` r
head(meta)
```

      specimen_id subject_id.x actual_day_relative_to_boost
    1           1            1                           -3
    2           2            1                            1
    3           3            1                            3
    4           4            1                            7
    5           5            1                           11
    6           6            1                           32
      planned_day_relative_to_boost specimen_type visit subject_id.y infancy_vac
    1                             0         Blood     1            1          wP
    2                             1         Blood     2            1          wP
    3                             3         Blood     3            1          wP
    4                             7         Blood     4            1          wP
    5                            14         Blood     5            1          wP
    6                            30         Blood     6            1          wP
      biological_sex              ethnicity  race year_of_birth date_of_boost
    1         Female Not Hispanic or Latino White    1986-01-01    2016-09-12
    2         Female Not Hispanic or Latino White    1986-01-01    2016-09-12
    3         Female Not Hispanic or Latino White    1986-01-01    2016-09-12
    4         Female Not Hispanic or Latino White    1986-01-01    2016-09-12
    5         Female Not Hispanic or Latino White    1986-01-01    2016-09-12
    6         Female Not Hispanic or Latino White    1986-01-01    2016-09-12
           dataset
    1 2020_dataset
    2 2020_dataset
    3 2020_dataset
    4 2020_dataset
    5 2020_dataset
    6 2020_dataset

> Q11. Now using the same procedure join meta with titer data so we can
> further analyze this data in terms of time of visit aP/wP, male/female
> etc.

``` r
abdata <- inner_join(titer, meta)
```

    Joining with `by = join_by(specimen_id)`

``` r
dim(abdata)
```

    [1] 61956    21

``` r
head(abdata)
```

      specimen_id isotype is_antigen_specific antigen        MFI MFI_normalised
    1           1     IgE               FALSE   Total 1110.21154       2.493425
    2           1     IgE               FALSE   Total 2708.91616       2.493425
    3           1     IgG                TRUE      PT   68.56614       3.736992
    4           1     IgG                TRUE     PRN  332.12718       2.602350
    5           1     IgG                TRUE     FHA 1887.12263      34.050956
    6           1     IgE                TRUE     ACT    0.10000       1.000000
       unit lower_limit_of_detection subject_id.x actual_day_relative_to_boost
    1 UG/ML                 2.096133            1                           -3
    2 IU/ML                29.170000            1                           -3
    3 IU/ML                 0.530000            1                           -3
    4 IU/ML                 6.205949            1                           -3
    5 IU/ML                 4.679535            1                           -3
    6 IU/ML                 2.816431            1                           -3
      planned_day_relative_to_boost specimen_type visit subject_id.y infancy_vac
    1                             0         Blood     1            1          wP
    2                             0         Blood     1            1          wP
    3                             0         Blood     1            1          wP
    4                             0         Blood     1            1          wP
    5                             0         Blood     1            1          wP
    6                             0         Blood     1            1          wP
      biological_sex              ethnicity  race year_of_birth date_of_boost
    1         Female Not Hispanic or Latino White    1986-01-01    2016-09-12
    2         Female Not Hispanic or Latino White    1986-01-01    2016-09-12
    3         Female Not Hispanic or Latino White    1986-01-01    2016-09-12
    4         Female Not Hispanic or Latino White    1986-01-01    2016-09-12
    5         Female Not Hispanic or Latino White    1986-01-01    2016-09-12
    6         Female Not Hispanic or Latino White    1986-01-01    2016-09-12
           dataset
    1 2020_dataset
    2 2020_dataset
    3 2020_dataset
    4 2020_dataset
    5 2020_dataset
    6 2020_dataset

> Q11. How many specimens (i.e. entries in abdata) do we have for each
> isotype?

There are 6698 specimens for IgE, 7265 specimens for IgG, 11993
specimens for IgG1, 12000 specimens for IgG2, 12000 specimens for IgG3,
and 12000 specimens for IgG4.

``` r
table(abdata$isotype)
```

      IgE   IgG  IgG1  IgG2  IgG3  IgG4 
     6698  7265 11993 12000 12000 12000 

``` r
igg <- abdata |> filter(isotype == "IgG")
head(igg)
```

      specimen_id isotype is_antigen_specific antigen        MFI MFI_normalised
    1           1     IgG                TRUE      PT   68.56614       3.736992
    2           1     IgG                TRUE     PRN  332.12718       2.602350
    3           1     IgG                TRUE     FHA 1887.12263      34.050956
    4          19     IgG                TRUE      PT   20.11607       1.096366
    5          19     IgG                TRUE     PRN  976.67419       7.652635
    6          19     IgG                TRUE     FHA   60.76626       1.096457
       unit lower_limit_of_detection subject_id.x actual_day_relative_to_boost
    1 IU/ML                 0.530000            1                           -3
    2 IU/ML                 6.205949            1                           -3
    3 IU/ML                 4.679535            1                           -3
    4 IU/ML                 0.530000            3                           -3
    5 IU/ML                 6.205949            3                           -3
    6 IU/ML                 4.679535            3                           -3
      planned_day_relative_to_boost specimen_type visit subject_id.y infancy_vac
    1                             0         Blood     1            1          wP
    2                             0         Blood     1            1          wP
    3                             0         Blood     1            1          wP
    4                             0         Blood     1            3          wP
    5                             0         Blood     1            3          wP
    6                             0         Blood     1            3          wP
      biological_sex              ethnicity  race year_of_birth date_of_boost
    1         Female Not Hispanic or Latino White    1986-01-01    2016-09-12
    2         Female Not Hispanic or Latino White    1986-01-01    2016-09-12
    3         Female Not Hispanic or Latino White    1986-01-01    2016-09-12
    4         Female                Unknown White    1983-01-01    2016-10-10
    5         Female                Unknown White    1983-01-01    2016-10-10
    6         Female                Unknown White    1983-01-01    2016-10-10
           dataset
    1 2020_dataset
    2 2020_dataset
    3 2020_dataset
    4 2020_dataset
    5 2020_dataset
    6 2020_dataset

> Q12. What are the different \$dataset values in abdata and what do you
> notice about the number of rows for the most “recent” dataset?

The different \$dataset values in abdata are 31520 in the 2020_dataset,
8085 in the 2021_dataset, 7301 in the 2022_dataset, 15050 in the
2023_dataset. The number of rows for the most “recent” dataset is almost
half the number of rows in the 2020_dataset. It is also a bit more than
a double of number of rows from the 2022 dataset which had 7301 rows.

``` r
table(abdata$dataset)
```

    2020_dataset 2021_dataset 2022_dataset 2023_dataset 
           31520         8085         7301        15050 

> Q13. Complete the following code to make a summary boxplot of Ab titer
> levels (MFI) for all antigens:

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen) +
  geom_boxplot()
```

![](Lab19-Pertussis-Resurgence--mini-project-_files/figure-commonmark/unnamed-chunk-16-1.png)

> Q14. What antigens show differences in the level of IgG antibody
> titers recognizing them over time? Why these and not others? To help
> address this question you can modify your simple boxplot code above to
> facet by visit (i.e. a proxy for the time of sample collection) and
> limit the x-axis to 0-75 MFI units.

The antigens that show differences in the level of IgG antibody titers
are PT, PRN, FIM2/3M, and FHA. The other three (TT, OVA, and DT) show
very little difference. The OVA one did not show much difference as it
probably wasn’t used in the vaccine, while the other ones are in the
vaccine.

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen) +
  geom_boxplot() +
    xlim(0,75) +
  facet_wrap(vars(visit), nrow=2)
```

    Warning: Removed 5 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](Lab19-Pertussis-Resurgence--mini-project-_files/figure-commonmark/unnamed-chunk-17-1.png)
