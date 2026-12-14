MAST6100 Final Project
================
2026-12-09

R version 4.5.2

Preparing to input and read the data. Data is in the form of a CSV file
so using the library readr.

``` r
library(readr)
```

    ## Warning: package 'readr' was built under R version 4.5.3

``` r
originaldata <- read_csv("data set/streaming_show_hits.csv")
```

    ## Rows: 6000 Columns: 21
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## chr  (6): title_id, title, content_type, genre, country_of_origin, maturity_...
    ## dbl (15): release_year, release_month, is_original, is_franchise, based_on_b...
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
head(originaldata)
```

    ## # A tibble: 6 × 21
    ##   title_id title content_type genre country_of_origin release_year release_month
    ##   <chr>    <chr> <chr>        <chr> <chr>                    <dbl>         <dbl>
    ## 1 T00001   Midn… Series       Fant… France                    2020             1
    ## 2 T00002   Brav… Movie        Drama United States             2017             4
    ## 3 T00003   Gold… Movie        Crime India                     2019            10
    ## 4 T00004   Dark… Movie        Sci-… United States             2024             9
    ## 5 T00005   Wild… Movie        Drama France                    2016             4
    ## 6 T00006   Cosm… Series       Thri… Japan                     2024             1
    ## # ℹ 14 more variables: maturity_rating <chr>, is_original <dbl>,
    ## #   is_franchise <dbl>, based_on_book <dbl>, runtime_min <dbl>,
    ## #   num_seasons <dbl>, star_power <dbl>, budget_musd <dbl>,
    ## #   marketing_musd <dbl>, imdb_rating <dbl>, social_buzz_k <dbl>,
    ## #   views_28d_m <dbl>, weeks_in_top10 <dbl>, top10_hit <dbl>
