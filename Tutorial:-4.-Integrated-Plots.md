As mentioned in chapter [2.3. Create Plots](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-2.3.-Create-Plots) you can see a full list of all available plots with the method:

```
listPlots()
```

These are devided into the categories:

* Measure
* List
* Iteration

In this chapter we want to show a few examples of the charts already implemented in the benchmarkVis package.

# Examples

## Measure Plots

### Scatter Plot

Method: `createScatterPlot`

[[/images/scatterPlot.png]]

### Rank Plot

Method: `createRankPlot`

[[/images/rankPlot.png]]

### Box Plot

Method: `createBoxPlot`

Parameter: `violin = FALSE`

[[/images/boxPlotF.png]]

Parameter: `violin = TRUE`

[[/images/boxPlotT.png]]

### Bar Plot

Method: `createBarPlot`

Parameter: `group.problems = FALSE`

[[/images/barPlotF.png]]

Parameter: `group.problems = TRUE`

[[/images/barPlotT.png]]

### Rank Matrix Bar Plot

Method: `createRankMatrixBarPlot`

[[/images/rankMatrixBarPlot.png]]

### Radar Plot

Method: `createRadarPlot`

[[/images/RadarPlot.png]]

### Parallel Coordinates Plot

Method: `createParallelCoordinatesPlot`

[[/images/parallelCoordinatesPlot.png]]

## List Plots

### List Line Plot

Method: `createListLinePlot`

Parameter: `cumulative.function = "id"`

[[/images/listLinePlotId.png]]

Parameter: `cumulative.function = "mean"`

[[/images/listLinePlotMean.png]]

### List Rank Matrix Bar Plot

Method: `createListRankMatrixBarPlot`

[[/images/listRankMatrixBarPlot.png]]

### List Density Plot

Method: `createListDensityPlot`

[[/images/listDensityPlot.png]]

## Iteration Plots

### Iteration Line Plot

Method: `createIterationLinePlot`

Parameter: `cumulative.function = "id"`

[[/images/iterationLinePlotId.png]]

Parameter: `cumulative.function = "mean"`

[[/images/iterationLinePlotMean.png]]

### Iteration Parameter Plot

Method: `createIterationParameterPlot`

[[/images/iterationParameterPlot.png]]

### Iteration Dual Parameter Plot

Method: `createIterationDualParameterPlot`

Parameter: `plot.area = FALSE`

[[/images/iterationDualParameterPlotF.png]]

Parameter: `plot.area = TRUE`

[[/images/iterationDualParameterPlotT.png]]

---

[**Next - 5. Contribute to benchmarkVis**](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-5.-Contribute-to-benchmarkVis)

[**Back - 2.3. Create Plots**](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-2.3.-Create-Plots)

[**Back - 3.4. Integrate Local Plots**](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-3.4.-Integrate-Local-Plots)