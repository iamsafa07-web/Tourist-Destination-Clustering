# Tourist-Destination-Clustering
A machine learning project that uses Agglomerative Hierarchical Clustering to group tourist destinations based on temperature, rainfall, daily cost, and popularity. It also compares Hierarchical Clustering with K-Means and classifies destinations into Cold, Moderate, and Hot weather categories.

# Tourist Destination Clustering

## Project Overview
This project uses **Agglomerative Hierarchical Clustering**, an unsupervised machine learning technique, to group tourist destinations based on their climate, travel cost, and popularity.

The main aim is to identify destinations with similar characteristics and help travellers understand different types of tourist destinations.

## Objectives
- To group tourist destinations based on similar features.
- To analyse temperature, rainfall, daily cost, and popularity.
- To visualize clusters using graphs and a dendrogram.
- To compare Agglomerative Hierarchical Clustering with K-Means.
- To classify clusters based on their average weather conditions.

## Dataset Description
The project uses a synthetic dataset containing 200 tourist destination records.

| Feature | Description |
|---|---|
| DestinationID | Unique ID for each destination |
| Temp (°C) | Average temperature |
| Rainfall (mm) | Rainfall measurement |
| DailyCost (₹) | Estimated daily travel cost |
| Popularity (1-10) | Popularity score |

**Note:** The dataset is synthetically generated for educational and demonstration purposes. It does not represent actual tourist destinations or verified tourism statistics.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Google Colab / Jupyter Notebook

## Methodology
1. Generate and load the dataset.
2. Perform data preprocessing.
3. Apply feature scaling using StandardScaler.
4. Generate a dendrogram to visualize hierarchical relationships.
5. Apply Agglomerative Hierarchical Clustering using Ward linkage.
6. Apply K-Means clustering for comparison.
7. Evaluate clustering using the Silhouette Score.
8. Calculate the average features of each cluster.
9. Classify clusters into Cold, Moderate, and Hot weather categories.
10. Visualize and interpret the results.

## Clustering Algorithms

### 1. Agglomerative Hierarchical Clustering
A bottom-up clustering technique in which each data point initially forms its own cluster. Similar clusters are gradually merged until the required number of clusters is obtained.

### 2. K-Means Clustering
A clustering algorithm that divides the dataset into a predefined number of clusters based on the distance between data points and cluster centroids.

## Weather Classification
The average temperature of each cluster is used to classify its weather:

- Below 20°C – Cold
- 20°C to 28°C – Moderate
- Above 28°C – Hot

## Visualizations
The project includes:
- Dendrogram
- Hierarchical Clustering scatter plot
- K-Means clustering scatter plot
- Average temperature graph
- Average rainfall graph
- Average daily cost graph
- Average popularity graph

## How to Run the Project

1. Clone this repository:
   ```bash
   git clone https://github.com/iamsafa07-web/Tourist-Destination-Clustering.git
   ```

2. Install the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn scipy
   ```

3. Open the Jupyter Notebook or Google Colab.

4. Run the Python code step by step.

## Expected Outcome
The project groups 200 tourist destination records into clusters based on their similarities. It provides information about the average temperature, rainfall, daily cost, and popularity of each cluster.

The results help demonstrate how clustering techniques can be used for analysing and grouping tourism-related data.

## Conclusion
This project demonstrates the application of unsupervised machine learning in tourism data analysis. Agglomerative Hierarchical Clustering helps identify groups of destinations with similar characteristics, while K-Means provides a comparison of clustering results.

## Author
**Your Name**
