# summary of KL divergence

Summarizes a `diss_KL` object, listing the components for both
directions of the KL divergence and the shares of the volume component
(how much time is preserved) and the position component (where in the
section it is preserved).

## Usage

``` r
# S3 method for class 'diss_KL'
summary(object, ...)
```

## Arguments

- object:

  a `diss_KL` object, see
  [`diss_KL()`](https://mindthegap-erc.github.io/admtools/reference/diss_KL.md)

- ...:

  ignored

## Value

an object of S3 class `summary.diss_KL`, a list with elements `table`
(data frame with columns `x_from_y` and `y_from_x` and rows `kl`,
`volume`, `position`, `shape`, `Lambda`, `volume_share`,
`position_share`), `kl_sym`, `h_range`, `rate`, `T_unit`, and `L_unit`.
Shares are `NA` if the divergence is 0 or infinite.

## See also

[`diss_KL()`](https://mindthegap-erc.github.io/admtools/reference/diss_KL.md)
to create the object
