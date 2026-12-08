# summary of age offset

Summarizes a `diss_age_offset` object, listing all measures of the age
offset with their units and the shares of bias and variance in the mean
square difference.

## Usage

``` r
# S3 method for class 'diss_age_offset'
summary(object, ...)
```

## Arguments

- object:

  a `diss_age_offset` object, see
  [`diss_age_offset()`](https://mindthegap-erc.github.io/admtools/reference/diss_age_offset.md)

- ...:

  ignored

## Value

an object of S3 class `summary.diss_age_offset`, a list with elements
`table` (data frame with columns `value` and `unit` and rows `mae`,
`rms`, `mu`, `sd`, `msd`, `variance`, `bias_share`, `variance_share`),
`h_start`, `h_end`, `thickness`, `method`, `n_positions`, `T_unit`, and
`L_unit`. `bias_share` (\\\mu^2 / \mathrm{msd}\\) and `variance_share`
(\\\sigma^2 / \mathrm{msd}\\) add up to 1, and are `NA` if the mean
square difference is 0.

## See also

[`diss_age_offset()`](https://mindthegap-erc.github.io/admtools/reference/diss_age_offset.md)
to create the object
