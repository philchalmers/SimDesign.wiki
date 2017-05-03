Welcome to the **SimDesign** wiki!

# Introduction 

This [HTML document](http://philchalmers.github.io/SimDesign/html/01-SimDesign-intro.html) contains an introduction to the package and how to get started, while this [presentation file](http://philchalmers.github.io/SimDesign/pres.pdf) provides an introduction to Monte Carlo methods and general inspiration for the **SimDesign** package. For a more in depth description of the package and its use in simulations and teaching, see [Sigal, M. J. & Chalmers, R. P. (2016). Play It Again: Teaching Statistics with Monte Carlo Simulation. Journal of Statistics Education, 24, 136-156.](http://amstat.tandfonline.com/doi/abs/10.1080/10691898.2016.1246953#.WOE4PfHyDCI)

As well, it is helpful to read:
 
- [Catching errors](http://philchalmers.github.io/SimDesign/html/05-Catch_errors.html) to understand how **SimDesign** manages and tracks errors and warning messages during simulations, 
- [Saving simulation results and state](http://philchalmers.github.io/SimDesign/html/10-Saving-results.html) to understand how **SimDesign** tracks and recovers the state of the simulation and saves results to the hard-drive, and, if necessary, 
- [Exporting local objects](http://philchalmers.github.io/SimDesign/html/09-Fixed_obj_fun.html) to see how to properly include larger and more convenient locally-defined objects when running the simulations in parallel (i.e., over multiple local cores with the `parallel` package, networks set up with IP addresses, and over larger MPI grids). 

## Simulation Examples with `SimDesign`

- [Power Curve Plot](http://philchalmers.github.io/SimDesign/html/06-Build_a_power-curve.html) - Simple example of how to build empirical power-curve plots.
- [Type I error and Power Rates](http://philchalmers.github.io/SimDesign/html/02-TypeI_and_Power_simulation.html) - Example of how to construct a more realistic Type I error and power analysis simulation. Compares the Welch and Independent t-test when model assumptions are violated.
- [Parameter Recovery](http://philchalmers.github.io/SimDesign/html/03-Parameter_recovery_simulation.html) - Realistic example of how to compare parameter estimates using different estimators. Compares the **mirt** and **lavaan** approaches to item factor analysis and how effectively item parameters are recovered.
- [Recovering Secondary Estimates](http://philchalmers.github.io/SimDesign/html/04-Auxillary_parameter_recovery.html) - Example of how to use **SimDesign** to compute secondary estimates that are of interest (e.g., factor scores and latent trait values). Uses the **mirt** package, particularly the `fscores()` function.
- [Internal parallelization](http://philchalmers.github.io/SimDesign/html/13-Parameter_recovery_simulation-mirtCAT.html) - Example of how to use **SimDesign** for computerized adaptive testing where the parallel computations are distributed within each replication rather than between. Uses the **mirtCAT** package.
- [Coverage](http://philchalmers.github.io/SimDesign/html/07-Coverage.html) - Simple example of how determine the coverage of an estimator. Example demonstrates the coverage of the t and z-distributions when recovering a population mean.
- [Missing Data](http://philchalmers.github.io/SimDesign/html/08-missing_data.html) - Example with MCAR and MNAR missing data mechanisms when recovering correlation coefficients. 
- [Parametric Bootstrap](http://philchalmers.github.io/SimDesign/html/11-Parametric-bootstrap.html) - Example showing how to use the **SimDesign** package as a Monte Carlo generation workhorse for parametric bootstrap functions. 

## Into the wild

Example code for simulations which have been previously been published or are visible elsewhere.

- *Brown, M. B. and Forsythe, A. B. (1974). Robust tests for the equality of variances. Journal of the American Statistical Association, 69(346), 364--367.* 
   - [These files](http://philchalmers.github.io/SimDesign/extras/BF-sim/BF-sim.zip) organize all the simulation    design conditions by row (where not applicable combinations are omitted), while [these files](http://philchalmers.github.io/SimDesign/extras/BF-sim-alternative/BF-sim-alternative.zip) demonstrate a similar strategy except that the distribution information is generated within each condition where applicable (returning NA or NULL results in situations where the analyses/data should not be constructed).
- *Nordstokke, D. W., & Zumbo B. D. (2007). A Cautionary Tale About Levene’s Tests for Equal Variances. Journal of Educational Research and Policy Studies, 7, 1-14.*
   - The [main file](http://philchalmers.github.io/SimDesign/extras/Nordstokke_Zumbo2007/Nordstokke_Zumbo2007.R) and [functions file](http://philchalmers.github.io/SimDesign/extras/Nordstokke_Zumbo2007/Nordstokke_Zumbo2007-functions.R) which can be used to reconstruct the Monte Carlo simulation described. Additionally, the Brown-Forsythe approach is included, mostly because `R >= SPSS`. The simulation results can be found in this [.rds file](http://philchalmers.github.io/SimDesign/extras/Nordstokke_Zumbo2007/Nordstokke_Zumbo2007.rds).
- *Flora, D. B. & Curran, P. J. (2004). An Empirical Evaluation of Alternative Methods of Estimation for Confirmatory Factor Analysis With Ordinal Data. Psychological Methods, 9, 466-491*
   - This simulation demonstrates a important result for item factor analysis using limited information estimation commonly available in SEM software when the model is slightly mis-specified (in this case, a modelling assumption is violated). Specifically, this study investigated the effects on non-normal latent traits and how robust these limited information estimates are to these violations. There are the [results](http://philchalmers.github.io/SimDesign/extras/FloraCurran2004/FloraCurran2004.rds)  and respective [simulation code](http://philchalmers.github.io/SimDesign/extras/FloraCurran2004/FloraCurran2004.R) using `SimDesign`

### For-loop issues

The article written by `Hallgren, Kevin A. (2013) “Conducting Simulation Studies in the R Programming Environment.” Tutorials in Quantitative Methods for Psychology, 9 (2). NIH Public Access: 43.` explained how to run Monte Carlo simulations in R, but unfortunately introduced the topic using the `for` loop strategy. So, I decided to compare the code to `SimDesign`'s. 

- [The result](http://philchalmers.github.io/SimDesign/html/12-What_not_2_do.html) was that, when written in `SimDesign`'s framework, the code was not only cleaner and easier to read, manipulate, and manage, but actually ran about 2-6x faster on a single core (2x faster on a computer with 24GB of RAM, 6x faster on a computer with only 8GB of RAM). Oddly enough, it also demonstrated some of the pitfalls discussed by Sigal and Chalmers (2016) very nicely, and therefore serves as another good comparison between the coding approaches.

## Contacting information

If you have further examples you would like to share, please feel free to contact me at  `rphilip.chalmers@gmail.com` and I'll add the files to the appropriate locations on Github. 