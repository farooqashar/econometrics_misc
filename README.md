# Misc Econometrics

Stata do-files and public datasets from econometrics problem sets, including code that replicates tables from published randomized-experiment studies.

## Contents

**NHIS 2009 health insurance exercises** (adapted from a "Metrics Table 1.1" do-file comparing health outcomes and characteristics by insurance status)

- `basic_start.do`, `partb2a.do`, `NEWPSET3.do` - sample selection on married adults, weighted regressions of health on insurance status, and t-tests comparing employed college graduates.
- Data: `NHIS2009_clean.dta`

**STAR replication: Angrist, Lang and Oreopoulos (2008)**

- `STAR_Table1.do` through `STAR_Table8.do` (no Table 4) and `STAR_Figures.do` - reproduce the paper's tables and figures (programs by Bruno Ferman, based on code by Simone Schaner).
- Data: `STAR_public_use.dta`

**Student incentive experiment ("OK" data)**

- `Table1_summarystats` through `Table8_ivearningsandgrades` (`*_May30_2010.do`, by Tyler Williams) - summary statistics, advisor contact, earnings, grades/GPA, and IV estimates of treatment effects controlling for strata (gender, year, high-school grade quartile).
- Data: `OK.dta`

**Other datasets** not referenced by any do-file here: `ak91.dta`, `ar98.dta`, `k93.dta`, `k99.dta`.

## Running

Requires Stata. Each do-file sets its working directory with `cd` (or a `local directory DIRECTORY HERE` placeholder in the STAR files), so edit that path to point at this repo, then run, for example:

```stata
do STAR_Table1.do
```

Some of the "OK" table files load `OKgradesUpdate_Feb5_2010.dta`, which is not in the repo; the versions edited here (`Table1`, `Table4a`) load `OK.dta` instead.
