# Input data structure

In this section we will describe the input data structure for the benchmarkVis package. It consists of a table of the following structure:

| problem | problem.parameter | algorithm | algorithm.parameter | replication | replication.parameter | measure.1 | measure.2 | list.1 | list.2 |
|---|---|---|---|---|---|---|---|---|---|
| factor | list | factor | list | factor | list | numeric | numeric | vector | vector |
| mandatory | mandatory | mandatory | mandatory | mandatory | mandatory | optional | optional | optional | optional |

As you can see, each column has a fixed name and data type. Also some of the columns are optional while others are mandatory.
The table can contain any number of measures and lists. It is just important that at least one column of type measure or list is contained and that the column names start with "measure." / "list.".

One special case occurs if you change algorithm parameters through multiple iterations. If this is the case you need to add the numeric field `iteration` to the algorithm.parameters list of the specified algorithm. It is important that this value is defined for every entry of the algorithm and that no value occurs multiple times.

# Import data

As stated before, there are several ways to use your data in the benchmarkVis package.

### Use a csv file 

The most flexible way is to create your benchmark result as a csv file and import the csv file direclty into the package. This is done through:

``` 
csvImport(PATH.TO.CSV.File)
```

There are just a few rules if you choose this import possibility.

* For the parameter lists your input has to be of following structure:
  ```
  "list(numeric.field = variable, character.field = 'example.string')"
  ```
  Beware that a character input in the list needs a extra single quotation! 
* For the vector columns the input needs to look like:
  ```
  "c(value1, value2, value3)"
  ```

If you are still not exactly sure how to design a compatible csv file take a look at the example file `ml.example.csv` at [Link](https://github.com/collinleiber/benchmarkVis/blob/lkl_new_feature/data/ml.example.csv).
After the import a structure check will be run to see if everything is correct.

### Use a wrapper

Another simple way to use your benchmark data is to create your benchmarks with a R package for which a wrapper is contained in the benchmarkVis package. To see a fill list of compatible wrappers use following function:

```
listWrappers()
```

Also for this approach a structure check will run to see if everything is working as intended.

### Use a R data.table

The third option is to create your data.table directly with R. To see if your table is compatible with the benchmarkVis package it is recommended to run a structure check:

```
checkStructure(data.table)
```

This way you can be certain all methods are working properly.