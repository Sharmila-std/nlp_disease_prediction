Symptom–Disease Prediction using Clinical NLP

This repository contains a collection of Jupyter notebooks focused on **Natural Language Processing (NLP) for symptom-to-disease prediction**.  
The project explores text preprocessing, clinical language modeling, and classification techniques to map patient-reported symptoms to potential diseases using machine learning and deep learning approaches.

 Repository Structure


symptom.ipynb : Initial exploratory analysis of symptom text data and baseline NLP preprocessing. 
symptoms-nlp.ipynb :Symptom-to-disease classification using classical NLP pipelines and feature extraction techniques. 
nlp-symptoms-test.ipynb:  Model testing and evaluation on unseen symptom text data. 
nlp-new.ipynb : Improved NLP pipeline with refined preprocessing, vectorization, and classification strategies. 
new-nlp (1).ipynb : Extended experimentation with alternative NLP models and hyperparameter tuning. 

 Key Concepts Covered

- Natural Language Processing (NLP)
- Clinical Text Analysis
- Text Cleaning and Normalization
- Tokenization, Lemmatization, Stopword Removal
- Feature Extraction (TF-IDF / Embeddings)
- Symptom-to-Disease Classification
- Model Evaluation and Accuracy Analysis


 Technologies Used

- Programming Language: Python  
- Libraries & Frameworks:
  - NumPy
  - Pandas
  - Scikit-learn
  - NLTK / SpaCy
  - Matplotlib / Seaborn
- Environment: Jupyter Notebook

 Dataset

The project uses structured and semi-structured clinical symptom text datasets, where:
- Input: Patient-reported symptoms (text)
- Output: Predicted disease or condition label

> Dataset preprocessing, feature engineering, and class distribution details are documented inside each notebook.

 How to Run

1. Clone the repository:
   bash
   git clone <repository-url>
2. Navigate to the project directory:

cd <repository-name>

3. Install required dependencies:

pip install numpy pandas scikit-learn nltk spacy matplotlib seaborn

4. Launch Jupyter Notebook:

jupyter notebook

5. Open any .ipynb file to explore the NLP pipelines and results.
