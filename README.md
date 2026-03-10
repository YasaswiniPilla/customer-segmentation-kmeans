# customer-segmentation-kmeans
Unsupervised machine learning to segment retail customers based on demographics and spending behavior using K-Means clustering.
# Customer Segmentation using K-Means Clustering 🛍️

This project segments a mall's customer base into distinct groups to help the marketing team design targeted campaigns.

## Business Objective
By grouping customers based on **Age, Gender, and Spending Score**, we can identify:
- **Target Groups**: High spenders who should receive loyalty rewards.
- **Growth Opportunities**: Younger demographics with moderate spending.
- **Budget Segments**: Value-conscious older customers.

## Technical Approach
1. **Preprocessing**: Handled categorical data using `LabelEncoder` and normalized features using `StandardScaler`.
2. **The Elbow Method**: Determined that **K=5** (or 4) provides the best balance between cluster count and variance (WCSS).
3. **Clustering**: Applied the K-Means algorithm to assign every customer a Segment ID.

## Key Insights
- **Cluster 0**: High Age, Low Spending (Target with utility/practical ads).
- **Cluster 1**: Low Age, High Spending (Primary target for new trends).
*(Update these based on your `df.groupby('Cluster').mean()` results!)*

## Requirements
- pandas, numpy, matplotlib, scikit-learn
