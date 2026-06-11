# 🎬 Movie Recommendation System

A Movie Recommendation System built using Python and the MovieLens dataset. The project uses **Collaborative Filtering** to recommend movies based on user rating patterns.

## 📌 Project Overview

This project analyzes movie ratings from users and recommends similar movies using correlation-based collaborative filtering.

The system:

- Loads and processes MovieLens rating data
- Performs exploratory data analysis (EDA)
- Computes movie popularity and average ratings
- Creates a user-movie rating matrix
- Finds similar movies using Pearson Correlation
- Generates movie recommendations

## 📂 Dataset

The project uses:

- `file.tsv` → User ratings dataset
- `Movie_Id_Titles.csv` → Movie ID to Movie Title mapping

### Dataset Features

| Column | Description |
|----------|-------------|
| user_id | Unique user ID |
| item_id | Unique movie ID |
| rating | User rating (1-5) |
| timestamp | Rating timestamp |

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 📊 Exploratory Data Analysis

The following analyses were performed:

- Distribution of movie ratings
- Number of ratings per movie
- Average movie ratings
- Most popular movies
- Rating frequency visualization

## ⚙️ Recommendation Method

The recommendation engine uses:

### Collaborative Filtering

1. Create a User-Movie Matrix
2. Select a target movie
3. Find correlation between the target movie and all other movies
4. Filter movies with sufficient ratings
5. Recommend highly correlated movies

### Similarity Metric

- Pearson Correlation Coefficient

## 📈 Example Recommendations

For movies such as:

- Star Wars (1977)
- Liar Liar (1997)

The system finds movies with similar user rating behavior and recommends them.

## 🚀 How to Run

### Clone Repository

```bash
git clone https://github.com/yourusername/movie-recommendation-system.git
cd movie-recommendation-system
```

### Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn
```

### Run Notebook

```bash
jupyter notebook
```

Open:

```text
MovRec.ipynb
```

## 📁 Project Structure

```text
Movie-Recommendation-System/
│
├── MovRec.ipynb
├── file.tsv
├── Movie_Id_Titles.csv
├── README.md
└── requirements.txt
```

## 📌 Future Improvements

- Item-based collaborative filtering with cosine similarity
- Matrix factorization techniques
- LightFM implementation
- Content-based recommendations
- Streamlit web application
- Hybrid recommendation system

## 📷 Sample Workflow

1. Load ratings data
2. Merge movie titles
3. Analyze ratings
4. Create user-item matrix
5. Calculate movie correlations
6. Recommend similar movies

## 📜 Results

The recommendation system successfully identifies movies that share similar user rating patterns and provides personalized movie suggestions based on collaborative filtering techniques.

---

⭐ If you found this project useful, consider giving the repository a star.
