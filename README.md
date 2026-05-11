# 🎬 Movie Recommender System

A sophisticated **Machine Learning** web application that suggests movies based on user preferences. This project utilizes **Content-Based Filtering** to find similarities between movies and displays recommendations with real-time posters using a movie database API.

## 🚀 Project Showcases

<p align="center">
  <b>App Interface</b><br>
  <img src="images/interface.png" width="400" title="Interface Look">
  <br><br>
  <b>Recommendation Results (Working)</b><br>
  <img src="images/working.png" width="800" title="App in Action">
</p>

## 🚀 Overview
The core of this system is based on **Vectorization** and **Cosine Similarity**. By analyzing movie tags (genres, keywords, cast, and crew), the system creates a mathematical representation of each movie and calculates the "distance" between them to find the closest matches.

### Key Features:
*   **Intelligent Search:** Select from a vast dataset of 5,000+ movies.
*   **Visual Interface:** Built with **Streamlit** for a smooth, responsive user experience.
*   **Live Posters:** Fetches real-time movie posters using **TheMovieDB (TMDB) API**.
*   **Scalable Architecture:** Uses pre-trained models (`.pkl` files) for lightning-fast performance.

## 🛠️ Technical Stack
*   **Language:** Python
*   **Web Framework:** Streamlit
*   **Data Analysis:** Pandas, NumPy
*   **Machine Learning:** Scikit-Learn (CountVectorizer, Cosine Similarity)
*   **Model Storage:** Pickle
*   **API Integration:** TMDB API

## 📂 Project Structure
```text
├── images/               # App screenshots (interface.png, working.png)
├── app.py                # Main Streamlit application code
├── movie_list.pkl        # Processed movie dataset (dictionary format)
├── similarity.pkl        # Pre-computed Cosine Similarity matrix
├── Notebook.ipynb        # Data preprocessing & model training steps
└── README.md             # Project documentation