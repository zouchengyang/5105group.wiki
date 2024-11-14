# Sensitivity Analysis
Sensitivity analysis helps determine how changes in input variables affect the output. It identifies key drivers, reduces uncertainty, and validates models.

## Overview of the Python Script
The script performs sensitivity analysis on a GHG emissions model for office buildings in Singapore, using features like property type, energy use, and water intensity.

### Key Steps for Sensitivity Analysis
1. **Feature Selection**: Use Random Forest and XGBoost to identify important features.
2. **Feature Modification**: Modify important features (e.g., ±20%, ±10%) and observe the impact on GHG emissions.
3. **Result Visualization**: Plot the changes to visualize how each feature influences GHG emissions.

![81731432620_ pic](https://github.com/user-attachments/assets/000eb328-3763-4e8d-b22b-de96d4855eef)


### Results
Sensitivity plots show how changes in features like **Electricity Intensity** and **Site EUI** affect GHG emissions, highlighting key factors for reducing emissions.
![71731432565_ pic](https://github.com/user-attachments/assets/5c9dd6ea-3e78-49b4-b4bf-852164ad2a84)

