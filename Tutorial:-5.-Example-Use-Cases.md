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

For an easy interpretation one could for example create following boxplot:

[[/images/plots/largeBoxPlot.png]]

If you want to play with the result yourself you can load the example by:

```r
data(large.benchmark)
```

# Batchtools



# Python: scikit-learn benchmarks



---

[**Next - 6. Contribute to benchmarkVis**](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-6.-Contribute-to-benchmarkVis)

[**Back - 4. Implemented Plots**](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-4.-Implemented-Plots)