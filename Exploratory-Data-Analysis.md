# Exploratory Data Analysis (EDA)

The script conducts EDA on the processed data to uncover patterns and relationships. Key steps include:

- **Distribution Analysis**: Histograms are plotted to visualize the distribution of GHG emissions, both in raw and log-transformed form. This helps in understanding the spread and skewness of the data, identifying any asymmetries or heavy tails that may require special treatment.

![](https://github.com/zouchengyang/5105group/blob/main/SubgroupA/Visualization/Log-Transformed%20Distribution%20of%20GHG%20Emissions%20(Metric%20Tons%20CO2e).png?raw=true)
  1. The original GHG emissions data has significant skewness, and applying a logarithmic transformation helps reduce this skewness, resulting in a more uniform distribution. This approach helps minimize the bias caused by extreme values (e.g., buildings with very high emissions), making the data more suitable for modeling and predictive analysis.
  2. **Data Aggregation**: The highest bar in the histogram represents approximately 3500 data points concentrated within a specific range, indicating that most buildings have emissions within a relatively narrow range. This type of distribution helps identify the "typical" emission levels for buildings.
  3. **Presence of Outliers**: Although the log transformation reduces skewness, there are still a few data points on the left (0-2.5) and right (>10) sides. These represent buildings with either very low or very high emissions. Further analysis of these outliers may reveal important characteristics related to building type, occupancy, area, and other factors.

- **Outlier Processing**: Outliers are identified and removed based on the IQR (Interquartile Range) method. Removing outliers helps in improving model robustness and avoiding bias that could be introduced by extreme values.
  ![](https://github.com/zouchengyang/5105group/blob/main/SubgroupA/Visualization/outliers.png?raw=true)
  - Most indicators have outliers, which may be due to data entry errors, extreme measurement results, or real-life extreme situations. We choose to process outliers to improve the accuracy and reliability of the model.
  ![](https://github.com/zouchengyang/5105group/blob/main/SubgroupA/Visualization/box-plot-outliers.png?raw=true)
  *The box plot shows that there are still some outliers, but I don't want to delete too many data points, just the most serious outliers. The reasons are:*  
  *1. Preserve the integrity of the data.*  
  *2. Tolerate a certain range of anomalies.*  
  *3. In some cases, the outliers may not be errors. For example, in the energy usage data, some buildings may indeed have very high energy consumption. If these values are consistent with the actual situation, deleting them may be misleading.*  

- **Correlation Analysis**: A correlation matrix and heatmap are generated to visualize relationships between numerical features. This is important for feature selection, as it helps to identify highly correlated variables, which could lead to multicollinearity issues in modeling.
 ![](https://github.com/zouchengyang/5105group/blob/main/SubgroupA/Visualization/Correlation%20Matrix%20of%20Numerical%20Features.png?raw=true)
  - The heatmap shows significant positive correlations between energy consumption metrics (e.g., electricity, natural gas) and GHG emissions. These findings provide a basis for subsequent feature selection, suggesting that energy consumption metrics directly related to emissions should be used for modeling. Additionally, some features, such as building area and energy consumption, also exhibit high correlations, which could lead to multicollinearity issues that need to be addressed during feature selection.

- **Pair Plot Analysis**: Pair plots allow for preliminary observations of key variable relationships, focusing on energy consumption metrics and GHG emissions. This helps in visually detecting patterns and potential interactions between features, which can guide feature engineering.
 ![](https://github.com/zouchengyang/5105group/blob/main/SubgroupA/Visualization/Pairplot%20of%20Key%20Variables%20and%20log%20GHG%20Emissions.png?raw=true)
# Code Overview

Brief description of key functions in `data_processing.py`:

- `plot_log_ghg_distribution(df)`: Plots a histogram of log-transformed GHG emissions.
- `outliers_processing(df, columns)`: Identifies and removes outliers based on the IQR method.
- `plot_correlation_matrix(df)`: Displays a correlation matrix for numerical features.
- `plot_pairplot(df)`: Generates a pair plot for key variables and GHG emissions.