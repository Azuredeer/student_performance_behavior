# Student Performance & Behaviour Clustering

Unsupervised segmentation of 5,000 university students by grades, attendance, study habits, sleep, stress and family background.

## Steps

| Step | What it does |
|---|---|
| EDA | Grade distribution (A 1,495 · B 978 · C 794 · D 889 · F 844), attendance, sleep and stress by department and gender |
| Preprocessing | Missing values in attendance, assignments and parent education handled; IQR outlier check; one-hot encoding and scaling |
| Clustering | Elbow method to pick k, then K-Means with 4 clusters (silhouette 0.226) and a profile of each cluster |

Dataset: `Students_Grading_Dataset.csv` (public sample dataset, no real student data).

Built as the final submission for Dicoding's *Belajar Machine Learning untuk Pemula* (BMLP) course.

## Stack

Python · Pandas · Scikit-learn · Yellowbrick · Matplotlib · Seaborn
