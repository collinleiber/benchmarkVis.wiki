To make getting started as easy as possible you can check out our example use cases.

# Large mlr benchmark

The first example is a complex mlr benchmark. With traditional benchmark visualization techniques it is a lot of work to create the amount of charts integrated in the benchmarkVis package.

```r
library(mlr)
library(benchmarkVis)

# Learners
lrns = list(makeLearner("classif.lda"), makeLearner("classif.rpart"),
 makeLearner("classif.xgboost"), makeLearner("classif.randomForest"),
 makeLearner("classif.naiveBayes"), makeLearner("classif.ksvm"), makeLearner("classif.knn"))

# Resampling strategies
rdescs = list(makeResampleDesc("Subsample"), makeResampleDesc("Holdout"),
 makeResampleDesc("CV", iters = 5), makeResampleDesc("LOO"), makeResampleDesc("Bootstrap"))

# Tasks
ring.task = convertMLBenchObjToTask("mlbench.ringnorm", n = 600)
wave.task = convertMLBenchObjToTask("mlbench.waveform", n = 600)
data(BreastCancer, package = "mlbench") # Load data
df = BreastCancer
df$Id = NULL # Remove column
df = na.omit(df) # Remove rows which contain NAs
df[, c(1:9)] = sapply(df[, c(1:9)], as.numeric) # Convert columns to numerics
breast.cancer = makeClassifTask(id = "BreastCancer", data = df, target = "Class")
tasks = list(iris.task, sonar.task, pid.task, ring.task, wave.task, breast.cancer)

# Measures
meas = list(mmce, ber, timetrain, acc, kappa, timepredict)

# Create Benchmarks (you can just choose one resampling strategy for each benchmark)
large.benchmark = data.table()
for (rdesc in rdescs) {
  bmr = benchmark(lrns, tasks, rdesc, meas, show.info = TRUE)
  # Transform result
  benchmarkVis.dt = useMlrBenchmarkWrapper(bmr)
  # Combine single benchmarks
  large.benchmark = rbind(large.benchmark, benchmarkVis.dt)
}

# Check the structure
checkStructure(large.benchmark)
```

The resulting benchmarkVis data table has 18 columns and 210 rows.

For an easy interpretation following boxplot could be created:

[[/images/plots/largeBoxPlot.png]]

If you want to play with the result yourself you can load the example by:

```r
data(large.benchmark)
```

