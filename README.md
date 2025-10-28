# ClusteringKMeans_Workshop

## Project Overview

## The goal of this workshop is to explore whether high nitrogen levels make soil more acidic, which is important for agricultural decision-making.

## Hypothesis

` H₀: Nitrogen has no effect on soil pH `

`H₁: Higher nitrogen lowers soil pH (more acidic)`

## K-Means clustering helps group fields with similar N and pH characteristics.

## Steps Completed

- Loaded and cleaned dataset

- Removed unrealistic data points

- Performed EDA (histograms and boxplots)

- Standardized data using StandardScaler

- Applied Elbow Method to choose number of clusters

- Trained K-Means with best k

- Visualized clusters with centroids in original units


## Folder Structure

ClusteringKMeans_Workshop/

 ├─ Data/

    └─ Crop_recommendation.csv

 ├─ ClusteringKMeans.ipynb   (main notebook)

 └─ README.md

 ## Requirements 

 ` pip install pandas numpy matplotlib scikit-learn`

## Version Information

- Python 3.

- scikit-learn, numpy, pandas, matplotlib