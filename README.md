# Task 6: K-Nearest Neighbors (KNN) Classification – Iris Dataset

## Objective
Implement and understand KNN for classification using the Iris dataset. Normalize features, experiment with different values of K, evaluate the model, and visualize decision boundaries.

## Dataset
**File:** `iris.csv`  
**Target:** `Species` – Iris-setosa, Iris-versicolor, Iris-virginica  
**Features:**  
- SepalLengthCm  
- SepalWidthCm  
- PetalLengthCm  
- PetalWidthCm  

## Steps
1. **Load dataset** and drop `Id` column.
2. **Normalize features** using `StandardScaler`.
3. **Split data** into training (80%) and testing (20%) sets.
4. **Train KNN models** for different values of K (1–15).
5. **Select best K** based on highest test accuracy.
6. **Evaluate final model** with accuracy, confusion matrix, and classification report.
7. **Visualize decision boundaries** (first two features only).

