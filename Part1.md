# proptfilio-pt1
Isabella Chan

``` r
library(tidyverse)
```

    ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ✔ dplyr     1.1.4     ✔ readr     2.1.6
    ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ✔ ggplot2   4.0.1     ✔ tibble    3.3.1
    ✔ lubridate 1.9.4     ✔ tidyr     1.3.2
    ✔ purrr     1.2.1     
    ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ✖ dplyr::filter() masks stats::filter()
    ✖ dplyr::lag()    masks stats::lag()
    ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
library(vegan)
```

    Loading required package: permute

``` r
library(ggpubr)
```

\##bData Description

Identify your data source. \> It is a kelp forest data from the
Partnership for Interdisciplinary Studies of Coastal Oceans (PISCO)
(https://www.piscoweb.org/)
doi:https://doi.org/10.6085/AA/pisco_subtidal.161.2

Describe your data, including variables and data types.

``` r
fish <- read_csv("Data/1_PISCO_Fish_bysite.csv")
```

    Rows: 2545 Columns: 91
    ── Column specification ────────────────────────────────────────────────────────
    Delimiter: ","
    chr  (5): SITE, MPAGroup, site_designation, site_status, MLPA_REGN
    dbl (86): LATITUDE, LONGITUDE, YEAR_MPA, year, fishtrans, fish_CPUN, fish_GN...

    ℹ Use `spec()` to retrieve the full column specification for this data.
    ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
invert <- read_csv("Data/2_PISCO_SwathInvert_bysite.csv")
```

    Rows: 2279 Columns: 84
    ── Column specification ────────────────────────────────────────────────────────
    Delimiter: ","
    chr  (5): SITE, MPAGroup, site_designation, site_status, MLPA_REGN
    dbl (79): LATITUDE, LONGITUDE, YEAR_MPA, year, swathtrans, swath_ANTSOL, swa...

    ℹ Use `spec()` to retrieve the full column specification for this data.
    ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

> 1_PISCO_Fish_bysite.csv includes  
> categorical variables: SITE, MPAGroup, site_designation, site_status,
> MLPA_REGN, YEAR_MPA, year.  
> numeric variables: LATITUDE, LONGITUDE, fishtrans, fish_XXXX (average
> biomass across transects per site per year for different fish
> species)  
> 2_PISCO_SwathInvert_bysite.csv includes  
> categorical variables: SITE, MPAGroup, site_designation, site_status,
> MLPA_REGN, YEAR_MPA, year.  
> numeric variables: LATITUDE, LONGITUDE, fishtrans, swath_XXXX (average
> biomass across transects per site per year for different invertebrates
> species)

Identify the research questions you want to answer. \> How does species
biodiversity differ between Marine protected areas (MPA) and non Marine
protected areas?

## Data Visualization

What do you want your final visualizations to look like? \> Boxplots for
MPAs and non MPAs, measuring species diversity using different metrics.

What do you want to highlight on your final visualizations in order to
answer your research questions? How do you plan to do that? \> I want to
highlight if the differences observed is significant or not. I plan to
include astrids that represents the p-value.

What is missing from your data or would need to change in your data to
create these visualizations? \> The data are in two separate dataset. It
includes the average biomass across transects per site per year for each
species, but not species diversity calculated using different metrics
for each sites per year.

## Data Cleaning

The answer to at least three of these questions should be “YES” for the
data to meet the necessary standards to demonstrate your cleaning. Your
data source should not be an already perfectly prepared data set.

- Do you need to reformat any variables into different types
  (e.g. factors, time, dates, strings)? Or remove information from
  variable values?
- Do you need to filter your data? How?
- Do you need to create any new variables? What variables? How?
- Do you need to add new data (join) to your data? What data? How?
- Do you need pivot your data in any way? Why? How?
- Do you need to summarize any of the variables? Which ones? How?
- What other aspects of your data need to be “fixed” in order to make
  your data visualizations?

Most will answer yes to the following for making your programming more
efficient using select(), but you should have three other yeses above.

- Are there any variables you can exclude from your data?