# Batchtools
The second example using batchtools to get a benchmark result. The batchtools use multi-core to run the benchmark.
```R
# Measures
measures = list(mlr::mmce, mlr::ber, mlr::timetrain)
# Algorithms
algorithm = c("classif.randomForest", "classif.rpart", "classif.lda")
# Tasks
wf.task.df = mlbench::mlbench.waveform(500)
wf.task = mlr::makeClassifTask(id = "mlbench.waveform",
                               data = as.data.frame(wf.task.df),
                               target = "classes")
rg.task.df = mlbench::mlbench.ringnorm(500)
rg.task = mlr::makeClassifTask(id = "mlbench.ringnorm",
                               data = as.data.frame(rg.task.df),
                               target = "classes")
tasks = list(mlr::sonar.task, mlr::iris.task, wf.task, rg.task)
# Resample
rdesc = mlr::makeResampleDesc("CV", iters = 2L)

# Learners
learner.names = algorithm
lrn = mlr::makeLearner("classif.randomForest", predict.type = "prob")
learners = lapply(learner.names,  mlr::makeLearner)
rin = mlr::makeResampleDesc("CV", iters = 2L)

# Make and run batch task
reg = batchtools::makeExperimentRegistry(file.dir = NA, make.default = FALSE)
res = mlr::batchmark(
  learners = learners,
  task = tasks,
  resampling = rin,
  measures = measures,
  reg = reg
)

# run our tasks
batchtools::submitJobs(reg = reg)
success = batchtools::waitForJobs(reg = reg)
df = data.frame()
if (!success) {
  warning("failed to execute the jobs")
} else {
  res = reduceBatchmarkResults(reg = reg)
  df = as.data.frame(res)
  dt = data.table::setDT(df)
  groupby = c("problem", "algorithm")
  aggcol = list("mmce", "ber", "timetrain")
  do.agg = function(fun, prefix_str, groupby, aggcol, dt) {
    newtable = aggregate(x = df[, aggcol, with = FALSE],
                         by = df[, groupby, with = FALSE],
                         FUN = eval(parse(text = fun)))
    colnames(newtable) = lapply(
      colnames(newtable),
      FUN = function(colname) {
        if (colname %in% aggcol) {
          newname = paste(prefix_str, ".", colname, "", sep  = "")
        }
        else {
          colname
        }
      }
    )
    return(newtable)
  }
  do.replication.agg = function(fun, prefix_str, groupby, aggcol, dt) {
    append.list = function (x) {
      abc = as.factor(c(x))
      return(abc)
    }
    newtable = aggregate(x = df[, aggcol, with = FALSE],
                         by = df[, groupby, with = FALSE],
                         FUN = append.list)
    colnames(newtable) = lapply(
      colnames(newtable),
      FUN = function(colname) {
        if (colname %in% aggcol) {
          newname = paste(prefix_str, ".", colname, "", sep  = "")
        }
        else {
          colname
        }
      }
    )
    return(newtable)
  }
  # Get replication data
  tmp.df = do.replication.agg(
    fun = "mean",
    prefix_str = "list.replication",
    groupby = c("task.id", "learner.id"),
    aggcol = c("mmce", "ber", "timetrain"),
    dt = data.table::setDT(df)
  )
  agg.df = do.agg(
    fun = "mean",
    prefix_str = "measure",
    groupby = c("task.id", "learner.id"),
    aggcol = c("mmce", "ber", "timetrain"),
    dt = data.table::setDT(df)
  )
  agg.df["list.replication.mmce"] = tmp.df["list.replication.mmce"]
  agg.df["list.replication.ber"] = tmp.df["list.replication.ber"]
  agg.df["list.replication.timetrain"] = tmp.df["list.replication.timetrain"]
  dt = agg.df
}
# Change name
data.table::setnames(dt, old = "task.id", new = "problem")
data.table::setnames(dt, old = "learner.id", new = "algorithm")
# A new datatable with three columns
new.dt = data.table::data.table(
  replication = rep(as.factor("cross-validation"), each = 12),
  algorithm.parameter = rep(list(), each = 12),
  replication.parameter = rep(list("iters" = 2), each = 12)
)
# Combine them
batch.benchmark = data.table::setDT(cbind(dt, new.dt))

# Check the structure
checkStructure(batch.benchmark)
```
If you want to play with the result yourself you can load the example by:

```r
data(batch.benchmark)
```

# Python: scikit-learn benchmarks

With this demonstation we want to show how our package can easily be combined with tools outside of the R language.
For this example we will use the python packages [Penn Machine Learning Benchmarks](https://github.com/EpistasisLab/penn-ml-benchmarks) and [scikit-learn ](http://scikit-learn.org/).

Python code (example from pmlb):
```python
from sklearn.linear_model import LogisticRegression
from sklearn.naive_bayes import GaussianNB
from sklearn.model_selection import train_test_split

from pmlb import fetch_data, classification_dataset_names

import pandas as pd
import csv

logit_test_scores = []
gnb_test_scores = []
data_size = []

# Classify multiple problem datasets
for classification_dataset in classification_dataset_names[0:12]:
    X, y = fetch_data(classification_dataset, return_X_y=True)
    train_X, test_X, train_y, test_y = train_test_split(X, y)

    # Our algorithms
    logit = LogisticRegression()
    gnb = GaussianNB()
    
    logit.fit(train_X, train_y)
    gnb.fit(train_X, train_y)

    # Save results
    logit_test_scores.append(logit.score(test_X, test_y))
    gnb_test_scores.append(gnb.score(test_X, test_y))
    data_size.append(len(X))

# Create dataframe
problem_parameter = list(map(lambda x: "list(size = %s)" % x, data_size))
df = pd.DataFrame(data = 
                     {"problem": classification_dataset_names[0:12] * 2,
                     "problem.parameter": problem_parameter * 2,
                     "algorithm": ["logisticRegression"] * 12 + ["GaussianNB"] * 12,
                     "measure.accuracy": logit_test_scores + gnb_test_scores})
# Save CSV
df.to_csv("PATH\pmlb.csv", index = False, quoting = csv.QUOTE_NONNUMERIC)
```

All you have to do now is to load the created csv file from the shiny application or with following command from R:

```R
library(benchmarkVis)

csvImport("PATH/pmlb.csv")
```

As you can see the data structure is very flexible and can be used from all kinds of programming languages.

---

[**Next - 6. Contribute to benchmarkVis**](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-6.-Contribute-to-benchmarkVis)

[**Back - 4. Implemented Plots**](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-4.-Implemented-Plots)