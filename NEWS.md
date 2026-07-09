# footballdatauk 0.1.1

## CRAN submission preparation

- Added release-management documentation and a CRAN-readiness tracker for
  GitHub-only maintenance records.
- Added the GPL-3 license text to the repository.
- Fixed the deprecated `get_football_uk()` wrapper so the legacy
  `country = NULL` default continues to work by delegating to all supported
  countries.
- Added tests for local input validation, mocked download failures, and the
  legacy `get_football_uk()` default.
- Removed the unused `usethis` suggestion from package runtime metadata.
- Updated installation guidance for future CRAN availability.

# footballdatauk 0.1.0

- Initial package version with the `ftuk_*` API.
- Added tools to build football-data.co.uk URLs, read local CSV files, download
  match data, and clean parsed CSVs to a consistent tibble schema.
- Added the `serieA` offline example dataset.
- Added compatibility wrappers for the previous function names.

