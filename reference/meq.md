# Calculate MEQ values

This function is not normally used on it's own, as it is applied as part
of [`fmt_minimal()`](https://bcgov.github.io/bcgwcat2/reference/fmt.md)
during a call to
[`fetch_renmods()`](https://bcgov.github.io/bcgwcat2/reference/fetch_renmods.md).
It calculates MEQ values for 'long' data in mg/L.

## Usage

``` r
meq(samples)

add_meq(samples)
```

## Arguments

- samples:

  Data frame. Output from
  [`fmt_base()`](https://bcgov.github.io/bcgwcat2/reference/fmt.md).

## Value

Data frame of MEQ values (`meq()`) or full samples with MEQ values added
(`add_meq()`).

## Details

For conversion details and a description of the data see
[`ion_details()`](https://bcgov.github.io/bcgwcat2/reference/ion_details.md).
MEQs are calculated by dividing the parameter concentration in mg/L by
the conversion factor. "result_unit" is required to ensure the units are
in mg/L before calculating MEQs.

**`meq()`** returns only the MEQ values.

**`add_meq()`** adds the MEQ values to the samples as extra rows.

## Examples

``` r
if (FALSE) { # interactive()
s <- fetch_renmods(
  ems_ids = c("1401030", "1401377"),
  date_range = c("2020-01-01", "2022-02-01"),
  raw = TRUE
) |>
  fmt_base()

s |>
  meq() |>
  dplyr::select(bcgwcat_param, observed_property_id, result_value, result_unit)

  add_meq(s)
}
```
