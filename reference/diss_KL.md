# KL divergence between the distributions of time of two age-depth models

Determines the Kullback-Leibler (KL) divergence between how two
age-depth models distribute time over a stratigraphic section, splits it
into a volume component (how much time is preserved) and a position
component (where in the section it is preserved), and provides a
symmetrized version.

## Usage

``` r
diss_KL(x, y, h_range = NULL, rate = 1)
```

## Arguments

- x:

  an `adm` object

- y:

  an `adm` object of the same section, with identical time and length
  units as `x`

- h_range:

  `NULL` or numeric vector of length two. Stratigraphic interval over
  which the distributions of time are compared. If `NULL`, the interval
  covered by both `x` and `y` is used. See Details for intervals that
  extend beyond either age-depth model.

- rate:

  positive number, number of events per time unit. Converts time into an
  expected number of events, see Details

## Value

an object of S3 class `diss_KL`, a list with elements

- `kl`, `volume`, `position`, `shape`: KL divergence of the distribution
  of time of `x` from the one of `y`, and its components
  (`kl = volume + position`, `position = Lambda_x * shape`)

- `kl_reverse`: KL divergence of `y` from `x`

- `kl_sym`: symmetrized divergence `kl + kl_reverse`

- `Lambda_x`, `Lambda_y`: time preserved by `x` and `y` in `h_range`,
  multiplied by `rate` (expected number of preserved events)

- `reverse`: list with the components `kl`, `volume`, `position`, and
  `shape` of the reverse direction

- `h_range`, `rate`, `T_unit`, `L_unit`: settings used for the
  comparison

## Details

### Distribution of time in the section

