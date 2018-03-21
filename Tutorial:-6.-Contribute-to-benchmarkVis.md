If you plan to contribute to the benchmarkVis project we are really thankful. Please follow the guidelines so the integration of your code is as easy as possible.

# Guidelines

The first step would be to fork our repository. This way you can later create a pull request to integrate your changes into the project.

Basically you can contribute new wrappers and plots.

## Contribute Plot

There are a few rules regarding new plots. Best practise would be to create a new file named after your plot. Most important all the method names to create charts have to be structured as followed:

```
create***Plot()
```

Only if you stay with this convention your plot will be listed with the `listPlots()` method. Please provide a full documentation for your chart.

Next you need to advance the `getPrettyPlotList()` method in the `information.R` file in a way that it is able to handle the new plot. If you miss this step the unit tests will not pass.

Last but not least it is good practise to create a new unit test for your chart. Therefore create a new test file in the `tests/testthat` directory named `test_check***Plot`.

## Contribute Wrapper

A second contribution oportunity is the integration of new wrappers. As for the plots best practise would be to create a new file named after your wrapper. It is very important to name the method which calls your wrapper:

```
use***Wrapper()
```

This way the new wrapper will be listed if `listWrappers()` is called. Also a second method is needed which loads saved RDS files of the input object. Example:

```
use***FileWrapper = function(input.file) {
  benchmark = readRDS(input.file)
  return(use***Wrapper(benchmark))
}
```

Please create a test for the new wrapper as described for new plots.

---

[**Back - 5. Integrated Plots**](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-5.-Example-Use-Cases)