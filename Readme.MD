# KMeans Clustering - Elbow Method

This project demonstrates how to use the **Elbow Method** to determine the optimal number of clusters (`k`) for **KMeans clustering**.

## 📌 What is KMeans?
KMeans is an **unsupervised machine learning algorithm** used to group data into clusters.  
- Each cluster has a **centroid** (center).  
- Data points are assigned to the nearest centroid using **distance (usually Euclidean)**.  
- Centroids are updated iteratively until convergence.

## 📌 What is the Elbow Method?
- The Elbow Method helps to choose the **best value of k (clusters)**.  
- We calculate **WCSS (Within-Cluster Sum of Squares)** for different k values.  
- As k increases, WCSS decreases.  
- The point where the decrease slows down (forming an "elbow" shape) is the optimal k.

## 📊 Steps in the Code
1. Scale the dataset (e.g., `X_Scaled`).
2. Run KMeans for k = 1 to 10.
3. Store WCSS (inertia) values.
4. Plot WCSS vs k.
5. Look for the **elbow point**.