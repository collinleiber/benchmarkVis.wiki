As mentioned in chapter [2.2. Create Plots](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-2.2.-Create-Plots) you can see a full list of all available plots with the method:

```r
listPlots()
```

These are devided into the categories:

* Measure
* List
* Parameter
* Tuning

In this chapter we want to show a few examples of the charts already implemented in the benchmarkVis package. Some plots can change significantly with one parameter in these cases we will provide multiple examples for a plot.

# Examples

## Measure Plots

### Scatter Plot

Method: `createScatterPlot`

[[/images/plots/scatterPlot.png]]

### Density Plot

Method: `createDensityPlot`

Parameter: `stacked = FALSE`

[[/images/plots/densityPlot.png]]

Parameter: `stacked = TRUE`

[[/images/plots/densityPlotT.png]]

### Density Rank Plot

Method: `createDensityRankPlot`

[[/images/plots/densityRankPlot.png]]

### Dual Measure Plot

Method: `createDualMeasurePlot`

[[/images/plots/dualMeasurePlot.png]]

### Summary Plot

Method: `createSummaryPlot`

[[/images/plots/summaryPlot.png]]

### Rank Plot

Method: `createRankPlot`

[[/images/plots/rankPlot.png]]

### Box Plot

Method: `createBoxPlot`

Parameter: `violin = FALSE`

[[/images/plots/boxPlotF.png]]

Parameter: `violin = TRUE`

[[/images/plots/boxPlotT.png]]

### Bar Plot

Method: `createBarPlot`

Parameter: `group.color = FALSE`

[[/images/plots/barPlotF.png]]

Parameter: `color.by = problem`

Parameter: `group.color = TRUE`

Parameter: `stacked = FALSE`

[[/images/plots/barPlotT.png]]

Parameter: `color.by = problem`

Parameter: `group.color = TRUE`

Parameter: `stacked = TRUE`

[[/images/plots/barPlotTT.png]]

### Rank Matrix Bar Plot

Method: `createRankMatrixBarPlot`

Parameter: `stacked = TRUE`

[[/images/plots/rankMatrixBarPlot.png]]

Parameter: `stacked = FALSE`

[[/images/plots/rankMatrixBarPlotF.png]]

### Measure Matrix Plot

Method: `createMeasureMatrixPlot`

[[/images/plots/measureMatrixPlot.png]]

### Radar Plot

Method: `createRadarPlot`

[[/images/plots/radarPlot.png]]

### Parallel Coordinates Plot

Method: `createParallelCoordinatesPlot`

[[/images/plots/parallelCoordinatesPlot.png]]

## List Plots

### List Line Plot

Method: `createListLinePlot`

Parameter: `cumulative.function = "id"`

Parameter: `show.histogram = FALSE`

[[/images/plots/listLinePlotId.png]]

Parameter: `cumulative.function = "mean"`

Parameter: `show.histogram = TRUE`

[[/images/plots/listLinePlotMean.png]]

### List Dual Measure Plot

Method: `createListDualMeasurePlot`

Parameter: `regression.line = FALSE`

[[/images/plots/listDualMeasurePlot.png]]

Parameter: `regression.line = TRUE`

[[/images/plots/listDualMeasurePlotT.png]]

### List Box Plot

Method: `createListBoxPlot`

[[/images/plots/listBoxPlot.png]]

### List Scatter Plot

Method: `createListScatterPlot`

[[/images/plots/listScatterPlot.png]]

### List Rank Matrix Bar Plot

Method: `createListRankMatrixBarPlot`

[[/images/plots/listRankMatrixBarPlot.png]]

### List Density Plot

Method: `createListDensityPlot`

[[/images/plots/listDensityPlot.png]]

### List Density Rank Plot

Method: `createListDensityRankPlot`

[[/images/plots/listDensityRankPlot.png]]

### List Measure Matrix Plot

Method: `createListMeasureMatrixPlot`

[[/images/plots/listMeasureMatrixPlot.png]]

## Parameter Plots

### Iteration Dual Measure Plot

Method: `createIterationDualMeasurePlot`

[[/images/plots/iterationDualMeasurePlot.png]]

### Iteration Parameter Plot

Method: `createIterationParameterPlot`

[[/images/plots/iterationParameterPlot.png]]

### Iteration Dual Parameter Plot

Method: `createIterationDualParameterPlot`

Parameter: `plot.area = FALSE`

[[/images/plots/iterationDualParameterPlotF.png]]

Parameter: `plot.area = TRUE`

[[/images/plots/iterationDualParameterPlotT.png]]

### Iteration Scatter Plot

Method: `createIterationScatterPlot`

[[/images/plots/iterationScatterPlot.png]]

### Iteration Box Plot

Method: `createIterationBoxPlot`

[[/images/plots/iterationBoxPlot.png]]

### Iteration Density Plot

Method: `createIterationDensityPlot`

[[/images/plots/iterationDensityPlot.png]]

### Iteration Measure Matrix Plot

Method: `createIterationMeasureMatrixPlot`

[[/images/plots/iterationMeasureMatrixPlot.png]]

## Tuning Plots

### Tuning Line Plot

Method: `createTuningLinePlot`

Parameter: `cumulative.function = "id"`

Parameter: `parameter = none`

[[/images/plots/iterationLinePlotId.png]]

Parameter: `cumulative.function = "mean"`

Parameter: `parameter = "C"`

[[/images/plots/iterationLinePlotMean.png]]

---

[**Next - 5. Example Use Case**](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-5.-Example-Use-Cases)

[**Back - 3.3. Create Plots**](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-3.3.-Create-Plots)