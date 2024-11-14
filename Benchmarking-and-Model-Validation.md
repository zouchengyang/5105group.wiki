# Validation System
The validation system is used to verify that predicted GHG emissions for buildings fall within established benchmarks. This system helps ensure that the model predictions are reliable and align with expected emission ranges for different building types.

## Overview of the Python Script
The provided script validates predicted GHG emissions for various building types using benchmarks and K-Fold Cross-Validation. The goal is to assess whether the predictions are within an acceptable range, defined by emission factor benchmarks for each building type.

### Key Steps for Validation
1. **Benchmark Definition**: Define emission factor benchmarks for each building type based on the energy benchmarking data from the NYC 2023 Municipal Report. These benchmarks are established using average GHG emissions intensity values for different types of municipal properties.

2. **Data Preparation**: Load the building data and predicted GHG emissions. Add benchmark values for each building based on its type using the emission benchmarks from the report.

<img width="893" alt="截屏2024-11-14 13 28 47" src="https://github.com/user-attachments/assets/2ff9b096-57d9-4b83-ad67-294c3cdaac5a">

3. **Validation Using K-Fold Cross-Validation**: Perform 5-fold cross-validation to check if the predicted emissions fall within the benchmark range for each building type. Calculate the percentage of buildings that meet the criteria for each fold.
![121731432834_ pic](https://github.com/user-attachments/assets/92783048-1715-448d-9088-af5cbd591230)

### Results
 * Total Folds: 5
    * Percentage Within Benchmark (Per Fold): 67.15%, 65.41%, 66.86%, 66.57%, 65.12%
    * Overall Average Percentage Within Benchmark: 66.22%



