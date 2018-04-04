To make getting started as easy as possible you can check out our example use cases.

# Large mlr benchmark

```r
library(mlr)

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
```r
library(ParamHelpers)
library(mlr)
library(data.table)
library(batchtools)
library(mlbench)


measures = list(mlr::mmce, mlr::ber, mlr::timetrain)
algorithm = c("classif.randomForest", "classif.rpart", "classif.lda")
wf.task.df = mlbench::mlbench.waveform(500)
wf.task = makeClassifTask(id = "mlbench.waveform",
                          data = as.data.frame(wf.task.df),
                          target = "classes")
rg.task.df = mlbench::mlbench.ringnorm(500)
rg.task = makeClassifTask(id = "mlbench.ringnorm",
                          data = as.data.frame(rg.task.df),
                          target = "classes")
dataset = list(mlr::sonar.task, mlr::iris.task, wf.task, rg.task)
rdesc = mlr::makeResampleDesc("CV", iters = 2L)

tasks = dataset
learner.names = algorithm
lrn = makeLearner("classif.randomForest", predict.type = "prob")
learners = lapply(learner.names, makeLearner)
rin = makeResampleDesc("CV", iters = 2L)

reg = makeExperimentRegistry(file.dir = NA, make.default = FALSE)
res = batchmark(
  learners = learners,
  task = tasks,
  resampling = rin,
  measures = measures,
  reg = reg
)

submitJobs(reg = reg)
success = waitForJobs(reg = reg)
df = data.frame()
if (!success) {
  warning("failed to execute the jobs")
} else {
  res = reduceBatchmarkResults(reg = reg)
  df = as.data.frame(res)
  dt = setDT(df)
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
      abc = as.vector(x)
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
  tmp.df = do.replication.agg(
    fun = "mean",
    prefix_str = "list.replication",
    groupby = c("task.id", "learner.id"),
    aggcol = c("mmce", "ber", "timetrain"),
    dt = setDT(df)
  )
  agg.df = do.agg(
    fun = "mean",
    prefix_str = "measure",
    groupby = c("task.id", "learner.id"),
    aggcol = c("mmce", "ber", "timetrain"),
    dt = setDT(df)
  )
  agg.df["list.replication.mmce"] = tmp.df["list.replication.mmce"]
  agg.df["list.replication.ber"] = tmp.df["list.replication.ber"]
  agg.df["list.replication.timetrain"] = tmp.df["list.replication.timetrain"]
}
agg.df
print(agg.df)
new.cols.replication = rep(as.factor("cross-validation"), each = 12)
new.cols.algorithm.parameter = list()
i = 1
for (i in 1:12) {
  new.cols.algorithm.parameter[[i]] = list()
}
new.cols.replication.parameter = list()
i = 1
for (i in 1:12) {
  new.cols.replication.parameter[[i]] = list("iters" = 2)
}
agg.df[, "replication"] = new.cols.replication
agg.df[, "algorithm.parameter"] = new.cols.algorithm.parameter
agg.df[, "replication.parameter"] = new.cols.replication.parameter
agg.df

colnames(agg.df)[which(colnames(agg.df) == "task.id")] = "problem"
colnames(agg.df)[which(colnames(agg.df) == "learner.id")] = "algorithm"

agg.df[, "problem.parameter"] = list(
  list(target = 'classes'),
  list(target = 'Species'),
  list(target = 'classes'),
  list(target = 'classes'),
  list(target = 'classes'),
  list(target = 'Species'),
  list(target = 'classes'),
  list(target = 'classes'),
  list(target = 'classes'),
  list(target = 'Species'),
  list(target = 'classes'),
  list(target = 'classes'),
  list(target = 'classes'),
  list(target = 'Species'),
  list(target = 'classes'),
  list(target = 'classes')
)

dt = setDT(agg.df)
checkStructure(dt)
```

# Python: scikit-learn benchmarks



---

[**Next - 6. Contribute to benchmarkVis**](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-6.-Contribute-to-benchmarkVis)

[**Back - 4. Implemented Plots**](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-4.-Implemented-Plots)