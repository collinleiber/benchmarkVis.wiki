If you plan to contribute to the benchmarkVis project we are really thankful. Please follow the guidelines so the integration of your code is as easy as possible.

# Guidelines

The first step would be to fork our repository. This way you can later create a pull request to integrate your changes into the project.

Basically you can contribute new wrappers and plots.

## Contribute Plot

There are a few rules regarding new plots. Best practice would be to create a new file named after your plot. Most important all the method names to create charts have to be structured in a special way.

For Measure Plots:

```
create***Plot()
```

For List Plots:

```
createList***Plot()
```

For Parameter Plots:

```
createParameter***Plot()
```

For Tuning Plots:

```
createTuning***Plot()
```

Only if you stay to this convention your plot will be listed with the `listPlots()` method. Please provide a full documentation for your chart.

Last but not least it is good practice to create a new unit test for your chart. Therefore create a new test file in the `tests/testthat` directory named `test_check***Plot`.

## Contribute Wrapper

A second contribution opportunity is the integration of new wrappers. As for plots, best practice would be to create a new file named after your wrapper. It is very important to name the method which calls your wrapper:

```
use***Wrapper()
```

This way the new wrapper will be listed if `listWrappers()` is called. A second method is needed which loads saved RDS files of the input object. Example:

```
use***FileWrapper = function(input.file) {
  benchmark = readRDS(input.file)
  return(use***Wrapper(benchmark))
}
```

Please create a test for the new wrapper as described for new plots.

---

[**Back - 5. Integrated Plots**](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-5.-Example-Use-Cases)