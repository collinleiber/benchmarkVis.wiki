The main feature of the package is to create different kinds of plots. These can roughly be devided into three groups:

* Measure plots
* List plots
* Iteration plots

Following list gives an overview about all implemented plots and their corresponding group.

| Measure Plot | List Plot | Iteration Plot |
|---|---|---|
| Dual Measure Plot | Dual Measure Plot | Dual Measure Plot |
| Measure Matrix Plot | Measure Matrix Plot | Measure Matrix Plot |
| Box Plot | Box Plot | Box Plot |
| Scatter Plot | Scatter Plot | Scatter Plot |
| Density Plot | Density Plot | Density Plot |
| Summary Plot | Line Plot | Line Plot |
| Rank Matrix Bar Plot | Rank Matrix Bar Plot | Parameter Plot |
| Density Rank Plot | Density Rank Plot | Dual Parameter Plot |
| Parallel Coordinates Plot | | |
| Radar Plot | | |
| Rank Plot | | |
| Bar Plot | | |

There is no guarantee that the list provided above is up to date. 
To see a full list with all possible charts use the method:

```r
listPlots()
```

If you just want to get a list with the plots that are usable with your input data table use:

```r
getValidPlots(data.table)
```

# Create Plot

The creation of a benchmark visualization is pretty simple. Examples:

```r
createBarPlot(table, "measure")
createListLinePlot(table, "list", "min", TRUE)
```

The result can look like:

[[/images/plots/barPlotF.png]]

# Plot parameters

If you don't know the needed arguments of a specific plot, take a look into the package documentation. As most of the plots are created with plotly you can interactivly change the visualization.

To get more infomration about the components of your data table execude following commands:

```
getMeasures(data.table)
getLists(data.table)
getIterationAlgorithms(data.table)
getMainColumns(data.table)
getParameterColumns(data.table)
```

---

[**Next - 3. Shiny Application**](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-3.-Shiny-Application)

[**Back - 2.1. Load Benchmark**](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-2.1.-Load-Benchmark)