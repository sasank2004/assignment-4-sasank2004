## **Assignment 4 : DA5401**

* **Name:** Sasanka Marthand N
* **Roll No:** CE22B079

---

### **Project Summary**

This project addresses credit card fraud detection, a highly imbalanced classification problem. We compare the performance of a Logistic Regression classifier on three datasets: a baseline (original data), a GMM-oversampled dataset, and a dataset balanced using both Cluster-Based Undersampling (CBU) and GMM Oversampling.

---

### **Methodology**

1.  **Libraries:** `pandas`, `numpy`, `scikit-learn`, `matplotlib`.
2.  **Data Preparation:** The original dataset was visualized using PCA to show the severe class imbalance.
3.  **Sampling Techniques:**
    * **GMM:** Used to generate synthetic minority-class samples, balancing the dataset. The optimal number of GMM clusters was determined using the Elbow Method.
    * **CBU + GMM:** Combined GMM oversampling with CBU on the majority class to create a cleaner, more separable dataset by removing redundant points.
4.  **Modeling:** A Logistic Regression model was trained on each dataset version.

---

### **Results**

| Model | Precision | Recall | F1-score | ROC-AUC |
| :--- | :--- | :--- | :--- | :--- |
| **Baseline** | 0.725 | 0.673 | 0.698 | 0.936 |
| **GMM** | 0.983 | 0.931 | 0.956 | 0.977 |
| **CBU + GMM** | 0.978 | 0.929 | 0.953 | **0.987** |

---

### **Conclusion**

While the CBU + GMM model showed a slight decrease in some metrics, its **higher ROC-AUC score (0.987)** indicates superior overall performance in distinguishing between the two classes. This demonstrates that the combined CBU + GMM approach created a more robust and effective model for this imbalanced problem.