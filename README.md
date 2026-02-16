# Customer Segmentation Analysis

This project implements a **K-Means Clustering** algorithm in Python to segment customers based on their purchasing behavior. It analyzes annual income and spending scores to identify distinct customer groups, which can be used for targeted marketing strategies.

## Dataset
The dataset used for this analysis is the **Mall Customers** dataset from Kaggle.
- **Source:** [Kaggle - Mall Customers Dataset](https://www.kaggle.com/datasets/shwetabh123/mall-customers)
- **Setup:** Download the file (`Mall_Customers.csv`) and rename it to **`customers.csv`** in the project root directory.

## Features
- **Data Ingestion**: Loads customer data from a CSV file.
- **Clustering Algorithm**: Uses K-Means to categorize customers into 5 distinct groups.
- **Visualization**: Generates a scatter plot using Seaborn to visualize the clusters.
- **Automated Output**: Saves the final visualization as a static image file.

## Prerequisites
- Python 3.x
- `customers.csv` (Renamed from the Kaggle download).

## Installation

1. **Clone the repository**
   ```bash
   git clone [https://github.com/mrinank67/customer-segmentation.git](https://github.com/mrinank67/customer-segmentation.git)
   cd customer-segmentation