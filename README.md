## Job Industry Prediction using NLP

This project predicts the **job industry** based on skill-related text using **Natural Language Processing (NLP)** and **Machine Learning (ML)** techniques.  
Developed as part of the **IT9002 – Natural Language Processing** coursework.



##  Overview
The goal of this project is to classify job postings into industries such as **Software Services**, **Web Development**, **IT Consulting**, **Data Analytics**, and **Mobile Development** based on required and preferred skills.  
NLP techniques like **tokenization**, **TF-IDF**, and **N-Grams** are applied to clean and represent text data, followed by **Naïve Bayes** and **Logistic Regression** models for classification.



##  Methods and Tools
- **Text Preprocessing:** Tokenization, lowercasing, alias normalization, lemmatization  
- **Feature Extraction:** Bag of Words (BoW), TF-IDF, and N-Grams  
- **Models:** Multinomial Naïve Bayes and Logistic Regression  
- **Libraries:** pandas, numpy, nltk, scikit-learn, matplotlib  
- **Environment:** Google Colaboratory (Google, 2023)



## Project Files

Dataset Source: [Kaggle – Synthetic Job Descriptions Dataset](https://www.kaggle.com/datasets/bibekbashyal/job-desc-dataset)

---

##  Results Summary
| Model | Accuracy | F1-score |
|--------|-----------|-----------|
| Multinomial Naïve Bayes | 0.21 | 0.21 |
| Logistic Regression | 0.208 | 0.21 |

Both models performed similarly due to overlapping skill distributions across industries.



## References
- Bashyal, B. (2023). *Synthetic Job Descriptions Dataset* [Data set]. Kaggle.  
- IT9002 Natural Language Processing. (2025). *Course material on text classification.*  
- Google. (2023). *Google Colaboratory* [Computer software]. https://colab.research.google.com/


## 👤 Author
**Ruqaya Yusuf**  
Bahrain Polytechnice – ICT  
8 January 2026
