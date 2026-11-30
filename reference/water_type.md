# Calculate water type

This function is not normally used on it's own, as it is applied as part
of [`fmt_minimal()`](https://bcgov.github.io/bcgwcat2/reference/fmt.md)
during a call to
[`fetch_renmods()`](https://bcgov.github.io/bcgwcat2/reference/fetch_renmods.md).
It calculates water type based on anions Cl, SO4, HCO3 and cations Ca,
Mg, Na and K. It expects both
[`meq()`](https://bcgov.github.io/bcgwcat2/reference/meq.md)s and
[`charge_balance()`](https://bcgov.github.io/bcgwcat2/reference/charge_balance.md)s
to be in the data.

## Usage

``` r
water_type(samples)

add_water_type(samples)
```

## Arguments

- samples:

  Data frame. Output from
  [`fmt_base()`](https://bcgov.github.io/bcgwcat2/reference/fmt.md) with
  MEQ values and charge balances added (see
  [`add_meq()`](https://bcgov.github.io/bcgwcat2/reference/meq.md) and
  [`add_charge_balance()`](https://bcgov.github.io/bcgwcat2/reference/charge_balance.md)).

## Value

Data frame of samples with `water_type` and `missing_ion`
(`water_type()`), or samples with these columns added
(`add_water_type()`).

## Details

Ions are ranked by proportion MEQ, all greater than 10% are listed in
descending order of presence, cations first. Water type is only
calculated for samples with valid charge balances. If HCO3
(`bicarbonate_alkalinity_as_caco3_meq/l`) is missing, we use Alkalinity
(`alkalinity_total_4.5_as_caco3_meq/l`) as a replacement (indicated by
an '\*' on HCO3 in the water type). Otherwise, missing ions are ignored
(i.e. treated as 0). The column `missing_ion` indicates whether there is
a problem with the water type, such that it is missing a cation or anion
(i.e. is all cations or all anions). Water type is designed to
compliment piper plots by using the same ions so they are comparable.

**`water_type()`** returns one row per sample with the columns
`water_type` and `missing_ion`.

**`add_water_type()`** adds the `water_type` and `missing_ion` columns
to the samples.

## Examples

``` r
if (FALSE) { # interactive()
s <- fetch_renmods(
  ems_ids = "E102388",
  date_range = c("2026-01-01", "2027-01-01"),
  raw = TRUE
) |>
  fmt_base() |>
  add_meq() |>
  add_charge_balance()

water_type(s) |>
  dplyr::select(water_type)

add_water_type(s)
}
```
