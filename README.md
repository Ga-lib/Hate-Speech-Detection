# Bengali-Hate-Speech-Detection
A Machine Learning project to detect hate speech in text data using Natural Language Processing (NLP).


🚫 Hate Speech Detection using NLP
This project implements a Machine Learning model to identify and categorize hate speech in text data. It utilizes Natural Language Processing (NLP) techniques to preprocess social media-style text and classify it effectively.

📊 Features
- Data Cleaning: Custom preprocessing pipeline to handle noise, special characters, and stopwords.

- Text Vectorization: Implementation of techniques like TF-IDF or Count Vectorization to convert text into numerical features.

- Classification Models: Evaluates multiple algorithms (e.g., Logistic Regression, Random Forest, or SVM) to find the best performing model.

- Performance Metrics: Detailed analysis using Accuracy, Precision, Recall, and F1-Score.

🛠️ Tech Stack
Language: Python

Libraries: * pandas & numpy (Data Manipulation)

scikit-learn (Machine Learning)

nltk or re (Natural Language Processing)

matplotlib & seaborn (Visualization)


Visualizing dataset class distribution after splitting:

<img width="1489" height="590" alt="image" src="https://github.com/user-attachments/assets/e340e0fa-0491-4987-b3aa-2c33cb488c55" />

After training:

<img width="576" height="171" alt="image" src="https://github.com/user-attachments/assets/e7151e11-fea1-4570-b256-a912a02774d0" />

Calculating Confusion Matrix:

<img width="658" height="547" alt="image" src="https://github.com/user-attachments/assets/34016042-9f17-40b5-9229-6547f157cee1" />

Visualize Training & Validation Progress:

<img width="1189" height="490" alt="image" src="https://github.com/user-attachments/assets/f6ece498-e167-48ae-b056-696ea6bbd771" />

## 📊 Results (from the notebook)

| Model | Accuracy | F1-score |
|---|---|---|
| XLM-RoBERTa (fine-tuned, class-weighted loss) | **89.33%** | **89.41%** |

Evaluated on the held-out evaluation split; see the final cells of `ML_Project_HateSpeechDetection.ipynb`.


## ▶️ Run it yourself

```bash
git clone https://github.com/Ga-lib/Hate-Speech-Detection.git
cd Hate-Speech-Detection
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scriptsctivate
pip install -r requirements.txt
jupyter notebook ML_Project_HateSpeechDetection.ipynb
```

The notebook was written in Google Colab: cells that mount Google Drive (`from google.colab import drive`) can be skipped locally, and the dataset path in the loading cell should point to your local copy. Training is much faster on a GPU, for example a free Google Colab runtime.
