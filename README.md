# Customer Transaction Clustering

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://python.org)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.2.2-orange.svg)](https://scikit-learn.org)
[![HDBSCAN](https://img.shields.io/badge/HDBSCAN-Latest-green.svg)](https://hdbscan.readthedocs.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Project Overview

A machine learning project focused on customer transaction clustering using advanced clustering algorithms. This project analyzes customer transaction patterns to identify distinct behavioral segments for banking applications.

**Executive Summary**: Developed and evaluated three clustering algorithms (K-Means, DBSCAN, HDBSCAN) on customer transaction data, with HDBSCAN achieving the best performance with a DBCV score of 0.442.

### Key Results

| Algorithm | Silhouette Score | DBCV Score | Clusters | Outliers |
|-----------|------------------|------------|----------|---------|
| **HDBSCAN** | **0.270** | **0.442** | **17** | **263** |
| DBSCAN | 0.279 | 0.398 | 4 | 0 |
| K-Means | 0.274 | N/A | 5 | 0 |

**Key Findings:**
- HDBSCAN achieved the highest DBCV score (0.442), indicating superior cluster validity
- Identified 17 distinct customer segments with varying transaction patterns
- December shows peak spending activity across customer segments
- Weekend transaction patterns differ significantly from weekday behavior

## Quick Start

### Installation
```bash
# Clone repository
git clone https://github.com/yourusername/customer-transaction-clustering.git
cd customer-transaction-clustering

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\\Scripts\\activate

# Install dependencies
pip install -r requirements.txt

# Launch analysis
jupyter notebook customer_clustering.ipynb
```

### Running the Analysis
```bash
# Step 1: Exploratory Data Analysis (EDA)
jupyter notebook eda-2550_male.ipynb

# Step 2: Customer Clustering Model
jupyter notebook customer_clustering.ipynb
```

## Repository Structure

```
customer-transaction-clustering/
├── README.md                          # Project documentation
├── requirements.txt                   # Python dependencies
├── customer_clustering.ipynb          # Main clustering analysis
├── eda-2550_male.ipynb               # Exploratory data analysis
├── df_2550_male_final.csv            # Processed transaction dataset
└── LICENSE                           # MIT License
```

## Dataset & Features

### Data Overview
- **Size**: 232,877 transaction records
- **Population**: Male customers aged 25-50
- **Dominant Categories**: Grocery stores, gas stations, home improvement
- **Time Period**: Includes seasonal transaction patterns

### Feature Engineering
- **Transaction Amount**: Log transformation applied
- **Temporal Features**: Time-based patterns extracted
- **Geographic Features**: Merchant location coordinates
- **Category Features**: Transaction category classifications

## Methodology

### 1. Data Preprocessing
- **Data Cleaning**: Applied log transformation to transaction amounts, removed identifier columns and fraud labels
- **Feature Engineering**: Extracted temporal components (month, day, hour, weekday) and season categories from timestamps
- **Data Transformation**: Applied label encoding to categories, one-hot encoding to seasons, and standardized all numerical features

### 2. Feature Selection
- **Standardization**: Applied to ensure consistent scale across features
- **Feature Matrix**: Prepared for clustering algorithm input

### 3. Clustering Algorithms

#### K-Means Clustering
- **Configuration**: 5 clusters identified through analysis
- **Results**: Silhouette Score of 0.274
- **Characteristics**: Creates spherical clusters

#### DBSCAN (Density-Based)
- **Configuration**: Parameters optimized for dataset characteristics
- **Results**: Silhouette Score of 0.279, DBCV Score of 0.398
- **Characteristics**: Identifies 4 clusters with no outliers

#### HDBSCAN (Best Performance)
- **Configuration**: Hierarchical density-based approach
- **Results**: Silhouette Score of 0.270, DBCV Score of 0.442
- **Characteristics**: Identifies 17 clusters and 263 outliers

## Analysis Results

### Clustering Performance

The analysis compared three clustering algorithms on the customer transaction dataset:

- **HDBSCAN**: Best overall performance with DBCV score of 0.442
- **DBSCAN**: Good performance with DBCV score of 0.398
- **K-Means**: Baseline performance with silhouette score of 0.274

### Key Insights

- **Seasonal Patterns**: December emerges as the peak spending month across customer segments
- **Temporal Behavior**: Distinct weekend vs weekday transaction patterns observed
- **Category Distribution**: Grocery stores, gas stations, and home improvement dominate transaction categories
- **Customer Segmentation**: 17 distinct behavioral segments identified through HDBSCAN clustering
- **Outlier Detection**: 263 transactions identified as outliers, potentially indicating unusual spending behavior

## Technical Performance

### Model Evaluation

**HDBSCAN Performance:**
- Silhouette Score: 0.270
- DBCV Score: 0.442 (highest among tested algorithms)
- Customer Segments: 17 distinct groups
- Outlier Detection: 263 transactions

**Algorithm Comparison:**
- HDBSCAN achieved the best cluster validity scores
- Successfully identified meaningful customer segments
- Effective outlier detection capability demonstrated

## Technology Stack

- **Python 3.8+**: Core development platform
- **Scikit-learn 1.2.2**: Machine learning algorithms
- **HDBSCAN**: Advanced density-based clustering
- **Pandas 2.1.1**: Data manipulation and analysis
- **NumPy**: Numerical computing foundation
- **Matplotlib/Seaborn**: Statistical visualizations
- **Altair 4.2.2**: Interactive data visualization
- **Plotly**: Geographic and temporal visualizations

## Future Enhancements

### Potential Enhancements
- [ ] **Multi-demographic Analysis**: Expand beyond male 25-50 age group
- [ ] **Temporal Analysis**: Deep dive into seasonal and time-based patterns
- [ ] **Feature Engineering**: Additional transaction characteristics
- [ ] **Algorithm Optimization**: Parameter tuning for improved performance


## Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md).

1. Fork the repository
2. Create feature branch (`git checkout -b feature/enhancement`)
3. Commit changes (`git commit -m 'Add enhancement'`)
4. Push to branch (`git push origin feature/enhancement`)
5. Open Pull Request

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) for details.

## Contact & Support

**Maintainer**: Chloe Tong  
**Email**: chloe.tong.contact@gmail.com  
**LinkedIn**: [Professional Profile](https://www.linkedin.com/in/chloetng/)

For support:
- **Bug Reports**: [Create an Issue](../../issues)
- **Feature Requests**: [Discussion Forum](../../discussions)
- **Documentation**: [Wiki Pages](../../wiki)

---

**Star this repository** if it helped your project!

Built with Python and advanced machine learning techniques.