# Method 1: Direct Emission Factor Calculation Method

## Overview

This method estimates greenhouse gas (GHG) emissions by **directly multiplying resource usage by emission factors**. Emission factors represent the CO₂-equivalent emissions per unit of resource consumption, covering various resource types such as water, electricity, gas, and waste.

### Key Features
1. **Simple to Implement**: Calculates emissions by directly multiplying usage by emission factors.
2. **Flexible**: Supports various resource types with customizable emission factors.
3. **Transparent**: Easy-to-follow process suitable for quick deployment.

---

## Code Implementation

### Class: `EmissionCalculator`

The `EmissionCalculator` class encapsulates the core logic for calculating emissions.

#### 1. Initialization

The constructor initializes the **emission factors** for various resource types:
For instance:  
- **Water:** 0.57 kg CO₂e/m³
- **Electricity:** 0.4733 kg CO₂e/kWh
- **Gas:** 0.244 kg CO₂e/kWh
- **Waste:** 0.2–0.4 kg CO₂e/m³ (average used in calculations)

```python
def __init__(self):
    # Define emission factors
    self.emission_factors = {
        'water': 0.57,  # kg CO2e/m³
        'electricity': 0.4733,  # kg CO2e/kWh
        'gas': 0.244,  # kg CO2e/kWh
        'waste': (0.2, 0.4)  # kg CO2e/m³
    }
```

#### 2. Single Resource Emission Calculation

The `calculate_emission` method calculates emissions for a single resource:

- **Inputs:**
  - `resource`: The resource type (`water`, `electricity`, `gas`, `waste`,etc.).
  - `usage`: Quantity of resource consumed.
- **Output:** Returns the estimated GHG emissions (in kg CO₂e).

```python
def calculate_emission(self, resource, usage):
    if resource == 'waste':
        factor = (self.emission_factors['waste'][0] + self.emission_factors['waste'][1]) / 2
    else:
        factor = self.emission_factors.get(resource, 0)
    
    emission = usage * factor
    return emission
```

#### 3. Total Emissions Calculation

The `calculate_all_emissions` method calculates emissions for all resources and computes the total emissions:

- **Inputs:**
  - `usage_data`: A dictionary of resource usage .
- **Output:** Returns a dictionary containing emissions for each resource and the total emissions.

```python
def calculate_all_emissions(self, usage_data):
    total_emission = 0
    emissions = {}
    for resource, usage in usage_data.items():
        emission = self.calculate_emission(resource, usage)
        emissions[resource] = emission
        total_emission += emission
    emissions['total'] = total_emission
    return emissions
```

## Advantages of the Direct Emission Factor Method

1. **Simplicity:** Easy to implement and ideal for quick emission estimates.
2. **Flexibility:** Emission factors can be updated for regional or standard variations.
3. **Scalability:** Capable of handling multiple resource types and large datasets.