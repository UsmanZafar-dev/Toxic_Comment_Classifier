# ☣️ Toxic Comment Classification

A Machine Learning-based Natural Language Processing (NLP) project that classifies user-generated comments as **Toxic** or **Non-Toxic** using **TF-IDF Vectorization** and a **Random Forest Classifier**. The project also includes an interactive **Gradio** web interface for real-time comment classification.

---

## 📌 Project Overview

Online communities often struggle with abusive and offensive comments that negatively impact user experience. This project aims to automatically detect toxic comments using Machine Learning, enabling faster and more effective content moderation.

The system processes textual comments, converts them into numerical feature vectors using TF-IDF, and classifies them using a Random Forest model. A Gradio interface allows users to test comments interactively in real time. :contentReference[oaicite:0]{index=0}

---

## ✨ Features

- 📝 Toxic vs Non-Toxic Comment Classification
- 🤖 Random Forest Machine Learning Model
- 📊 TF-IDF Text Vectorization
- ⚡ Real-Time Prediction
- 🌐 Interactive Gradio Web Interface
- 📈 Performance Evaluation using Accuracy, F1 Score & ROC-AUC
- 🧹 Text Preprocessing Pipeline

---

# 🛠️ Technology Stack

| Component | Technology |
|-----------|------------|
| Language | Python |
| Machine Learning | Scikit-learn |
| Data Processing | Pandas |
| Feature Extraction | TF-IDF Vectorizer |
| Algorithm | Random Forest Classifier |
| User Interface | Gradio |
| Development Environment | Google Colab |

---

# ⚙️ Machine Learning Pipeline

### 1️⃣ Data Loading
- Load training and testing datasets using Pandas.
- Extract comment text and corresponding labels.

### 2️⃣ Data Preprocessing
- Handle missing values.
- Separate input features and target labels.

### 3️⃣ Feature Engineering
- Convert text into numerical vectors using **TF-IDF Vectorization**.
- Remove English stopwords.
- Generate up to **10,000 features**.

### 4️⃣ Model Training
- Train a **Random Forest Classifier**.
- 100 Decision Trees
- Random State = 42

### 5️⃣ Model Evaluation
The trained model is evaluated using:

- Accuracy
- F1 Score
- ROC-AUC Score

### 6️⃣ Real-Time Prediction
Users can enter any comment into the Gradio interface to instantly classify it as:

- 🔴 Toxic
- 🟢 Non-Toxic

The complete workflow, including preprocessing, TF-IDF vectorization, model training, evaluation, and the Gradio interface, is described in the accompanying documentation. :contentReference[oaicite:1]{index=1}

---

# 📊 Model Performance

| Metric | Score |
|---------|-------|
| Accuracy | **91.38%** |
| F1 Score | **91.26%** |
| ROC-AUC | **91.38%** |

*Performance may vary slightly depending on the dataset split.*

---

# 📂 Project Structure

```text
Toxic-Comment-Classification/
│
├── README.md
├── LICENSE
├── Documentation.pdf
├── Toxic_Comment_Classifier.ipynb
├── dataset/
│   ├── train.csv
│   └── test.csv
└── Screenshots/
```

---

# 📚 Documentation

Project documentation is included in:

```
Documentation.pdf
```

---

# 👨‍💻 Author

**Usman Zafar**

BS Computer Science Graduate

---

## ⭐ If you found this project useful, consider giving it a star!