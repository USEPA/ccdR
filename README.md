DEPRECATED - This repository has been archived and is no longer maintained. The code is provided for historical reference and may contain unpatched or unknown vulnerabilities. It should not be used in production systems.


<!-- README.md is generated from README.Rmd. Please edit that file -->

# ccdR

<!-- badges: start -->

[![CRAN_Status_Badge](https://www.r-pkg.org/badges/version/ccdR)](https://cran.r-project.org/package=ccdR)
[![Monthly
Downloads](https://cranlogs.r-pkg.org/badges/last-month/ccdR?color=7BAFD4)](https://cranlogs.r-pkg.org/badges/last-month/ccdR?color=7BAFD4)
<!-- badges: end -->

The goal of ccdR is to provide R users a set of functions to access the
[CTX
APIs](https://www.epa.gov/comptox-tools/computational-toxicology-and-exposure-apis)
without requiring extensive experience interacting directly with APIs.

The ccdR package will no longer be actively maintained. The package ctxR
will continue providing access to the CTX APIs and be maintained moving
forward. Please refer to the CRAN page for
[ctxR](https://CRAN.R-project.org/package=ctxR) for a stable version and
[ctxR GitHub](https://github.com/USEPA/ctxR/) for the development
version.

## Installation

You can install the development version of ccdR like so:

``` r
if (!library(devtools, logical.return = TRUE)){
  install.packages(devtools)
  library(devtools)
}

devtools::install_gitub("USEPA/ccdR")
```

You can install from CRAN using the following:

``` r
install.packages('ccdR')
```

Disclaimer: You won’t need a API key to install the ccdR package, but
will need to supply an API key to use ccdR. Please visit [CTX
APIs](https://www.epa.gov/comptox-tools/computational-toxicology-and-exposure-apis)
to request an API key.
