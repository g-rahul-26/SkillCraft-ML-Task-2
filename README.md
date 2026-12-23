# Task 02: Customer Segmentation with K-means

Machine Learning internship, SkillCraft Technology.

A K-means clustering algorithm that groups the customers of a retail store by annual income and spending score.

## Dataset
[Mall Customer dataset](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python) from Kaggle: 200 customers. Download it and put `Mall_Customers.csv` in a `data` folder.

The dataset has no list of purchases. The spending score (1 to 100), which the mall gives each customer based on behaviour and spending, stands in for purchase history.

## Method
1. Scale annual income and spending score so both count equally.
2. Group the customers with K-means, written from scratch in NumPy.
3. Choose the number of groups with the elbow method and the silhouette score. Both point to 5 (silhouette 0.555).
4. Check the result against scikit-learn's `KMeans`. The groups are identical.

## Results

| Group | Customers | Average income | Average spending score | Average age |
|---|---|---|---|---|
| Average income, average spending | 81 | $55,300 | 49.5 | 42.7 |
| High income, high spending | 39 | $86,500 | 82.1 | 32.7 |
| High income, low spending | 35 | $88,200 | 17.1 | 41.1 |
| Low income, low spending | 23 | $26,300 | 20.9 | 45.2 |
| Low income, high spending | 22 | $25,700 | 79.4 | 25.3 |

## Run it
```
pip install -r requirements.txt
jupyter notebook customer_segmentation.ipynb
```

## Files
- `customer_segmentation.ipynb`: data checks, charts, the K-means algorithm, evaluation and group descriptions
- `customer_groups.csv`: every customer with their group
- `requirements.txt`: Python packages used
