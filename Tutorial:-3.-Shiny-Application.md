All the functionalities of the package are also provided from an interactive shiny application. Therefore just open the `ui.R` or `server.ui` file from the shiny directory from RStudio and click the "Run App" button in the upper right. If you do not use RStudio you can load the benchmarkVis package and run the R command `shiny::runApp('shiny')`.

After the shiny applicaion has been started the first step you need to do is to import your data. First select you import data type and then choose the corresponding csv or Rds file. When the upload is finished you can select the `Manipulate table` entry in the menu on the left. There you can execute aggretaions and transformations to transform the table into the desired structure. The transformed table can be saved as csv file to better share your results. 

Next you need to switch to the `Plots` menu, where you can create all kinds of charts. After a plot type has been chosen and all parameters have been defined the plot will be created in the bottom of the screen. Through the usage of the `plotly` package there is a wide range of interaction possibilities. If you want to save a plot for a later comparison you can insert it into the menu on the left by clicking `Save plot`.

---

[**Next - 3.1. Load Benchmark**](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-3.1.-Load-Benchmark)

[**Back - 2.3. Create Plots**](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-2.3.-Create-Plots)