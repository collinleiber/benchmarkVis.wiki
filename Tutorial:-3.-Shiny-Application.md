All the functionalities of the package are also provided from an interactive shiny application. Therefore just open the `ui.R` or `server.ui` file from the shiny directory from within RStudio and click the "Run App" button in the upper right. Alternatively - if you do not use RStudio - you can simply load the benchmarkVis package and run the R command `shiny::runApp('shiny')` in the console.

After the shiny applicaion has been started the first step you need to do is to import your data. First select you import data type and then choose the corresponding csv, json or Rds file. When the upload is finished you can select the `Data table` entry in the menu on the left. There you can apply aggretation and transformation functions on table columns to transform the table to suit your needs regarding what exactly you want to analyse and plot. The transformed table can be saved as csv or PDF file to better share your results (you can also print out the table directly from the app). 

Next you need to switch to the `Plots` menu, where you can create different charts, for both original data and your transformed table. After a plot type has been chosen and all parameters have been defined the plot will be created in the bottom of the screen. Through the usage of the `plotly` package there is a wide range of interaction possibilities. If you want to save a plot for a later comparison in the app you can do so by clicking `Save this plot in 'Saved Plots'`.

---

[**Next - 3.1. Load Benchmark**](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-3.1.-Load-Benchmark)

[**Back - 2.2. Create Plots**](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-2.2.-Create-Plots)