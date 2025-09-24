
## Dataset
- `planets.csv` (local copy of seaborn dataset)
- Features: `method`, `number`, `orbital_period`, `mass`, `distance`, `year`

## What We Did
1. **Data Cleaning & Selection**: Selected numeric columns for correlation and pairplots.
2. **Correlation Heatmap**: To identify relationships between numeric features.
3. **Pairplot**: Visualize distributions and feature relationships, colored by discovery method.
4. **Feature-Level Inferences**: Summarized patterns and trends from visuals and statistics.
5. **Outputs**: Heatmap and pairplot saved in `outputs/` folder.

## Observations
- Most planets have **low mass** and **short orbital periods**.
- **Transit** and **Radial Velocity** are the most common discovery methods.
- Detection bias exists; distant planets and very massive planets are outliers.
- Slight positive correlation between **mass** and **orbital period**; other features are weakly correlated.

## Requirements
- Python 3.x
- pandas, seaborn, matplotlib
