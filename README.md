# robyn-demo

<!-- badges: start -->
[![Project Status: Inactive – The project has reached a stable, usable state but is no longer being actively developed; support/maintenance will be provided as time allows.](https://www.repostatus.org/badges/latest/inactive.svg)](https://www.repostatus.org/#inactive)
[![License: CC0-1.0](https://img.shields.io/badge/license-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)
<!-- badges: end -->

## Overview

This repository provides a [Quarto](https://quarto.org/) report that walks through the steps of a [demo pipeline](https://github.com/facebookexperimental/Robyn/blob/main/demo/demo.R) for Marketing Mix Modeling ([MMM](https://en.wikipedia.org/wiki/Marketing_mix_modeling)), using [Meta](https://www.meta.com/)'s [`Robyn`](https://facebookexperimental.github.io/Robyn/) package.

The report is available [here](https://danielvartan.github.io/robyn-demo/).

## Usage

The pipeline was developed using the [Quarto](https://quarto.org/) publishing system and the [R](https://www.r-project.org/) programming language. To ensure consistent results, the [`renv`](https://rstudio.github.io/renv/) package was used to manage and restore the R environment.

After installing all the dependencies mentioned above, follow these steps to reproduce the analyses:

1. **Clone** this repository to your local machine.
2. **Open** the project in your preferred [IDE](https://en.wikipedia.org/wiki/Integrated_development_environment).
3. **Install package dependencies** by running [`renv::restore()`](https://rstudio.github.io/renv/reference/restore.html) in the R console.
4. **Open** `index.qmd` and run the code as described in the report.

## Rendering

Make sure you meet all the requirements listed in the [Usage](#usage) section before moving on.

After installing all dependencies, run the following command in your terminal from the root directory of the project:

```bash
quarto render
```

This will activate the rendering process. Once completed, the HTML report will be available in the [`docs`](docs) folder.

## Known Issues

If you're using [Arch Linux](https://archlinux.org/), [`robyn_run()`](https://rdrr.io/cran/Robyn/man/robyn_run.html) will probably get stuck. This happens because of how `robyn_run()` parallelizes the model fitting process.

For now, you can work around it by setting the `cores` argument in `robyn_run()` and `robyn_refresh()` to `1`, which disables parallelization.

## License

[![License: CC0-1.0](https://img.shields.io/badge/license-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)

This content is licensed under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/), placing these materials in the public domain. You may freely copy, modify, distribute, and use this work, even for commercial purposes, without permission or attribution.

Please note that Meta's code is licensed under the [MIT License](https://opensource.org/licenses/MIT). For more information, please refer to the [Robyn GitHub repository](https://github.com/facebookexperimental/Robyn).
