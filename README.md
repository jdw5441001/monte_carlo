# Monte Carlo Dynamic Pricing for Hotel Revenue Management

A comprehensive Python notebook for simulating hotel demand and optimizing room pricing using Monte Carlo methods and price elasticity modeling.

## Overview

This notebook provides an end-to-end framework for hotel revenue management that:
- Generates realistic synthetic hotel booking data
- Analyzes demand patterns by season, day of week, and lead time
- Calculates price elasticity of demand
- Uses Monte Carlo simulation to forecast demand under different pricing scenarios
- Identifies optimal pricing strategies based on customizable business objectives

## Features

### 1. **Synthetic Data Generation**
- Creates realistic hotel booking data with:
  - Seasonal variations (Very Low, Low, High, Very High seasons)
  - Day-of-week patterns (weekday vs. weekend demand)
  - Lead time booking behavior (same-day, +1 day, +2 days)
  - Dynamic pricing based on occupancy rates
  - Capacity constraints and year-over-year growth trends

### 2. **Demand Modeling**
- Segments demand by season and booking lead time
- Fits statistical distributions for each segment
- Calculates price elasticity using log-log regression
- Models demand uncertainty with normal distributions

### 3. **Monte Carlo Simulation**
- Runs thousands of simulations per price point
- Accounts for:
  - Demand variability
  - Price elasticity effects
  - Capacity constraints
  - Already-booked rooms

### 4. **Pricing Optimization**
- Evaluates multiple pricing scenarios simultaneously
- Optimizes based on different objectives:
  - **Expected Revenue Maximization**: Highest average revenue
  - **Risk-Adjusted Revenue**: Considers downside risk with P10/P50/P90 revenue
  - **Occupancy Target**: Maintains minimum occupancy while maximizing revenue
- Calculates key metrics:
  - Expected revenue and standard deviation
  - Expected bookings and occupancy rate
  - Probability of sellout
  - Expected spoilage (unsold rooms) and spillage (rejected demand)

### 5. **Visualization**
- Comprehensive charts showing:
  - Revenue vs. price curves with uncertainty bands
  - Occupancy vs. price relationships
  - Spoilage and spillage trade-offs
  - Risk-reward profiles

## Requirements

```python
pandas
numpy
matplotlib
seaborn
statsmodels
```

## Usage

### Step 1: Generate Synthetic Data

```python
df = generate_hotel_demand_data(
    start_date='2020-01-01',
    end_date='2025-12-31',
    total_rooms=500,
    yoy_growth_rate=0.03,
    random_seed=42
)
```

### Step 2: Prepare Features

The notebook automatically calculates:
- Lead time (days between booking and check-in)
- Length of stay
- Temporal features (day of week, month)
- Seasonal segments

### Step 3: Fit Demand Models

```python
# Fit distributions by segment
demand_models = {}
for segment in df['segment'].unique():
    segment_data = df[df['segment'] == segment]
    demand_models[segment] = {
        'mean': segment_data.groupby('lead_time')['demand'].mean(),
        'std': segment_data.groupby('lead_time')['demand'].std()
    }
```

### Step 4: Calculate Price Elasticity

```python
model = smf.ols('log_demand ~ log_ADR + C(segment)', data=df).fit()
price_elasticity = model.params['log_ADR']
```

### Step 5: Define Simulation Parameters

```python
SEGMENT = 'very_high_weekend'  # Target segment
LEAD_TIME = 0                   # Same-day booking
CAPACITY = 500                  # Total rooms
ALREADY_BOOKED = 375           # Rooms already sold
```

### Step 6: Run Monte Carlo Simulation

```python
simulated_demand = simulate_demand(
    demand_models, 
    SEGMENT, 
    LEAD_TIME, 
    PRICE=230, 
    n_simulations=10000
)
```

### Step 7: Evaluate Pricing Scenarios

```python
scenario_results = evaluate_pricing_scenarios(
    pricing_models, 
    demand_models, 
    SEGMENT, 
    LEAD_TIME, 
    CAPACITY, 
    ALREADY_BOOKED, 
    n_simulations=10000
)
```

### Step 8: Find Optimal Price

```python
optimal_price, optimal_metrics = find_optimal_price(
    scenario_results, 
    objective='expected_revenue',  # or 'risk_adjusted_revenue', 'occupancy_target'
    risk_tolerance='medium'         # 'low', 'medium', or 'high'
)
```

### Step 9: Visualize Results

```python
visualize_pricing_scenarios(scenario_results)
```

## Key Concepts

### Seasonality Multipliers
- **Very Low** (0.5×): December, January, February
- **Low** (0.75×): March, October, November
- **High** (1.25×): April, May, September
- **Very High** (1.5×): June, July, August

### Day-of-Week Patterns
- **Very Low** (0.6×): Sunday, Monday
- **Low** (0.8×): Tuesday, Wednesday
- **High** (1.2×): Thursday
- **Very High** (1.5×): Friday, Saturday

### Dynamic Pricing Logic
Prices adjust based on occupancy:
- >90% occupancy: 1.5× base price
- >80% occupancy: 1.3× base price
- >70% occupancy: 1.2× base price
- >50% occupancy: 1.1× base price
- <50% occupancy: 1.0× base price

### Price Elasticity
The notebook uses log-log regression to estimate how demand changes with price:
```
log(demand) = β₀ + β₁·log(price) + segment effects
```
The coefficient β₁ represents price elasticity (typically negative, e.g., -0.39).

## Output Metrics

For each pricing scenario, the simulation calculates:

| Metric | Description |
|--------|-------------|
| `expected_revenue` | Mean revenue across all simulations |
| `revenue_std` | Standard deviation of revenue (risk measure) |
| `p10_revenue` | 10th percentile revenue (conservative estimate) |
| `p50_revenue` | Median revenue |
| `p90_revenue` | 90th percentile revenue (optimistic estimate) |
| `expected_bookings` | Mean number of bookings |
| `expected_occupancy` | Mean occupancy rate |
| `prob_sellout` | Probability of reaching ≥95% occupancy |
| `expected_spoilage` | Mean unsold rooms |
| `expected_spillage` | Mean rejected demand due to capacity |

## Business Applications

### Revenue Management
- Set dynamic prices based on remaining inventory and time to check-in
- Balance occupancy goals with revenue maximization
- Understand price-demand trade-offs quantitatively

### Strategic Planning
- Forecast revenue ranges under different pricing strategies
- Assess downside risk for conservative planning
- Identify optimal price points for different market segments

### Scenario Analysis
- Compare outcomes across multiple price points simultaneously
- Evaluate impact of capacity changes or demand shifts
- Support data-driven pricing decisions

## Limitations and Considerations

1. **Model Assumptions**: Assumes demand follows normal distributions and price elasticity is constant
2. **Historical Data**: Real-world implementation requires actual historical booking data
3. **External Factors**: Doesn't account for competitors, events, or market disruptions
4. **Segment Granularity**: Uses simplified seasonal segments; real hotels may have more complex segmentation
5. **Booking Patterns**: Simplified lead time model (0-2 days); actual booking windows are typically longer

## Platform

This notebook was developed for **Databricks** and includes Databricks-specific cell metadata. It can be adapted for Jupyter Notebook or other Python environments by removing the Databricks-specific configurations.

## License

This notebook is provided for educational and analytical purposes.

## Author

Created for hotel revenue management analysis and optimization.

---

For questions or improvements, please refer to the inline documentation within the notebook cells.