An age-depth model distributes time over the stratigraphic section. The
amount of time contained in a stratigraphic increment is given by the
condensation \\c(h)\\ (time per stratigraphic increment, see
[`condensation()`](https://mindthegap-erc.github.io/admtools/reference/condensation.md)),
the inverse of the sedimentation rate. Hiatuses represent time that is
not preserved in the section: they have zero thickness and contribute no
time to the distribution. The total preserved time is \\\int c(h) \\
dh\\, i.e. the duration of the age-depth model minus the duration of its
hiatuses.

`diss_KL` compares the distributions of time \\\lambda_x(h) =
\mathrm{rate} \cdot c_x(h)\\ and \\\lambda_y(h) = \mathrm{rate} \cdot
c_y(h)\\ of `x` and `y`. The factor `rate` converts time into an
expected number of events, and gives the KL divergence its probabilistic
interpretation: If events (e.g. fossils, samples, or geochemical
signals) occur in time as a homogeneous Poisson point process with rate
`rate`, an age-depth model places them in the section as an
inhomogeneous Poisson point process with intensity \\\lambda(h)\\.
Events that occur during a hiatus are not preserved. The KL divergence
then measures how well the stratigraphic record of events expected under
`y` describes the record expected under `x`.

### Decomposition

The KL divergence of the distribution of time of `x` from the one of `y`
is \$\$\mathrm{KL} = \int \lambda_x \log(\lambda_x / \lambda_y) -
\lambda_x + \lambda_y \\ dh = \mathrm{volume} + \mathrm{position}.\$\$
Let \\\Lambda = \int \lambda \\ dh\\ be the preserved time multiplied by
`rate` (the expected number of preserved events), and \\p = \lambda /
\Lambda\\ the distribution of the preserved time within the section,
normalized to one. The volume component \$\$\mathrm{volume} = \Lambda_x
\log(\Lambda_x / \Lambda_y) - \Lambda_x + \Lambda_y\$\$ only depends on
how much time the two age-depth models preserve. It is zero if both
preserve the same amount of time, irrespective of where in the section.
It equals the KL divergence between the Poisson distributed numbers of
preserved events. The position component \$\$\mathrm{position} =
\Lambda_x \\ \mathrm{shape}, \quad \mathrm{shape} = \mathrm{KL}(p_x \\
p_y)\$\$ only depends on where in the section the time is preserved. It
is zero if both age-depth models distribute their preserved time in the
same proportions over the section, irrespective of how much time they
preserve. The shape term compares the normalized distributions of
preserved time. It is independent of `rate` and of the time unit,
whereas `kl`, `volume`, `position`, and \\\Lambda\\ scale linearly with
`rate`. In terms of events, the shape term is the position divergence
per preserved event.

### Symmetrized divergence

The KL divergence is not symmetric. `kl_reverse` is the KL divergence of
the distribution of time of `y` from the one of `x`, and `kl_sym` is the
symmetrized (Jeffreys) divergence \$\$\mathrm{kl\\sym} = \mathrm{KL}(x
\\ y) + \mathrm{KL}(y \\ x) = \int (\lambda_x - \lambda_y)
\log(\lambda_x / \lambda_y) \\ dh,\$\$ which is symmetric in `x` and
`y`. The components of the reverse direction are stored in the element
`reverse`.

All calculations are exact: The condensation of both age-depth models is
constant between consecutive tie points of the two age-depth models, so
all integrals reduce to finite sums.

### Sections without time and the convention 0 log 0 = 0

Age-depth models have strictly increasing time tie points (see
[`is_adm()`](https://mindthegap-erc.github.io/admtools/reference/is_adm.md)),
so the condensation is strictly positive everywhere within the
stratigraphic range of an age-depth model: every stratigraphic increment
contains some time. Stratigraphic intervals without time therefore only
occur if `h_range` extends beyond the range of `x` or `y`. Outside of
its range, an age-depth model has no sediment and contains no time. The
following cases can occur:

- Within the range of both models (in particular for the default
  `h_range`), both models assign time everywhere and all divergences are
  finite.

- Where \\\lambda_x = 0 \< \lambda_y\\, the term \\\lambda_x
  \log(\lambda_x / \lambda_y)\\ is 0 (convention \\0 \log 0 = 0\\), and
  the interval contributes \\\int \lambda_y \\ dh\\ to the KL
  divergence: `y` places time where `x` places none, which is penalized
  only by the amount of that time.

- Where \\\lambda_x \> 0 = \lambda_y\\, `x` places time where `y` places
  none (in terms of events: `x` predicts events that are impossible
  under `y`), and the KL divergence, its position component and the
  shape term are `Inf`. If in addition \\\Lambda_y = 0\\, the volume
  component is `Inf` as well.

- If \\\Lambda_x = 0\\ (`h_range` does not overlap with `x`), `x`
  preserves no time in `h_range`, the position component is 0 by
  convention, the shape term is undefined (`NA`), and the KL divergence
  equals the volume component \\\Lambda_y\\.

- If neither model preserves time in `h_range`, all divergences are 0,
  and the shape terms are `NA`.

- `kl_sym` is `Inf` if either direction is `Inf`, i.e. whenever exactly
  one of the models places time on part of `h_range`.

## See also

[`condensation()`](https://mindthegap-erc.github.io/admtools/reference/condensation.md)
for the condensation of an age-depth model,
[`diss_age_offset()`](https://mindthegap-erc.github.io/admtools/reference/diss_age_offset.md)
for a dissimilarity based on age offsets,
[`summary.diss_KL()`](https://mindthegap-erc.github.io/admtools/reference/summary.diss_KL.md)
for a detailed summary

## Examples

``` r
# x has a hiatus from 1 to 3 Myr at 1 m
x = tp_to_adm(t = c(0, 1, 3, 4, 6), h = c(0, 1, 1, 1.5, 2), T_unit = "Myr", L_unit = "m")
y = tp_to_adm(t = c(0, 2, 5), h = c(0, 1, 2), T_unit = "Myr", L_unit = "m")
res = diss_KL(x, y)
res
#> KL divergence of the distribution of time of x from y
#>   kl:         0.4768 = volume 0.1074 + position 0.3693
#>   shape:      0.09233 (normalized distributions of preserved time)
#>   kl_reverse: 0.563
#>   kl_sym:     1.04
summary(res)
#> KL divergence between the distributions of time of age-depth models x and y
#> Compared over h in [0, 2] m, event rate 1 per Myr
#> 
#>                x_from_y y_from_x
#> kl              0.47675  0.56297
#> volume          0.10743  0.11572
#> position        0.36933  0.44725
#> shape           0.09233  0.08945
#> Lambda          4.00000  5.00000
#> volume_share    0.22533  0.20555
#> position_share  0.77467  0.79445
#> 
#> Symmetrized divergence (kl_sym): 1.04
#> volume: how much time is preserved; position: where in the section it is preserved
#> Lambda: preserved time times rate; shape: divergence of normalized distributions of preserved time
# decomposition
res$kl - res$volume - res$position
#> [1] -6.661338e-16
# x preserves 4 Myr, y 5 Myr
c(res$Lambda_x, res$Lambda_y)
#> [1] 4 5
# comparison of normalized distributions of preserved time does not depend on rate
diss_KL(x, y, rate = 100)$shape
#> [1] 0.09233152
```
