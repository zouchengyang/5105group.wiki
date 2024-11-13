Overview

This wiki provides a detailed overview of the workflow for training and deploying a machine learning model using Python. The primary goal is to ensure consistency in feature selection and achieve an efficient, reproducible process for model training, evaluation, and deployment. This workflow includes data preparation, model training, hyperparameter tuning, feature importance analysis, and model saving.

**1. Data Preparation**

The data preparation step involves reading the dataset and selecting relevant features. In this workflow, we use a set of features that have been identified as crucial to predicting the target variable GHG Emissions.

Code: [data_preparation.py](https://github.com/zouchengyang/5105group/blob/main/SubgroupA/Machine%20Learning%20Models/data_preparation.py)

* The data is read from a CSV file ([data_clean.csv](https://github.com/zouchengyang/5105group/blob/main/SubgroupA/Dataset/data_clean.csv)).

* Features selected:
   * 'Primary Property Type - Self Selected',
   * 'Largest Property Use Type',
   * 'Primary Property Use Type - Gross Floor Area (ft²)',
   * 'Year Built',
   * 'Number of Buildings - Self-reported',
   * 'Occupancy',
   * 'Water Intensity (All Water Sources) (gal/ft²)',
   * 'age',
   * 'age_group',
   * 'Occupancy_group',
   * 'Latitude',
   * 'Longitude',
   * 'Site EUI (kBtu/ft²)',
   * 'Weather Normalized Site Electricity Intensity (kWh/ft²)',
   * 'Weather Normalized Site Natural Gas Intensity (therms/ft²)',
   * 'Water Use (All Water Sources) (kgal)'

* Target variable: 'GHG Emissions'

**2. Data Splitting**

The dataset is then split into training and testing sets using an 80-20 split.

Code: [split_data.py](https://github.com/zouchengyang/5105group/blob/main/SubgroupA/Machine%20Learning%20Models/split_data.py)

* Function split_data() is used to split the features and target variable into training and testing datasets.

**3. Preprocessing**

Data preprocessing includes imputing missing values and scaling numerical features.

Code: [create_preprocessor.py](https://github.com/zouchengyang/5105group/blob/main/SubgroupA/Machine%20Learning%20Models/create_preprocessor.py)

* Numerical features are preprocessed with a SimpleImputer (mean strategy) and StandardScaler for scaling.

* No categorical features are used in this workflow.

**4. Model Training**

Four machine learning models are trained: Linear Regression, Decision Tree, Random Forest, and XGBoost.

Code: [train_models.py](https://github.com/zouchengyang/5105group/blob/main/SubgroupA/Machine%20Learning%20Models/train_models.py)

* The function train_models() is used to train and evaluate models using pipelines.

* Models are evaluated using MSE, RMSE, and R² score.

**5. Hyperparameter Tuning**

Hyperparameter tuning is performed using GridSearchCV for both Random Forest and XGBoost to find the optimal parameters.

Code: [perform_grid_search.py](https://github.com/zouchengyang/5105group/blob/main/SubgroupA/Machine%20Learning%20Models/perform_grid_search.py)

GridSearchCV is used to search over hyperparameter grids for both models, using negative mean squared error as the scoring metric.

**6. Feature Importance Analysis**

Feature importance is analyzed for the Random Forest and XGBoost models to understand which features have the most impact.

Code: [feature_importance.py](https://github.com/zouchengyang/5105group/blob/main/SubgroupA/Machine%20Learning%20Models/feature_importance.py)

* The function get_feature_importance() calculates the importance of each feature in the model.

* Note that this analysis is for reference only and does not affect the selected features used in the final model.

**7. Final Model Selection and Deployment**

Based on the model evaluation metrics (MSE, RMSE, and R² score), Random Forest was chosen as the final model for deployment.

The final model only uses the six selected features that were manually specified: Primary Property Use Type - Gross Floor Area (ft²), Weather Normalized Site Electricity Intensity (kWh/ft²), Weather Normalized Site Natural Gas Intensity (therms/ft²), Site EUI (kBtu/ft²), Latitude, and Longitude.

**8. Model Saving**

The best model (Random Forest in this case) is saved as a .pkl file for later use.

Code: [save_model.py](https://github.com/zouchengyang/5105group/blob/main/SubgroupA/Machine%20Learning%20Models/save_model.py)

Function save_model() is used to save the trained model to a file named '[best_rf_model.pkl](https://github.com/zouchengyang/5105group/blob/main/SubgroupA/Machine%20Learning%20Models/best_rf_model.pkl.zip)'.

**Conclusion**

This workflow ensures a consistent and reproducible approach to model training, evaluation, and deployment by always using a predefined set of features and focusing on simplicity and clarity. The Random Forest model was ultimately chosen for its strong performance, and it has been saved and prepared for deployment in applications where greenhouse gas emissions predictions are needed.

For any questions or further modifications to the workflow, contributors are encouraged to add new sections or reach out to project maintainers.

