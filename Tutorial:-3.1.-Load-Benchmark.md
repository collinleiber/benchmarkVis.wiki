On the `Import` tab you can upload your benchmark as a csv, json or Rds file. Besides one of the already implemented wrappers may be used (in this case you have only to save your benchmark results in microbenchmark, mlr benchmark, mlr tuning or rbenchmark format and pass the file to the app, but don't forget to select the proper format so that the file is processed properly): 

[[/images/shiny/1_import_tab.png]]

After you have chosen both data format and file path, the data can be submitted:

[[/images/shiny/2_submit.png]]

If you decide to work with another benchmark, just click on `Upload new data` and the input will be reset:

[[/images/shiny/3_upload_new_data.png]]

You can also hover on the question mark in the upper right corner if you feel lost (there is one on each tab):

[[/images/shiny/4_help.png]]

Now that the app knows which data you want to use, you can go to the next tab and do some manipulations with the table or start plotting ([Plots tab](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-3.3.-Create-Plots))

---

[**Next - 3.2. Manipulate Table**](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-3.2.-Manipulate-Table)

[**Back - 3. Shiny Application**](https://github.com/collinleiber/benchmarkVis/wiki/Tutorial:-3.-Shiny-Application)