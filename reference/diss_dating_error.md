# dating error between two age-depth models

Determines the average error that occurs when events are placed in the
section according to one age-depth model, and then dated using another
age-depth model. Returns the mean absolute dating error, the root mean
square (RMS) of the dating error along with its decomposition into mean
error and variance, and the time interval over which the error is
averaged.

## Usage

``` r
diss_dating_error(x, y, t = NULL, t_range = NULL)
```

## Arguments

- x:

  an `adm` object, used to place events in the section (the "true"
  age-depth model)

- y:

  an `adm` object of the same section, used to date the events. Must
  have identical time and length units as `x`

- t:

  `NULL` or numeric vector of times. If `NULL`, the error is averaged
  over the interval `t_range`. Otherwise, it is averaged over the times
  in `t`.

- t_range:

  `NULL` or numeric vector of length two. Time interval over which the
  error is averaged. If `NULL`, all times at which `x` places events
  within the stratigraphic range of `y` are used. Ignored if `t` is
  provided.

## Value

an object of S3 class `diss_dating_error`, a list with elements

- `mae`: mean absolute dating error

- `rms`: root mean square dating error

- `msd`: mean square error, in the squared time unit

- `mu`: mean error

- `variance`: variance of the error, in the squared time unit

- `t_start`, `t_end`: start and end of the effective time interval. If
  `t` is provided, the range of the times used

- `duration`: length of the effective time interval, `t_end - t_start`

- `method`: "exact" if `t` is `NULL`, "discrete" otherwise

- `n_times`: number of times used if `t` is provided, `NA` otherwise

- `T_unit`, `L_unit`: time and length unit

## Details

