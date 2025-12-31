**UMAP Analysis of Breast Cancer Dataset**

Description

This project demonstrates the application of UMAP (Uniform Manifold Approximation and Projection) for dimensionality reduction and visualization of the Breast Cancer Wisconsin dataset. The analysis reduces 30 features to 2 dimensions to visualize the separation between malignant and benign tumors.

What is UMAP?
UMAP is a dimensionality reduction technique that preserves both local and global structure of high-dimensional data. It's useful for visualizing complex datasets and understanding cluster patterns before building machine learning models.
Dataset

Source: sklearn's built-in Breast Cancer Wisconsin dataset
Samples: 569 tumor samples
Features: 30 numeric features (mean, error, and worst values for 10 measurements)
Target: Binary classification (malignant vs benign)

**Key Findings**

1. Clear separation exists between malignant and benign tumor clusters
2. The separation is consistent across different UMAP parameter settings (n_neighbors = 5, 15, 30, 50)
3. n_neighbors = 15 provides optimal balance between local and global structure
4. Results suggest the dataset is well-suited for machine learning classification

Files

umap_breast_cancer_analysis.ipynb - Jupyter notebook with complete analysis (uploaded at github repository)

**Analysis Steps**

1. Load and explore the breast cancer dataset
2. Normalize features using StandardScaler
3. Apply UMAP for dimensionality reduction
4. Visualize the 2D embedding
5. Compare different n_neighbors parameter values
