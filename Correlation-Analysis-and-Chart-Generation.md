# Exploring Relationships Between Key Variables and GHG Emissions

To gain a deeper understanding of the factors influencing GHG emissions, the following analyses were conducted. These steps help in forming preliminary hypotheses about the relationships between key variables and GHG emissions, providing valuable insights for feature selection and model building.

- **Density Plots by Building Type**: The distribution of log-transformed GHG emissions across different building types is visualized using density plots, revealing variations among different categories. This analysis helps us understand how building types influence emissions, highlighting specific building categories that might contribute more significantly to emissions. Such insights are crucial for targeting emission reduction strategies.
![](https://github.com/zouchengyang/5105group/blob/main/SubgroupA/Visualization/Density%20Plot%20of%20Log-Transformed%20GHG%20Emissions%20by%20Building%20Type.png?raw=true)

*1.This chart shows the density distribution of log-transformed GHG emissions for different building types.*

*2.Multifamily Housing has the narrowest distribution with the highest peak, indicating that most multifamily housing buildings have relatively low and concentrated emissions.*

*3.Office and Non-Refrigerated Warehouse have a wider distribution, suggesting higher variability in emissions. Office buildings generally have higher emissions compared to multifamily housing.*

*4.Other building types have a more even and broader distribution, likely due to the diverse purposes and scales of these buildings.*


- **Analysis by Building Age**: A heatmap is generated to show the relationship between building age groups and GHG emissions. This helps in identifying trends based on building vintage, providing insights into whether older or newer buildings tend to have higher emissions. These findings are particularly useful for policy recommendations, such as prioritizing retrofitting initiatives for older buildings to reduce emissions.
![](https://github.com/zouchengyang/5105group/blob/main/SubgroupA/Visualization/Heatmap-%20Building%20Age%20vs%20GHG%20Emissions.png?raw=true)

*1. The heatmap shows the relationship between different building age groups and GHG emissions.*

*2. Buildings aged **0-10 years** have relatively low emissions, while buildings aged **21-50 years** have the highest emissions, especially in the **41-50 year** group.*

*3. Emissions from buildings over **50 years** old slightly decrease, possibly due to retrofits or reduced usage due to their age.*

*4. These findings suggest that prioritizing energy efficiency improvements for buildings aged **20-50 years** could be an effective emissions reduction strategy.*


- **Box Plots by Building Count and Occupancy**: Box plots are used to analyze GHG emissions by the number of buildings and occupancy rates, highlighting differences in emissions based on these factors. Understanding the impact of building density and utilization on overall emissions can help in creating more efficient building management strategies. It also aids in developing targeted interventions to optimize occupancy and reduce emissions in densely populated building clusters.
![](https://github.com/zouchengyang/5105group/blob/main/SubgroupA/Visualization/Boxplot-%20Number%20of%20Buildings%20vs%20GHG%20Emissions.png?raw=true)

*1. The box plot shows GHG emissions under different occupancy rates.*

*2. GHG emissions increase with higher occupancy rates, especially for buildings with **51-75%** occupancy, which show a higher median emission level.*

*3. For buildings in the **76-100%** occupancy group, while emissions are higher, there is also more variation, possibly due to inefficient energy usage in some high-occupancy buildings.*

*4. These results indicate that optimizing energy management in highly occupied buildings can effectively reduce emissions.*


![](https://github.com/zouchengyang/5105group/blob/main/SubgroupA/Visualization/Boxplot-%20Occupancy%20vs%20GHG%20Emissions.png?raw=true)

*1. The box plot shows GHG emissions under different occupancy rates.*

*2. GHG emissions increase with higher occupancy rates, especially for buildings with **51-75%** occupancy, which show a higher median emission level.*

*3. For buildings in the **76-100%** occupancy group, while emissions are higher, there is also more variation, possibly due to inefficient energy usage in some high-occupancy buildings.*

*4. These results indicate that optimizing energy management in highly occupied buildings can effectively reduce emissions.*


Overall, these charts help to reveal the relationships between key variables such as building type, age, occupancy rate, and building count with GHG emissions. These insights are valuable for formulating building management and energy retrofit policies.

# Code Overview
Brief description of key functions in `data_processing.py`:

- `plot_density_by_building_type(df)`: Plots density of GHG emissions by building type.
- `create_age_group(df)`: Categorizes buildings by age group and plots GHG emissions by age.
- `plot_box_by_building_count(df)`: Box plot of GHG emissions by the number of buildings.
- `plot_box_by_occupancy(df)`: Box plot of GHG emissions by occupancy rate.





