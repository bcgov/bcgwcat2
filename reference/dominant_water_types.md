# Return dominant water types

Find the dominant waters type in a group of samples, but only if there
are more than `n` samples with a valid water type. HCO3 and HCO3\* types
are treated as equivalent. Water types are considered dominant if they
are in \> `p` proportion of samples.

## Usage

``` r
dominant_water_types(samples, n = 5, p = 0.75)

add_dominant_water_types(samples, n = 5, p = 0.75)
```

## Arguments

- samples:

  Data frame with at least a `water_type` column.

- n:

  Numeric. Minimum number of samples needed to determine dominant water
  types.

- p:

  Numeric. Proportion of samples with a given water type for it to be
  considered dominant.

## Value

Character vector of dominant water types (`dominant_water_types()`), or
samples with an added `dominant` column (`add_dominant_water_types()`).

## Details

**`dominant_water_types()`** returns the dominant water types.

**`add_dominant_water_types()`** adds a `dominant` column to the
samples, which is `TRUE` if the sample's water type is in the dominant
set, `FALSE` otherwise.

## Examples

``` r
wt <- data.frame(
  water_type = c(
    "Mg-Na-Ca-HCO3-SO4",
    "Mg-Na-Ca-HCO3-SO4",
    "Mg-Na-Ca",
    "Ca-Mg-HCO3-SO4",
    "Ca-Mg-HCO3-SO4",
    "Mg-Na",
    "Mg-Na",
    "Ca-Mg-Na"
  )
)

dominant_water_types(wt)
#> [1] "Mg-Na-Ca"          "Ca-Mg-HCO3-SO4"    "Mg-Na"            
#> [4] "Mg-Na-Ca-HCO3-SO4"
add_dominant_water_types(wt)
#>          water_type dominant
#> 1 Mg-Na-Ca-HCO3-SO4     TRUE
#> 2 Mg-Na-Ca-HCO3-SO4     TRUE
#> 3          Mg-Na-Ca     TRUE
#> 4    Ca-Mg-HCO3-SO4     TRUE
#> 5    Ca-Mg-HCO3-SO4     TRUE
#> 6             Mg-Na     TRUE
#> 7             Mg-Na     TRUE
#> 8          Ca-Mg-Na    FALSE

if (FALSE) { # interactive()
s <- fetch_renmods(
  ems_ids = "E102388",
  date_range = c("2026-01-01", "2027-01-01")
)

add_dominant_water_types(s) |>
  dplyr::pull(dominant)
}
```
