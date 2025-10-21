# Spotify Data Mining and Popularity Modeling

## Overview
This project explores the relationship between musical attributes and song popularity on Spotify.  
Using data mining and machine learning techniques, we analyze the *Spotify Tracks Dataset* from Kaggle to identify which features most strongly predict a track’s popularity.  
The project also demonstrates distributed processing using Hadoop MapReduce and scalable model deployment strategies with cloud-based frameworks.

---

## Objectives
- Identify the key musical and metadata features that influence a song’s popularity.  
- Build and evaluate predictive models capable of classifying song popularity levels.  
- Implement distributed data processing with MapReduce for large-scale analysis.  
- Design a scalable deployment workflow for real-time prediction.

---

## Dataset
**Source:** [Spotify Tracks Dataset – Kaggle](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset/data)

**Size:** ~140,000 tracks  

**Key Features:**
- `track_id`, `track_name`, `artists`, `album_name`  
- Audio features such as `danceability`, `energy`, `acousticness`, `loudness`, `valence`, `tempo`, and `speechiness`  
- Categorical attributes such as `genre` and `mode`  
- Target variable: `popularity` (range 0–100)

---

## Data Preparation
- Removed 450 duplicate rows.  
- Handled outliers using the **Interquartile Range (IQR)** method.  
- Imputed missing numerical values with column medians.  
- Dropped one row with missing categorical data.  
- Used **MapReduce** to count individual artist occurrences across tracks.  
- Applied **One-Hot Encoding** for categorical variables (artist, genre).  
- Normalized continuous variables for model input.

---

## Exploratory Analysis
- Popularity distribution is heavily skewed toward lower values.  
- No single feature showed strong linear correlation with popularity.  
- Features such as *danceability*, *energy*, and *valence* exhibit complex non-linear relationships with popularity, suggesting the need for tree-based models.  

---

## Modeling
We evaluated several machine learning algorithms for predicting popularity categories.

**Algorithms Used:**
- **Random Forest Classifier**  
- **XGBoost Classifier**

Both models were tuned using **Grid Search** for optimal hyperparameters, including learning rate, max depth, and number of estimators.

**Results:**
- **Random Forest:** Accuracy ≈ 67% after tuning. Strongest performance on mid-popularity classes.  
- **XGBoost:** Accuracy ≈ 64% with improved recall for high-popularity songs after grid search optimization.  

Model metrics included accuracy, precision, recall, and F1-score across multiple popularity classes.

---

## MapReduce Implementation
We implemented Hadoop MapReduce to count individual artist occurrences from a cleaned text dataset (`SpotifyCleaned.txt`).

**Mapper:** Splits semicolon-separated artist names and outputs each artist with a count of 1.  
**Reducer:** Aggregates counts for each artist and outputs total occurrences.  

**Top Artists Identified:**
- J Balvin  
- Bad Bunny  
- Daddy Yankee  
- Feid  
- The Beatles  

This process demonstrated scalable distributed computation on large text-based datasets.

---

## Deployment
A production-scale system would include:
- **Data Pipeline:** Real-time ingestion using Apache Kafka or AWS Kinesis.  
- **Processing:** Stream and batch processing with Apache Spark or Flink.  
- **Model Hosting:** Deployment via AWS SageMaker, Google AI Platform, or Azure ML.  
- **Automation:** Continuous integration and retraining using MLflow or Airflow.  
- **Scalability:** Containerized deployment with Docker and Kubernetes.  

Key considerations include maintaining low latency, preventing model drift, and ensuring high data quality in real-time environments.

---

## Tools and Technologies
- **Languages:** Python, PySpark, Hadoop Streaming  
- **Frameworks:** MapReduce, Apache Spark, Databricks  
- **Libraries:** pandas, NumPy, scikit-learn, XGBoost  
- **Visualization:** matplotlib, seaborn  
- **Deployment:** AWS, Docker, Kubernetes (conceptual)  

---

## References
1. Pandya, M. – *Spotify Tracks Dataset*, Kaggle  
2. Frankenfeld, E. – *The Influence of Music Preference on Personality*, CORE  
3. Park, C. – *The Psychology of Taste: The Intertwining of Music and Identity*, The Science Survey  
4. Müllensiefen, D. – *Individual Differences in Music Perception and Cognition*, Oxford Academic  
5. Anderson, A., & Kivran-Swaine, F. – *Algorithmic Effects on the Diversity of Consumption on Spotify*, Spotify Research  
6. UK Government – *The Impact of Algorithmically Driven Recommendation Systems on Music Consumption and Production*  

---

## Authors
- William Donnell-Lonon  
- Colin Partridge  
- Gabriel Rivera  
- **Ben Tutka**
