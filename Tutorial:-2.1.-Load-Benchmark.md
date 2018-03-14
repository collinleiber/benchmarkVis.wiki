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

---

[**Next - 2.2. Manipulate Table**](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-2.2.-Manipulate-Table)

[**Back - 2. R Shell**](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-2.-R-Shell)