# OkCupid: Profiling Online Daters using Deep Learning

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.0%2B-orange.svg)](https://www.tensorflow.org/)
[![Kaggle](https://img.shields.io/badge/Kaggle-Notebook-info.svg)](https://www.kaggle.com/code/basaktamer/okcupid-generation-and-age-prediction-via-dl)

## 📌 Project Overview
Can personal preferences and writing styles on a dating profile accurately predict a person's age or generation? This project utilizes **Deep Learning** to explore demographic profiling on the OKCupid platform. By analyzing 60,000+ anonymized user profiles, I built a dual-task system:
1. **Regression:** Predicting exact numerical age.
2. **Classification:** Categorizing users into generational cohorts (**Millennials**, **Gen X-er**, or **Boomers**).

## 📊 Dataset Information
- **Source:** [OKCupid Profiles Dataset](https://www.kaggle.com/datasets/basaktamer/okcupid)
- **Size:** ~60,000 entries.
- **Context:** Data from approximately 2011-2012, capturing a wide range of interests, traits, and open-ended essay responses.

## 🛠️ Technical Workflow
1. **Advanced Feature Engineering:** - Integrated **Natural Language Processing (NLP)** to handle qualitative user essays.
   - Performed systematic data profiling to ensure integrity across 60,000+ rows of messy, real-world data.
2. **Architecture Strategy:**
   - **Multi-Task Deep Learning:** Developed a **Sequential ANN** using TensorFlow and Keras.
   - **Optimization:** Focused on creating a robust architecture that could handle high-dimensional input from both categorical traits and text-based features.
3. **Evaluation:** - Used **MAE** and **R²** to measure the precision of age predictions.
   - Analyzed **Accuracy** and **F1-Scores** for generational classification, ensuring the model generalizes well across all age groups.

## 🚀 Key Insights
- **Behavioral Proxies:** The project demonstrated that writing styles and interest patterns are highly correlated with age, allowing for accurate demographic mapping.
- **Scalability:** Designed a workflow capable of overcoming hardware constraints to produce high-performing results on large tabular datasets.

## 📂 Repository Structure
- `okcupid-generation-and-age-prediction-via-dl.ipynb`: The end-to-end training and evaluation pipeline.
- `README.md`: Documentation.

---
**Author:** Basak Tamer  
**Part of:** 41-Project Data Science Portfolio