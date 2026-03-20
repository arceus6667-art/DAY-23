# 🎬 Movie Recommendation System (Collaborative Filtering)

🚀 This project demonstrates how to build a **Movie Recommendation Engine** using **Collaborative Filtering and Matrix Factorization (SVD)**.

It is inspired by the MovieLens dataset structure and designed for learning, experimentation, and real-world recommendation system development.

---

## 📊 Dataset

The dataset contains **100,000 user-movie interactions** with:

- `userId` – Unique user identifier  
- `movieId` – Unique movie identifier  
- `rating` – Ratings (1–5 scale)  
- `timestamp` – Interaction time  
- `title` – Movie title with year  
- `genres` – Movie genres (pipe-separated)

---

## 🔍 Features

✔️ Data preprocessing & cleaning  
✔️ Advanced Exploratory Data Analysis (EDA)  
✔️ User-Item Interaction Matrix  
✔️ Matrix Factorization using SVD  
✔️ Recommendation generation system  

---

## 📈 Model Evaluation

The model is evaluated using real-world recommendation metrics:

- ✅ RMSE (Root Mean Squared Error)  
- ✅ MAE (Mean Absolute Error)  
- 🎯 Precision@K  
- 🎯 Recall@K  
- ⚖️ F1-Score  

---

## 🧠 Key Learnings

- Accuracy alone is not enough in recommendation systems  
- Ranking and relevance play a crucial role  
- Sparse data handling is a major challenge  
- Evaluation metrics must align with user experience  

---

## 🚀 Future Improvements

- 🔥 Deep Learning (Neural Collaborative Filtering)  
- ⚡ Ranking metrics (NDCG, MAP)  
- 🧩 Hybrid Recommendation Systems  
- 📊 Real-world datasets integration  

---

## 🛠️ Tech Stack

- Python 🐍  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn  
- SciPy  

---

## ▶️ How to Run

```bash
# Clone the repository
git clone https://github.com/your-username/movie-recommendation-system-collaborative-filtering.git

# Navigate to project folder
cd movie-recommendation-system-collaborative-filtering

# Install dependencies
pip install -r requirements.txt

# Run the notebook
jupyter notebook
