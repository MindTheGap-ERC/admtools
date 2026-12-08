# age offset between two age-depth models

Determines the difference between the ages that two age-depth models
assign to the same stratigraphic positions. Returns the mean absolute
offset, the root mean square (RMS) of the offset along with its
decomposition into mean offset and variance, and the stratigraphic
interval over which the offset is averaged.

## Usage

``` r
diss_age_offset(x, y, h = NULL, h_range = NULL)
```

## Arguments

- x:

  an `adm` object

- y:

  an `adm` object of the same section, with identical time and length
  units as `x`

- h:

  `NULL` or numeric vector of stratigraphic positions. If `NULL`, the
  offset is averaged over the interval `h_range`. Otherwise, it is
  averaged over the positions in `h`.

- h_range:

  `NULL` or numeric vector of length two. Stratigraphic interval over
  which the offset is averaged. If `NULL`, the interval covered by both
  `x` and `y` is used. Ignored if `h` is provided.

## Value

an object of S3 class `diss_age_offset`, a list with elements

- `mae`: mean absolute age offset

- `rms`: root mean square age offset

- `msd`: mean square difference, in the squared time unit

- `mu`: mean offset

- `variance`: variance of the offset, in the squared time unit

- `h_start`, `h_end`: start and end of the stratigraphic interval. If
  `h` is provided, the range of the positions used

- `thickness`: length of the stratigraphic interval, `h_end - h_start`

- `method`: "exact" if `h` is `NULL`, "discrete" otherwise

- `n_positions`: number of positions used if `h` is provided, `NA`
  otherwise

- `T_unit`, `L_unit`: time and length unit

## Details

The age offset at stratigraphic position \\h\\ is \\d(h) = t_x(h) -
t_y(h)\\, where \\t_x\\ and \\t_y\\ are the times assigned by `x` and
`y` (see
[`get_time()`](https://mindthegap-erc.github.io/admtools/reference/get_time.md)).
Positive values indicate that `x` assigns later times than `y`. The
returned measures are

- `mae`, the mean absolute offset \\\mathrm{mean}(\|d\|)\\, the expected
  offset at a uniformly distributed stratigraphic position.

- `msd`, the mean square difference, with decomposition \\\mathrm{msd} =
  \mathrm{mean}(d^2) = \mu^2 + \sigma^2\\, where \\\mu\\ is the mean
  offset (systematic bias) and \\\sigma^2\\ is the variance of the
  offset. The RMS is the square root of the msd. It is at least as large
  as `mae`, and weights large offsets more heavily.

If `h` is `NULL`, all stratigraphic positions in `h_range` are weighted
equally, and the averages are computed exactly: Between the tie points
of both age-depth models, the age offset is linear in height and is
integrated analytically, including its absolute value. Hiatuses (jumps
in the age as a function of height) are handled exactly, as they occupy
no stratigraphic thickness.

If `h` is provided, the averages are taken over the positions in `h`.
Positions that coincide with hiatuses or lie outside of either age-depth
model are removed with a warning. The variance is the population
variance (normalized by the number of positions, not the number of
positions minus one), so the decomposition holds exactly.

## See also

[`get_time()`](https://mindthegap-erc.github.io/admtools/reference/get_time.md)
to determine the times assigned to stratigraphic positions,
[`diss_dating_error()`](https://mindthegap-erc.github.io/admtools/reference/diss_dating_error.md)
for the same offset weighted by time instead of stratigraphic position,
[`summary.diss_age_offset()`](https://mindthegap-erc.github.io/admtools/reference/summary.diss_age_offset.md)
for a detailed summary

## Examples

``` r
# second adm is shifted and has a hiatus at 1 m
x = tp_to_adm(t = c(0, 2, 4), h = c(0, 1, 2), T_unit = "Myr", L_unit = "m")
y = tp_to_adm(t = c(0.5, 1.5, 3, 4.5), h = c(0, 1, 1, 2), T_unit = "Myr", L_unit = "m")
res = diss_age_offset(x, y)
res
#> Age offset (times assigned by x minus times assigned by y)
#>   mae: 0.5 Myr (expected absolute age offset)
#>   rms: 0.5774 Myr (mu -0.375, sd 0.439)
#>   over h in [0, 2] m
summary(res)
#> Age offset: times assigned by x minus times assigned by y
#> Exact average over stratigraphic positions sampled uniformly in height
#> Stratigraphic interval [0, 2], thickness 2 m
#> 
#>                  value  unit
#> mae             0.5000   Myr
#> rms             0.5774   Myr
#> mu             -0.3750   Myr
#> sd              0.4390   Myr
#> msd             0.3333 Myr^2
#> variance        0.1927 Myr^2
#> bias_share      0.4219      
#> variance_share  0.5781      
#> 
#> mae: expected absolute age offset; msd = mu^2 + variance
# decomposition
res$mu^2 + res$variance - res$msd
#> [1] 0
# average over sample positions instead
diss_age_offset(x, y, h = c(0.2, 0.7, 1.5))
#> Age offset (times assigned by x minus times assigned by y)
#>   mae: 0.4167 Myr (expected absolute age offset)
#>   rms: 0.4805 Myr (mu -0.2833, sd 0.388)
#>   over h in [0.2, 1.5] m
```
