Paris Housing Price Prediction
Overview

Predicts housing prices in Paris using property features such as area, rooms, floors, and amenities. Uses a Random Forest Regressor on a synthetic dataset to demonstrate regression modeling.

Dataset
Entries: 10,000
Columns: 18 (numeric, binary, categorical)
Target: price (log-transformed)
Model
Algorithm: Random Forest Regressor
Pipeline: Simple, no scaling required
Performance:
Train R² ≈ 0.9999
Test R² ≈ 0.9999
RMSE ≈ 3,986
Visualizations:

Price distribution, correlation heatmap, pairplots, boxplots, and violin plots to explore feature relationships and distributions.

Prediction:
The trained model can be loaded to make predictions on new property data.

Notes:

Synthetic dataset used for experimentation.
Ideal for showcasing end-to-end ML workflow: EDA → preprocessing → model training → evaluation → visualization → saving/loading model.

💡 Note: Model trained on synthetic data; real-world performance may differ.