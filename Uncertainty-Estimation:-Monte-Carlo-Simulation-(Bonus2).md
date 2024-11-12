# Uncertainty Estimation: Monte Carlo Simulation (Bonus2)

## Task Description

This section explains how to estimate uncertainty in GHG emissions using Monte Carlo simulation. The method generates random emission factors based on predefined distributions and simulates emissions over multiple iterations to quantify uncertainty. The following steps outline the process:

## Implementation Steps

### 1. Define Emission Factors with Distributions

Define the emission factors for each resource with their respective probability distributions. In this example, a normal distribution is used with specified mean and standard deviation values.

```python
emission_factors = {
    'electricity': {'distribution': 'normal', 'mean': 0.4733, 'std': 0.03},  # kg CO2e/kWh
    'natural_gas': {'distribution': 'normal', 'mean': 0.244, 'std': 0.02},  # kg CO2e/kWh
    'water': {'distribution': 'normal', 'mean': 0.57, 'std': 0.05}  # kg CO2e/m³
}
```

### 2. Set Simulation Parameters
Specify the number of Monte Carlo simulation iterations and prepare a list to store the results.

```python
# Number of simulations
n_simulations = 1000

# Store simulation results
simulation_results = []
```

Perform Monte Carlo Simulation
For each simulation iteration:
*Generate random emission factors based on the specified distributions.*

*Calculate total emissions for each building using the generated random factors.*
```python
for i in range(n_simulations):
    # Generate random emission factors
    random_factors = {}
    for key, value in emission_factors.items():
        if value['distribution'] == 'normal':
            random_factors[key] = np.random.normal(value['mean'], value['std'])

    # Calculate emissions for each building in the dataset
    emissions = []
    for index, row in converted_data.iterrows():
        total_emission = (
            row['Total Electricity Use (kWh)'] * random_factors['electricity'] +
            row['Total Natural Gas Use (kWh)'] * random_factors['natural_gas'] +
            row['Total Water Use (m³)'] * random_factors['water']
        )
        emissions.append(total_emission)

    # Store total emissions for this simulation
    simulation_results.append(emissions)
```
### 3.Analyze Simulation Results

Convert the simulation results into a NumPy array and calculate key statistical metrics:

- **Mean emissions**
- **Standard deviation of emissions**
- **95% confidence interval** (2.5th and 97.5th percentiles)

```python
# Convert results to a numpy array
simulation_results = np.array(simulation_results)

# Calculate statistics
mean_emission = np.mean(simulation_results, axis=0)
std_emission = np.std(simulation_results, axis=0)
percentile_95 = np.percentile(simulation_results, [2.5, 97.5], axis=0)
```

### 4.Summarize Results in a DataFrame
Create a DataFrame to display the uncertainty estimation results, including mean, standard deviation, and 95% confidence interval for GHG emissions.

```python
# Create a summary DataFrame
uncertainty_estimation = pd.DataFrame({
    'Mean GHG Emission (kg CO2e)': mean_emission,
    'Standard Deviation (kg CO2e)': std_emission,
    '95% Confidence Lower Bound (kg CO2e)': percentile_95[0],
    '95% Confidence Upper Bound (kg CO2e)': percentile_95[1]
})
```

### Summary

This Monte Carlo simulation-based uncertainty estimation provides insights into the variability of GHG emissions due to the stochastic nature of emission factors. The results include the mean emissions, standard deviation, and confidence intervals, allowing stakeholders to understand the potential range of emissions and make informed decisions.

![](https://github.com/zouchengyang/5105group/blob/main/SubgroupA/Visualization/99.png?raw=true)
*·The boxplot for electricity usage shows that most buildings consume between 0.5M and 1.0M kWh of electricity.*  
*·The natural gas usage box has a wide range, from approximately 0.5M to 2.5M kWh, indicating significant differences in usage across buildings.*  
*·The water usage data shows considerable dispersion, with some buildings consuming very high amounts of water, reaching up to 60,000 m³.*  

**Identify High Energy-Consuming Buildings and Optimize Management:**  
*The outliers (whether electricity, natural gas, or water) represent buildings with high energy consumption, which may have energy management issues or inefficient equipment.Customers can conduct in-depth investigations of these buildings, analyze their specific use and energy consumption patterns, and develop energy-saving plans or upgrade equipment to reduce energy consumption.*  

![](https://github.com/zouchengyang/5105group/blob/main/SubgroupA/Visualization/Distribution%20of%20Mean%20GHG%20Emissions%20(Monte%20Carlo%20Simulations).png?raw=true)
*1. Histogram of Average GHG Emissions per Building: The distribution of emissions shows a certain skewness, with a peak concentrated in the lower emission range, meaning that the average emissions for most buildings are relatively low. On the right side, we see some higher emission values, indicating that a few buildings have significantly higher emissions, which may be related to their size, usage intensity, or other factors. If a building's GHG emissions exceed the average, it may require targeted optimization, such as improving energy efficiency to reduce the overall carbon footprint.*  

![](https://github.com/zouchengyang/5105group/blob/main/SubgroupA/Visualization/GHG%20Emissions%20with%2095%25%20Confidence%20Interval%20for%20Each%20Building.png?raw=true)
*2. GHG Emissions per Building with 95% Confidence Interval: This chart shows the greenhouse gas emissions (GHG) for each building along with their 95% confidence intervals. Each blue dot represents the average emissions of a building, while the red error bars indicate the estimated confidence intervals. Most buildings' emissions are concentrated within a certain range, but some have longer error bars, suggesting higher uncertainty in the emission estimates, likely due to significant variations in energy usage. By identifying buildings with high uncertainty in emission estimates, customers can focus on analyzing energy management strategies for these buildings and consider more refined management approaches to reduce emission uncertainty.*  
