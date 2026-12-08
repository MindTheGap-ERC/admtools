# summary of dating error

Summarizes a `diss_dating_error` object, listing all measures of the
dating error with their units and the shares of bias and variance in the
mean square error.

## Usage

``` r
# S3 method for class 'diss_dating_error'
summary(object, ...)
```

## Arguments

- object:

  a `diss_dating_error` object, see
  [`diss_dating_error()`](https://mindthegap-erc.github.io/admtools/reference/diss_dating_error.md)

- ...:

  ignored

## Value

an object of S3 class `summary.diss_dating_error`, a list with elements
`table` (data frame with columns `value` and `unit` and rows `mae`,
`rms`, `mu`, `sd`, `msd`, `variance`, `bias_share`, `variance_share`),
`t_start`, `t_end`, `duration`, `method`, `n_times`, `T_unit`, and
`L_unit`. `bias_share` (\\\mu^2 / \mathrm{msd}\\) and `variance_share`
(\\\sigma^2 / \mathrm{msd}\\) add up to 1, and are `NA` if the mean
square error is 0.

## See also

[`diss_dating_error()`](https://mindthegap-erc.github.io/admtools/reference/diss_dating_error.md)
to create the object