An event at time \\t\\ is placed at stratigraphic position \\h_x(t)\\ by
`x` (see
[`time_to_strat()`](https://mindthegap-erc.github.io/admtools/reference/time_to_strat.md))
and dated by `y` (see
[`strat_to_time()`](https://mindthegap-erc.github.io/admtools/reference/strat_to_time.md)).
Where `y` accumulates sediment, it assigns a unique time \\t_y(h)\\. At
a hiatus surface of `y` with gap \\\[g^-, g^+\]\\, every time in the gap
is consistent with `y`, so `y` assigns the set \\T_y(h) = \[g^-,
g^+\]\\. The dating error is the signed distance of the true time to the
assigned set, \$\$e(t) = t - \pi\_{T_y(h_x(t))}(t),\$\$ where
\\\pi\_{\[g^-, g^+\]}(t) = \min(\max(t, g^-), g^+)\\ is the time in the
gap closest to \\t\\. Where `y` assigns a unique time, this is \\e(t) =
t - t_y(h_x(t))\\. Positive values indicate that `y` assigns earlier
times than the true time of the event.

Hiatuses in `x` are not destructive: Events that occur during a hiatus
of `x` are preserved at the stratigraphic position of the hiatus. If `y`
assigns a unique time to this position, the dating error grows linearly
during the hiatus of `x`. If `x` and `y` share a hiatus surface with
gaps \\G_x\\ and \\G_y\\, the error is zero for events in \\G_x \cap
G_y\\ and grows linearly outside of the intersection.

Using the set of times assigned by `y` makes the dating error
independent of conventions for the inverse of `y` at hiatuses (e.g.
right-continuous with left limits or left-continuous with right limits,
see `hiat_mode` in
[`get_time()`](https://mindthegap-erc.github.io/admtools/reference/get_time.md)).
Any such convention dates all events at a shared hiatus surface to the
same time, biasing their errors. The set-valued error is the error under
the best choice of time from the gap of `y` for each individual event,
and only depends on the two age-depth models.

If `t` is `NULL`, events are sampled uniformly in time over the
effective time interval, which consists of all times in `t_range` at
which `x` places events within the stratigraphic range of `y`. The
returned measures are

- `mae`, the mean absolute error \\\mathrm{mean}(\|e\|)\\. This is the
  expected dating error of an event that occurs at a uniformly
  distributed time in the effective time interval, and is the most
  intuitive measure of dating precision.

- `msd`, the mean square error, with decomposition \\\mathrm{msd} =
  \mathrm{mean}(e^2) = \mu^2 + \sigma^2\\, where \\\mu\\ is the mean
  error (systematic bias) and \\\sigma^2\\ is the variance of the error.
  The RMS is the square root of the msd. It is at least as large as
  `mae`, and weights large errors more heavily.

The dating error equals the age offset \\d(h) = t_x(h) - t_y(h)\\ used
in
[`diss_age_offset()`](https://mindthegap-erc.github.io/admtools/reference/diss_age_offset.md),
evaluated at \\h = h_x(t)\\. The two functions differ in their
weighting: `diss_age_offset` weights all stratigraphic positions
equally, whereas `diss_dating_error` weights all times equally, i.e.
stratigraphic positions by the condensation of `x`, including the time
contained in hiatuses of `x`. For age-depth models `x` with constant
sedimentation rate and no hiatuses, both coincide.

If `t` is `NULL`, all averages are computed exactly: Between consecutive
tie point heights of `x` and `y`, both the time of deposition under `x`
and the dating error are linear in stratigraphic position, and during
hiatuses of `x` the dating error is piecewise linear in time. All
integrals, including the one of the absolute error, are evaluated
analytically. Hiatuses in `y` (jumps in the dated time) are handled
exactly.

If `t` is provided, the averages are taken over the times in `t`. Times
outside of the effective time interval are removed with a warning. The
variance is the population variance (normalized by the number of times,
not the number of times minus one), so the decomposition holds exactly.

## See also

[`diss_age_offset()`](https://mindthegap-erc.github.io/admtools/reference/diss_age_offset.md)
for the age offset weighted by stratigraphic position,
[`time_to_strat()`](https://mindthegap-erc.github.io/admtools/reference/time_to_strat.md)
and
[`strat_to_time()`](https://mindthegap-erc.github.io/admtools/reference/strat_to_time.md)
for the underlying transformations,
[`summary.diss_dating_error()`](https://mindthegap-erc.github.io/admtools/reference/summary.diss_dating_error.md)
for a detailed summary

## Examples

``` r
# x has a hiatus from 1 to 3 Myr at 1 m, y has a constant sedimentation rate
x = tp_to_adm(t = c(0, 1, 3, 5), h = c(0, 1, 1, 2), T_unit = "Myr", L_unit = "m")
y = tp_to_adm(t = c(0, 5), h = c(0, 2), T_unit = "Myr", L_unit = "m")
res = diss_dating_error(x, y)
res
#> Dating error (events placed by x, dated by y)
#>   mae: 0.5 Myr (expected absolute dating error)
#>   rms: 0.6455 Myr (mu -0.25, sd 0.5951)
#>   over t in [0, 5] Myr
summary(res)
#> Dating error: events placed in the section by x, dated by y
#> Exact average over events sampled uniformly in time
#> Time interval [0, 5], duration 5 Myr
#> 
#>                  value  unit
#> mae             0.5000   Myr
#> rms             0.6455   Myr
#> mu             -0.2500   Myr
#> sd              0.5951   Myr
#> msd             0.4167 Myr^2
#> variance        0.3542 Myr^2
#> bias_share      0.1500      
#> variance_share  0.8500      
#> 
#> mae: expected absolute dating error; msd = mu^2 + variance
# decomposition
res$mu^2 + res$variance - res$msd
#> [1] 0
# error for events within the hiatus of x
diss_dating_error(x, y, t_range = c(1, 3))
#> Dating error (events placed by x, dated by y)
#>   mae: 0.625 Myr (expected absolute dating error)
#>   rms: 0.7638 Myr (mu -0.5, sd 0.5774)
#>   over t in [1, 3] Myr
# shared hiatus surface: no error for events in the overlap of the gaps
z = tp_to_adm(t = c(0, 2, 4, 5), h = c(0, 1, 1, 2), T_unit = "Myr", L_unit = "m")
diss_dating_error(x, z, t_range = c(2, 3))
#> Dating error (events placed by x, dated by y)
#>   mae: 0 Myr (expected absolute dating error)
#>   rms: 0 Myr (mu 0, sd 0)
#>   over t in [2, 3] Myr
# average over specific times
diss_dating_error(x, y, t = c(0.5, 2, 4))
#> Dating error (events placed by x, dated by y)
#>   mae: 0.5 Myr (expected absolute dating error)
#>   rms: 0.5401 Myr (mu -0.3333, sd 0.4249)
#>   over t in [0.5, 4] Myr
```
