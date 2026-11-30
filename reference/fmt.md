# Format EnMoDS data

This family of functions formats and filters EnMoDS data among different
formats.

## Usage

``` r
fmt_minimal(
  samples,
  save = FALSE,
  out_path = paste0("bcgwcat_", Sys.Date(), ".csv")
)

fmt_wide(
  samples,
  params = NULL,
  include_units = TRUE,
  fix_multi_method = "first",
  save = FALSE,
  out_path = paste0("wide_", Sys.Date(), ".csv")
)

fmt_base(samples)
```

## Arguments

- samples:

  Data frame. For `fmt_base()` and `fmt_minimal()`, raw EnMoDS data from
  `fetch_renmods(raw = TRUE)`. For other formatting functions, output
  from
  [`fetch_renmods()`](https://bcgov.github.io/bcgwcat2/reference/fetch_renmods.md)
  or `fmt_minimal()`.

- save:

  Logical. Whether to automatically save the formatted data to
  `out_path`.

- out_path:

  Character. Location and file name to save data to if `save = TRUE`.

- include_units:

  Logical. Whether or not to append units to parameter column names.

- fix_multi_method:

  Character. How should multiple measurements be fixed?

## Value

Filtered and formatted data frame of EnMoDS data.

## Details

**`fmt_base()`** does the first, basic formatting of raw EnMoDS data
from `fetch_renmods(raw = TRUE)`. This function is not normally called
by users (use `fmt_minimal()` instead which calls `fmt_base()`), but it
is included for transparency, as it shows the data used in calculations
such as MEQs, charge balances and water types (see
[`meq()`](https://bcgov.github.io/bcgwcat2/reference/meq.md),
[`charge_balance()`](https://bcgov.github.io/bcgwcat2/reference/charge_balance.md),
and
[`water_type()`](https://bcgov.github.io/bcgwcat2/reference/water_type.md)).

- filters to only parameters (observed properties) listed in
  [`index_params()`](https://bcgov.github.io/bcgwcat2/reference/index_params.md)

- keeps only "NORMAL" samples (omits replicates, blanks, etc., see
  `QC_Type`)

- reclassifies `pH (acidity)` recorded as a Field Result as
  `pH-Field (acidity)`

- keeps only columns listed in
  [`index_meta()`](https://bcgov.github.io/bcgwcat2/reference/index_meta.md)
  and
  [`index_meta_params()`](https://bcgov.github.io/bcgwcat2/reference/index_meta_params.md)

- all column names converted to lower case (snake_case)

- creates `obs_well` filled with Observation Well listed in
  `location_name`

- adds `bcgwcat_param` names (see
  [`index_params()`](https://bcgov.github.io/bcgwcat2/reference/index_params.md))

**`fmt_minimal()`** builds on `fmt_base()` to format raw EnMoDS data
from `fetch_renmods(raw = TRUE)`. This is done automatically by
[`fetch_renmods()`](https://bcgov.github.io/bcgwcat2/reference/fetch_renmods.md)
by default, so is only needed if you want to work with the raw data
first.

- adds calculated values as extra rows: MEQs, charge balance and
  anion/cation sums (see
  [`meq()`](https://bcgov.github.io/bcgwcat2/reference/meq.md),
  [`charge_balance()`](https://bcgov.github.io/bcgwcat2/reference/charge_balance.md))

- adds water type (see
  [`water_type()`](https://bcgov.github.io/bcgwcat2/reference/water_type.md))

**`fmt_wide()`** expects the output of `fmt_minimal()` (i.e. the default
output of
[`fetch_renmods()`](https://bcgov.github.io/bcgwcat2/reference/fetch_renmods.md))

- transform the parameters/observed properties from long into wide
  format

- if any parameters for a specific observation (identified by
  `location_id` and `observation_date_time`) have been measured multiple
  times with different methods, a single measurement will be selected

**`fmt_aquachem()`** - Builds on `fmt_wide()`

- create a data set which can be imported into AquaChem

- rename columns to those required by AquaChem

- adds units as second row of data (very awkward in R, so best if only
  used with AquaChem)

## Examples

``` r
if (FALSE) { # interactive()
# Raw data
s_raw <- fetch_renmods(
  ems_ids = c("1401030", "1401377"),
  date_range = c("2020-01-01", "2022-02-01"),
  raw = TRUE
)

# Basic formatting only: Filtering and column renaming (no calculated values)
fmt_base(s_raw)

# Minimal formatting: Basic plus calculated values
fmt_minimal(s_raw)

# `fmt_minimal()` applied by default in fetch_renmods()
s <- fetch_renmods(
  ems_ids = c("1401030", "1401377"),
  date_range = c("2020-01-01", "2022-02-01")
)

# Widen data: Note dropping data with repeated values
fmt_wide(s)
}
```
