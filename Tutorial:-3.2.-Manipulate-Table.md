The `Data table` tab provides an interactive data table as well as possibilities for its transformation with R basic or user-defined functions. 

**Aggregation**
Choose columns for grouping, an aggregation function (you can also apply more than one at once, the functions should be separated by a comma (,)) as well as columns you want to aggregate. Aggregation function could be one of R basic aggregation functions like _mean_, _sd_, _var_ etc. or your own function. In this case you have to write the function code directly in to the text input field `Aggregation Function`, e.g. `function(x) {sum(x)}`). Note: only valid aggregation functions will have some effect on the table, i.e. your function should return one numeric value for a given vector of numeric values.

[[/images/shiny/5_aggregation.png]]

**Transformation**
Transformation works very similar to aggregation. Allowed are transformations of:
* a list of numeric values ("measure." columns)  to a list of numeric values (of the same length, i.e. a map function to be applied on each element of the list)
* a list of lists of numeric values ("list." columns) to a list of numeric values (i.e. an aggregation function to be applied on each element of each list in the list)
* a list of lists of numeric values ("list." columns) to a list of lists of numeric values (i.e., a map function) 

[[/images/shiny/5_transformation.png]]
---

[**Next - 3.3. Create Plots**](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-3.3.-Create-Plots)

[**Back - 3.1. Load Benchmark**](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-3.1.-Load-Benchmark)