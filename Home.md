Welcome to the **SimDesign** wiki!

# Introduction 

This [HTML document](http://philchalmers.github.io/SimDesign/html/01-SimDesign-intro.html) contains an introduction to the package and how to get started, while this [presentation file](http://philchalmers.github.io/SimDesign/pres.pdf) provides an introduction to Monte Carlo methods and general inspiration for the **SimDesign** package. For an interactive session on how to write simulations with **SimDesign**, see [this video](https://vimeo.com/148043415).

As well, it is helpful to read the [Catching Errors](http://philchalmers.github.io/SimDesign/html/05-Catch_errors.html) example to understand how **SimDesign** manages and tracks errors during simulations, and the [exporting objects and functions](http://philchalmers.github.io/SimDesign/html/09-Fixed_obj_fun.html) example to see how to properly include larger user-defined functions and objects (required when running the simulations in parallel). 

Finally, for a demonstration of how **SimDesign** saves various simulation results/saves and resumes the state of the simulation after crashes or power outages please refer to [this video](https://vimeo.com/148092551).

## Further examples

- [Power Curve Plot](http://philchalmers.github.io/SimDesign/html/06-Build_a_power-curve.html) - Simple example of how to build empirical power-curve plots.
- [Type I error and Power Rates](http://philchalmers.github.io/SimDesign/html/02-TypeI_and_Power_simulation.html) - Example of how to construct a more realistic Type I error and power analysis simulation. Compares the Welch and Independent t-test when model assumptions are violated.
- [Parameter Recovery](http://philchalmers.github.io/SimDesign/html/03-Parameter_recovery_simulation.html) - Realistic example of how to compare parameter estimates using different estimators. Compares the **mirt** and **lavaan** approaches to item factor analysis and how effectively item parameters are recovered.
- [Recovering Secondary Estimates](http://philchalmers.github.io/SimDesign/html/04-Auxillary_parameter_recovery.html) - Example of how to use **SimDesign** to compute secondary estimates that are of interest (e.g., factor scores and latent trait values). Uses the **mirt** package, particularly the `fscores()` function.
- [Coverage](http://philchalmers.github.io/SimDesign/html/07-Coverage.html) - Simple example of how determine the coverage of an estimator. Example demonstrates the coverage of the t and z-distributions when recovering a population mean.
- [Missing Data](http://philchalmers.github.io/SimDesign/html/08-missing_data.html) - Example with MCAR and MNAR missing data mechanisms when recovering correlation coefficients. 

If you have further examples you would like to share, please feel free to contact me at  `rphilip.chalmers@gmail.com` and I'll add the files to the appropriate locations on Github. 