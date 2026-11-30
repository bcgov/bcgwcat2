# Calculate charge balance

This function is not normally used on it's own, as it is applied as part
of [`fmt_minimal()`](https://bcgov.github.io/bcgwcat2/reference/fmt.md)
during a call to
[`fetch_renmods()`](https://bcgov.github.io/bcgwcat2/reference/fetch_renmods.md).
It calculates charge balances based on ALS formula. **Note:** Original
EMS charge balances, anion sums and cation sums are renamed to
`charge_balance_enmods`, `anion_sum_enmods`, `cation_sum_enmods`,
respectively. It requires
[`meq()`](https://bcgov.github.io/bcgwcat2/reference/meq.md) values to
work.

## Usage

``` r
charge_balance(samples)

add_charge_balance(samples)
```

## Arguments

- samples:

  Data frame. Output from
  [`fmt_base()`](https://bcgov.github.io/bcgwcat2/reference/fmt.md) with
  MEQ values added (see
  [`add_meq()`](https://bcgov.github.io/bcgwcat2/reference/meq.md)).

## Value

Data frame with only cation and anion sums, and charge balance values
(`charge_balance()`), or samples with these values added
(`add_charge_balance()`).

## Details

Potential changes in workflows over the years have made it difficult to
ascertain exactly how charge balances were calculated in older samples.
This resulted in discrepancies between EMS and locally calculated charge
balances. Therefore for consistency, we calculate charge balances for
all samples using the ALS formula below.

One difference between this calculation and that of ALS, is that we use
more significant digits when calculating MEQ.

anion sum = chloride_dissolved_meq/l + sulfate_dissolved_meq/l +
fluoride_dissolved_meq/l + nitrate_no3_dissolved_meq/l +
nitrogen_nitrite_dissolved_no2_meq/l +
alkalinity_total_4.5_as_caco3_meq/l

cation sum = calcium_dissolved_meq/l + magnesium_dissolved_meq/l +
sodium_dissolved_meq/l + potassium_dissolved_meq/l +
aluminum_dissolved_meq/l + copper_dissolved_meq/l +
iron_dissolved_meq/l + manganese_dissolved_meq/l +
zinc_dissolved_meq/l + nitrogen_ammonia_dissolved_meq/l + (10 ^ (-ph))
\* 1000

Charge balance = 100 x (Cation Sum - Anion sum) / (Cation Sum + Anion
Sum)

Missing values are ignored (ie. generally treated as 0). However, if all
values for cations or anions are missing the charge balance is `NA`.

If there are multiple measures for the same observation (i.e. repeated
measures), we use the mean MEQ value for that parameter.

**`charge_balance()`** returns only the anion sums, cation sums and
charge balances.

**`add_charge_balance()`** adds these values to the samples as extra
rows, replacing any previously calculated values. It also adds empty
placeholder rows for the EnMoDS values (`charge_balance_enmods`,
`anion_sum_enmods`, `cation_sum_enmods`) if they are missing.

## Examples

``` r
if (FALSE) { # interactive()
s <- fetch_renmods(
  ems_ids = c("1401030", "1401377"),
  date_range = c("2020-01-01", "2022-02-01"),
  raw = TRUE
) |>
fmt_base() |>
add_meq()

s |>
  charge_balance() |>
  dplyr::select(bcgwcat_param, result_value, result_unit)

s <- fetch_renmods(
  ems_ids = "E102388",
  date_range = c("2026-01-01", "2027-01-01"),
  raw = TRUE
) |>
fmt_base() |>
add_meq()

s |>
  charge_balance() |>
  dplyr::select(bcgwcat_param, result_value, result_unit)

  add_charge_balance(s)
}
```
