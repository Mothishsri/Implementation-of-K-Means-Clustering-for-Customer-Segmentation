# Implementation-of-K-Means-Clustering-for-Customer-Segmentation

## AIM:
To write a program to implement the K Means Clustering for Customer Segmentation.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Jupyter notebook

## Algorithm
1. Import the required Python libraries.
2. Create a customer dataset with annual income and spending score.
3. Select the number of clusters as K = 2.
4. Apply the K-Means algorithm to group customers.
5. Display the clusters and visualize them using a scatter plot.

## Program:
```
# Importing required libraries
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.cluster import KMeans

# Creating customer dataset
data = {
    'Annual_Income': [15, 16, 17, 18, 19, 80, 85, 90, 95, 100],
    'Spending_Score': [39, 40, 42, 45, 43, 80, 85, 88, 90, 95]
}

df = pd.DataFrame(data)

# Display dataset
print("Customer Dataset:")
print(df)

# Selecting features
X = df[['Annual_Income', 'Spending_Score']]

# Applying K-Means Clustering
kmeans = KMeans(n_clusters=2, random_state=42, n_init=10)
df['Cluster'] = kmeans.fit_predict(X)

# Display cluster results
print("\nCustomer Segmentation:")
print(df)

# Display cluster centers
print("\nCluster Centers:")
print(kmeans.cluster_centers_)

# Visualizing clusters
plt.scatter(X['Annual_Income'], X['Spending_Score'],
            c=df['Cluster'], cmap='rainbow')

plt.scatter(kmeans.cluster_centers_[:, 0],
            kmeans.cluster_centers_[:, 1],
            color='black', marker='X', s=200,
            label='Centroids')

plt.xlabel('Annual Income')
plt.ylabel('Spending Score')
plt.title('K-Means Customer Segmentation')
plt.legend()
plt.show()
/*
Program to implement the K Means Clustering for Customer Segmentation.
Developed by: 
RegisterNumber:  
*/
```

## Output:
<img width="837" height="506" alt="Screenshot 2026-12-18 090138" src="https://github.com/user-attachments/assets/9bd9579a-7f63-42fb-a98c-12f736ef2dde" />
<img width="567" height="426" alt="Screenshot 2026-12-18 090148" src="https://github.com/user-attachments/assets/5e216a84-550d-4e83-9526-5ce0a7eacc84" />




## Result:
Thus the program to implement the K Means Clustering for Customer Segmentation is written and verified using python programming.
