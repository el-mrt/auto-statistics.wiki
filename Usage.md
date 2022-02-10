## Upload Data
* accepted file formats: .csv, .txt
* file encoding: If you run the Shiny app on your local system there should be no complications Default should be sufficient. Note that special characters can cause complications with used packages. So please remove them first.
* seperator: Seperator within your file
* Has Header: Specify whether your file has a header
* NA string: Specify string string in your data which represents missing values
* Decimal symbol: Specify the decimal symbol within your data
* Select target feature: Specify the target feature for your machine learning
* Task name: Specify the name of your task. This title will be shown later in some plots. 
* Factors threshold: Below this number of unique values the feature will be detected as factor
* Select factor columns: Modify the factor features

## Descriptive
* Select feature: Select a feature for which you want to see the following plots
* Histogram: Show the distribution of the selected feature
	+ Bin width: adjust the bin width of the plot
* Scatterplot: Show a scatterplot with respect to the target feature
	+ Point size: Set the size of the points in the scatterplot
	+ Use jitter: This option shifts the points by a small random value. This makes clusters of points more visible
* Statistic summary: Overview of statistical characteristics the feature

## Data Insights
* Correlation Plot: Plot of the correlation within the data. Currently only numeric features are supported 
	+ Method: Select the representation of the correlation values
	+ Type: Select the representation of the matrix
* Feature Importance: Get an initial estimate of which features in the dataset are important for estimating the target feature. For this purpose, a pipeline with different measurements is generated and then the results are presented in a table. The values within the table are the ranks of the feature importance. Next to them are the missing values in the corresponding feature. 

## Missing Data
* Missing values per Feature: Show the number of missing values per feature
	+ x_label linebreak: Set the max number of chars per line within the x labels
	+ Flip Coordinates: Flip the coordinates for a better visualisation
* Missing combinations: Shows which features share missing data in each row
	+ Show top n combinations: show only the top n combinations
	+ x_label linebreak: Set the max number of chars per line within the x labels
	+ Use names: Use the features names in the plot instead of the feature index. Often impractical with larger numbers of variables or long names
	+ Group it: Show "Group" and a number instead of the indices/names
* Missing values distribution: Shows the distribution of missing data of a specified feature with respect to the target feature. Futher it is possible to extend this to a scatterplot and select a second feature.
	+ Feature 1: Feature which should be checked for missing data
	+ Binwidth: Change the width of the bins
	+ Feature 2: Additional Feature to create a scatterplot
	
## Edit Data
* Remove column: select a column to remove from the data
* Remove NAs: remove missing data from a certain feature or the entire dataset

## autoML
* Start
        + starts the automated pipeline
* Save params
        + saves configuration for later use
* Imputation of missings
        + Automatic - will be handled by "robustify" pipeline (currently impute hist) 
        + Omit - observations including missing values will be omited
* Learners
        + Automatic - KNN, SVM XGBoost and Random forest are selected
        + else.. user defined learners are selected
* Benchmark n best learners
        + Of the best performing learners from the initial benchmark users can choose howmany shall be benchmarked again more thouroughly
* Use featureless learner
        + Whether or not a featureless learner is applied to contrast improvment
* Outer resampling - outer resampling (within the benchmark) strategy
        + Auto - with viewer that 100 observations leave one out cross validation is choose, 100 to 499 repeated crossvalidation and 500+ cross validation
        + Else.. user defined resampling strategy is selected
* Measure - performance measure / loss funciton
        + Automatic - on a regression task rmse, on a classification task bacc
        + Else.. user defined measure is selected
* Feature selection
        + Whether or not and if yes, which feature filter is selected
* Perform hyperparameter tuning
        + Whether or not hyper parameter optimization is applied - if no: all subsequent options are not applicable
* Ensemble 
        + Whether or not an ensemble is used, and if so which
* Include autotuner
        + Whether autotuning learners are selected in the benchmark
* Additional base learners
        + Wherther untuned base learners are selected in the benchmark. Just like featureless they can contrast the improvement of the HPO
* Runtime
        + Termination criteria run time in seconds per learner
* Evals
        + Termination criteria evaluations in evaluations per learner
* Method - Tuning method
        + Automatic - random search is selected
        + Else.. user defined tuner is selected
* Inner resampling - inner resampling strategy (HPO loop)

## Report
* Report type: select the type of the report
* Generate: Generate report and show it as a preview
* Download: Download the previewed report

