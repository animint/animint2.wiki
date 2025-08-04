This page explains how **R** and **JavaScript (JS)** coverage is collected in the CI pipeline for the `animint2` package using **GitHub Actions** and **Codecov**.

---

##  Test Job Overview

There are currently three jobs in the CI workflow (`.github/workflows/tests.yaml`):

| Job Name     | Purpose                                                |
|--------------|--------------------------------------------------------|
| `JS_coverage`| Runs tests with Chromote to collect JavaScript coverage |
| `R_coverage` | Runs tests using `covr::package_coverage()` to collect R coverage |
| `CRAN`       | Runs `build.sh` to check CRAN readiness |

Each job runs independently with the environment it needs.

---

## ❓ Why Can't R and JS Coverage Be Collected in the Same Job?

I explored combining R and JS coverage in a single CI job, but it didn’t work due to how `covr::package_coverage()` sets up its environment.

While Chromote does initialize and the renderer tests pass inside the covr-instrumented session (as seen in the R_COVERAGE job), JavaScript coverage isn’t collected properly. This likely happens because covr::package_coverage() runs the tests from a temporary instrumented directory, which interferes with how Chromote serves and tracks JS assets. For instance, the js-coverage.json file was missing at the end of the job when R and JS coverage were combined in single job.

A possible workaround is to run the test suite **twice in the same job** — once under `covr` for R coverage, and once normally for JS. But this would **double the runtime** and slow down the CI process.

### Using Two Jobs Avoids This Problem

- One job runs all **renderer + compiler tests** with a **fully functional Chromote instance** that correctly captures JS-based coverage.
- The other job runs the same tests under `covr::package_coverage()`, which **collects R coverage across all test files**, including the renderer tests.

This setup:
- Ensures **complete and accurate** coverage collection for both R and JS
- Keeps CI **runtime reasonable**
- Avoids **environment conflicts**

---

## JavaScript Coverage (`JS_coverage` Job)

This job:
1. Runs renderer and compiler tests normally with Chromote.
2. Chromote collects JS coverage using the Chrome DevTools Protocol.
3. Coverage is saved as: `tests/testthat/js-coverage.json`.
4. The custom script `v8-to-istanbul.js` converts it to Istanbul format (`coverage-istanbul.json`) for Codecov.

### `v8-to-istanbul.js`

This script:
- Reads `js-coverage.json`.
- Maps raw coverage to source files in `inst/htmljs`.
- Outputs Istanbul-compatible coverage in `coverage-istanbul.json`.
- This result is uploaded to Codecov with the flag javascript.

## R Coverage (`R_coverage` Job)
This job:
1. Uses covr::codecov() to run all tests with R coverage instrumentation.
2. Includes both compiler and renderer tests.
3. Collects and uploads R coverage to Codecov with the flag r.

---
**Read this to understand how to view and use coverage reports:**  
[Codecov Guide](https://github.com/animint/animint2/wiki/Understanding-and-Using-Codecov)