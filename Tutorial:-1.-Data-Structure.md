# Input data structure

In this section we will describe the input data structure for the benchmarkVis package. It consists of a table of the following structure:

| problem | problem.parameter | algorithm | algorithm.parameter | replication | replication.parameter | measure.1 | measure.2 | list.1 | list.2 |
|---|---|---|---|---|---|---|---|---|---|
| factor | list | factor | list | factor | list | numeric | numeric | vector | vector |
| mandatory | mandatory | mandatory | mandatory | mandatory | mandatory | optional | optional | optional | optional |

As you can see, each column has a fixed name and data type. Also some of the columns are optional while others are mandatory.
The table can contain any number of measures and lists. It is just important that at least one column of type measure or list is contained and that the column names start with "measure." / "list.".

One special case occurs if you change algorithm parameters through multiple iterations. If this is the case you need to add the numeric field `iteration` to the algorithm.parameters list of the specified algorithm. It is important that this value is defined for every entry of the algorithm and that no value occurs multiple times.

---

[**Next - R Shell**](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-2.-R-Shell)

[**Next - Shiny Application**](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-3.-Shiny-Application)

[**Back - Data Structure**](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-1.-Data-Structure)