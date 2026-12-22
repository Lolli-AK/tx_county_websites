# County attributes: Texas

`county_attributes.csv` has one row for each of Texas's 254 counties. The
columns are the same in the Texas and Florida repos.

| column | what it is | source |
|---|---|---|
| `fips` | five-digit county FIPS code; use this to match other data | U.S. Census Bureau |
| `state`, `county` | state abbreviation and county name | |
| `snapshot_folder` | the county's folder under `snapshots/` | this repo |
| `population_2020` | 2020 Census population | USDA ERS Rural-Urban Continuum Codes file |
| `population_2025` | estimated population, July 1, 2025 | Census Bureau, `co-est2025-alldata.csv` |
| `registered_voters_2026` | registered voters for the March 2026 primary, leaving out suspense voters | Texas Secretary of State |
| `rucc_2023` | Rural-Urban Continuum Code, 1 (most urban) to 9 (most rural) | USDA ERS, 2023 |
| `metro` | `yes` when `rucc_2023` is 1 to 3 | USDA ERS definition |
| `platform` | what the county's site is built on, as of August 20, 2026 | detected from the site's HTML |
| `election_spending_fy2022` to `_fy2025` | election spending that fiscal year, in dollars | each county's financial reports and budgets |
| `election_spending_fy2022_basis` to `_fy2025_basis` | `audited`, `unaudited`, `budget only` or `partial year` | |
| `election_spending_avg` | average over the years with full-year actual spending | calculated |
| `election_spending_avg_years` | how many years are in that average | calculated |
| `election_spending_measure` | what the spending figure covers | |

Dollars are not adjusted for inflation. An empty cell means no figure was found,
not zero.

## Read this before using the spending columns

- **Only 112 of 254 counties have figures, and they lean large.** They are the
  Texas counties in the county spending data of Mohr et al. (2024). 110 of them
  have an average; Hartley has only a partial year and Zapata only a budget.
- **The figure covers different things in different counties.** Texas counties
  have no standard elections line. For most counties the figure is the line in the
  county's own report that matches what Mohr et al. used, followed forward to
  2022-2025. It may or may not include voter registration. Four counties
  (Harris, Bastrop, Comal and Parmer) use the full elections office instead.
  Comparing a county with itself over time is safer than comparing counties.
- **Check the `_basis` columns.** `audited` is from an annual financial report.
  `unaudited` is an actual from a budget book or monthly report. `budget only`
  and `partial year` are not full-year actuals and are left out of the average.
- **Separate election funds are not included**, such as federal grants and
  elections run under contract for cities and schools.
- **Not comparable with Florida**, where the figure is the whole Supervisor of
  Elections office.
- Most fiscal years run October 1 to September 30, so FY2025 contains the
  November 2024 election.

## Platforms change

`platform` is a snapshot from August 20, 2026. At least 11 counties moved to a
different platform between then and mid-December 2026: Brazoria, Brazos,
Hamilton, Haskell, Hutchinson, Lamar, Mason, Moore, Sabine, Victoria and Webb.

## Reference

Mohr et al. 2024. *A Republic If You Can Afford It: How Much Does It Cost to
Administer Elections?* Cambridge University Press. Data:
https://doi.org/10.7910/DVN/CSA1IL
