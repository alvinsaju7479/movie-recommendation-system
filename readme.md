# 🎬 Movie Recommendation System

A **Machine Learning project** that recommends movies similar to a selected movie using the **MovieLens dataset**.
The system uses **collaborative filtering and cosine similarity** to identify movies with similar user rating patterns.

This project demonstrates **data preprocessing, large dataset handling, recommendation algorithms, and interactive visualization using Jupyter Notebook**.

---

# 📌 Project Overview

Recommendation systems are widely used by platforms like Netflix, Amazon, and Spotify to suggest relevant content to users.

This project builds a **movie recommender system** that:

* Uses user rating data
* Finds similarity between movies
* Recommends movies similar to a selected one
* Allows users to select movies from a **dropdown interface**

---

# 📊 Dataset

This project uses the **MovieLens dataset**, a popular dataset used in recommendation system research.

Dataset contains:

| File        | Description             |
| ----------- | ----------------------- |
| movies.csv  | Movie titles and genres |
| ratings.csv | User ratings for movies |

Dataset statistics (example):

* **32+ million ratings**
* **160k+ users**
* **60k+ movies**

To improve performance on standard computers, this project uses a **sample of the dataset**.

---

# ⚙️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Jupyter Notebook
* ipywidgets

---

# 🧠 Algorithm Used

The recommendation system uses **Collaborative Filtering**.

Steps:

1. Merge movie and rating datasets
2. Filter movies with sufficient ratings
3. Create a **User-Movie Matrix**
4. Compute similarity between movies using **Cosine Similarity**
5. Recommend the most similar movies

---

# 📁 Project Structure

```
movie-recommendation-system
│
├── dataset
│   ├── movies.csv
│   └── ratings.csv
│
├── movie_recommender.ipynb
├── requirements.txt
└── README.md
```

---

# 🚀 How to Run the Project

## 1️⃣ Clone the repository

```
git clone https://github.com/yourusername/movie-recommendation-system.git
```

---

## 2️⃣ Navigate to the project folder

```
cd movie-recommendation-system
```

---

## 3️⃣ Install dependencies

```
pip install -r requirements.txt
```

---

## 4️⃣ Run Jupyter Notebook

```
jupyter notebook
```

Open:

```
movie_recommender.ipynb
```

---

# 🎯 How It Works

1. Select a movie from the dropdown menu.
2. Click **Recommend Movies**.
3. The system will display **top similar movies** based on user ratings.

Example:

```
Selected Movie: Toy Story (1995)

Recommended Movies:
Toy Story 2 (1999)
A Bug's Life (1998)
Monsters, Inc. (2001)
Finding Nemo (2003)
Shrek (2001)
```

---

# 📈 Key Features

* Handles large datasets efficiently
* Interactive movie selection using dropdown
* Machine learning similarity model
* Clean and modular notebook implementation

---

# 🔮 Future Improvements

Possible enhancements:

* Add **movie posters**
* Build a **Streamlit web application**
* Use **matrix factorization (SVD)**
* Deploy the model online
* Improve recommendation accuracy

---

# 📚 Learning Outcomes

This project demonstrates:

* Data preprocessing
* Handling large datasets
* Building recommendation systems
* Using cosine similarity
* Interactive Python notebooks

---

# 👨‍💻 Author

**Alvin Saju**

MSc Big Data Management and Analytics

Skills demonstrated in this project:

* Data Analysis
* Machine Learning
* Python Programming
* Recommender Systems

---


