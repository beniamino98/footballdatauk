## R CMD check results

R CMD check --as-cran on `footballdatauk_0.1.1.tar.gz`:

- 0 ERRORs
- 0 WARNINGs
- 3 NOTEs

## Test environments

- Local macOS 15.6.1, aarch64-apple-darwin20, R 4.4.1.

## Notes for CRAN

- This is the first CRAN submission of `footballdatauk`.
- The CRAN incoming NOTE is expected for a new submission.
- The future timestamp NOTE reported `unable to verify current time` in the
  local environment.
- The HTML validation NOTE is produced by the local HTML validation tool on
  R-generated manual pages; Rd metadata, Rd contents, examples, PDF manual, and
  package tests all passed.
- Live download examples are guarded by `interactive()` because they require
  internet access.
- Tests use local temporary CSV files and mocked download helpers, so they do
  not require network access.
