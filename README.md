# 🎬 Movie Recommendation System

### Finding the Best-Suited Movie for Each User Across Genres

---

## 📌 Overview

This project builds a personalized movie recommendation system using collaborative filtering. 
The goal is to recommend the most suitable movie for a user in each genre based on historical rating patterns.

Unlike simple popularity-based systems, this model learns user preferences and provides **personalized and diverse recommendations across genres**.

---

## 🧠 Approach

### 🔹 Model Used: SVD (Singular Value Decomposition)

* Implemented using the Surprise library
* Learns latent factors for users and movies
* Predicts ratings for unseen user–movie pairs

### Why Collaborative Filtering?

* Learns from user behavior (ratings)
* No need for movie metadata
* Highly effective for personalization

---

## ⚙️ Methodology

### 1. Data Preparation

* Ratings dataset converted into Surprise format
* Built full training set using `build_full_trainset()`

### 2. Model Training

* Trained SVD model using stochastic gradient descent
* Learned latent user & movie representations

### 3. Recommendation Logic

For a given user:

* Identify already watched movies
* Select unseen candidate movies
* Predict ratings using trained model

For each genre:

* Select movie with highest predicted rating

---

## 🎯 Key Features

* Personalized recommendations
* One best movie per genre
* Memory-efficient inference
* Handles large datasets via optimization

---

## ⚡ Challenges & Solutions

### Challenges

* Large dataset caused memory crashes in Colab
* Predicting all movies was computationally expensive
* Surprise library does not utilize GPU

### Optimizations

* Sampled dataset for training
* Limited candidate movies during prediction
* Avoided memory-heavy operations
* Reused preprocessed data

---

## 🛠️ Tech Stack

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Surprise (SVD model)
* Jupyter Notebook / Google Colab

---

## 🚀 How to Run

```bash
git clone https://github.com/yamininandigam-cmd/netflix-genre-analysis.git
cd netflix-genre-analysis
jupyter notebook
```

---

## 📈 Future Improvements

* Hybrid recommendation system (content + collaborative)
* Real-time recommendation API
* Deployment using Flask / FastAPI
* Use larger datasets with distributed computing

---

## ⭐ Project Status

Completed and open for improvements.
