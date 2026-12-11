# AI-Based-Supply-Chain-Optimization
Machine Learning-based demand forecasting integrated with Linear Programming for cost-efficient warehouse-to-store allocation and supply chain optimization.

## Project Overview
This project integrates Machine Learning-based demand forecasting with Linear Programming to optimize warehouse-to-store product allocation and minimize transportation costs.

The system predicts future retail store demand and uses optimization techniques to determine the most cost-efficient distribution plan.

## Technologies Used
- Python
- Pandas and NumPy
- Scikit-learn
- SciPy (Linear Programming)
- Matplotlib
- Jupyter Notebook

## Project Workflow
1. Generate synthetic historical demand data.
2. Perform exploratory data analysis.
3. Apply One-Hot Encoding for store identification.
4. Train a Linear Regression demand forecasting model.
5. Predict next-week demand for five retail stores.
6. Integrate predicted demand into a transportation optimization model.
7. Calculate optimal warehouse-to-store allocation.
8. Validate warehouse capacities and store demand fulfilment.

## Machine Learning Performance

| Metric | Result |
|---|---:|
| MAE | 6.52 |
| RMSE | 8.62 |
| R² Score | 0.9883 |

*Metrics are based on a synthetic dataset and a random train-test split.*

## Supply Chain Optimization Results

| KPI | Result |
|---|---:|
| Number of Warehouses | 3 |
| Number of Retail Stores | 5 |
| Total Forecasted Demand | 1,402 units |
| Minimum Transportation Cost | ₹5,496 |
| Demand Fulfilment | 100% |
| Warehouse Capacity | 1,500 units |

## Optimal Warehouse Allocation

| Warehouse | S1 | S2 | S3 | S4 | S5 |
|---|---:|---:|---:|---:|---:|
| W1 | 222 | 180 | 0 | 0 | 0 |
| W2 | 0 | 118 | 282 | 0 | 0 |
| W3 | 0 | 0 | 36 | 190 | 374 |

## Project Visualizations

### 1. Demand Forecast
![Demand Forecast](Demand_Forecast.png)

### 2. Actual vs Predicted Demand
![Actual vs Predicted](Actual_vs_Predicted.png)

### 3. Optimal Warehouse Allocation
![Warehouse Allocation](Warehouse_Allocation_Heatmap.png)

## Key Learning Outcomes
- Machine Learning-based demand forecasting
- Feature engineering and categorical encoding
- Linear Programming formulation
- Transportation cost minimization
- Integration of predictive analytics and mathematical optimization
- Supply chain decision support

## Data Disclaimer
This project uses synthetically generated data for educational and portfolio demonstration purposes. Results should not be interpreted as validated real-world business performance.

## Author
Aman Kumar

AI/ML | Operations Research | Supply Chain Optimization
