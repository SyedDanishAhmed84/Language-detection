# 🌍 Language Detection using Machine Learning  
This project implements a simple and effective **Language Detection System** using **Natural Language Processing (NLP)** and **Machine Learning** techniques in Python.  
It predicts the language of a given text based on patterns learned from labeled data.

## 📁 Dataset Features  
The dataset contains text samples with their corresponding language labels.

- Text: Sentence or phrase  
- Language: Language of the text  

## 📊 Project Workflow  

## Text Vectorization  
- Text data is converted into numerical features using **CountVectorizer (Bag of Words)**.

## Model Training  
- A **Multinomial Naive Bayes** classifier is trained on the processed dataset.

## Model Evaluation  
- The data is split into training and testing sets to evaluate accuracy.

## User Input Prediction  
The trained model predicts the language of text entered by the user.

## Data Preprocessing  

- Removed missing or invalid values  
- Converted text into a suitable format for vectorization  
- Split dataset into training and testing sets  

## 📌 Tools & Libraries  

- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- CountVectorizer  
- Multinomial Naive Bayes  

## 📈 Key Insights  

- The model successfully detects languages present in the dataset  
- Predictions for languages not included in the dataset are unreliable  
- Word-based vectorization depends on known vocabulary  

## ⚠️ Limitation  

- The model can only predict languages that exist in the training dataset  

## 🚀 Future Improvements  

- Apply **TF-IDF Vectorization**  
- Build a **Streamlit web application**  

## 👨‍💻 Author

**Syed Danish Ahmed**

**Aspiring Data Scientist | Computer Engineering Student**

If you find this project valuable, please ⭐ the repository. Your support is greatly appreciated!
