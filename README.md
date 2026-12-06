# Applied AI Solutions for Business and Technology<br>

**Manoj Chowdary Nalluri**<br>
Applied AI for Business Learning Portfolio – Hands-On Projects<br>

---

## About This Portfolio<br>
This repository is my portfolio for the *Applied AI for Business* course. It has seven projects, each built in Google Colab with Python. They cover the full machine learning workflow: loading and cleaning data, training models, tuning them, evaluating results, and explaining what they mean for a business.<br>

**Tech stack:** Python, Pandas, NumPy, Scikit-learn, TensorFlow/Keras, NLTK, Matplotlib, Google Colab<br>

---

## Reflection<br>

### What I Learned Across All Modules<br>
- **Machine Learning Review:** I worked through an end-to-end project on California housing data. It covered cleaning, pipelines (chained preprocessing and modeling steps), and comparing models such as k-nearest neighbors (KNN, which predicts from similar examples). I tuned them with `GridSearchCV` and `RandomizedSearchCV`.<br>
- **Classification:** I built binary classifiers (yes/no models) on MNIST handwritten digits (detecting "5" and "3"). I learned to judge a model with precision, recall, F1-score and ROC AUC (how well it separates the two classes), not accuracy alone. Accuracy can look high on imbalanced data even when the model misses many true cases.<br>
- **Support Vector Machines (SVM):** On the Wine dataset I compared a linear SVM with an RBF-kernel SVM (a version that can draw curved boundaries). Feature scaling mattered a lot. Cross-validation accuracy was about 97.7%, and tuning improved it further.<br>
- **Decision Trees:** I trained and tuned trees on the noisy "moons" dataset. I saw how depth and leaf limits control overfitting (memorizing training data instead of learning general patterns). I also saw how easy trees are to explain.<br>
- **Dimensionality Reduction:** I used PCA, LLE and t-SNE on MNIST. These compress hundreds of features into a few so the data is faster to train on and possible to visualize. I learned that PCA keeping 95% of the variance is a good speed and accuracy trade-off.<br>
- **Artificial Neural Networks:** I built a Keras network on MNIST, tracked training with TensorBoard, and reached about **97.8% test accuracy**.<br>
- **Natural Language Processing:** I built a spam detector on SMS messages. It used text cleaning, character n-gram features and a neural network, and reached about **98.1% test accuracy**.<br>

### Skills I Developed<br>
- Data preprocessing: missing values, encoding, scaling, train/test splits<br>
- Model tuning with grid search, randomized search and cross-validation<br>
- Evaluation with confusion matrices, precision/recall/F1 and ROC curves<br>
- Visualization of data, decision boundaries, trees and training curves<br>
- Dimensionality reduction (PCA, LLE, t-SNE)<br>
- Building and monitoring neural networks (Keras, TensorBoard)<br>
- Text preprocessing and NLP classification pipelines<br>
- Debugging code and explaining results in plain business language<br>

### How These Projects Prepare Me for Real-World ML Tasks<br>
Each project follows the workflow used in industry: understand the problem, prepare the data, train and tune a model, evaluate it honestly, and communicate the outcome. The business examples I worked through include churn prediction, spam filtering, marketing segmentation and support-ticket routing. Together they taught me to match the algorithm to the problem, guard against overfitting, and pick metrics that fit the business risk. I am also more confident reading model output critically and debugging when things fail.<br>

---

## AI Statement<br>

Throughout this course, I used generative AI tools, mainly Google Gemini, as a learning companion to support my understanding of the material. They helped me clarify machine learning concepts such as evaluation metrics, kernels, overfitting, dimensionality reduction, neural network training and text preprocessing. They also helped me work through errors and interpret my results. For the NLP project, I additionally used ChatGPT to understand text features and the structure of the neural network model.<br>

I treated AI as a support tool, not a substitute for my own work. I ran every notebook myself, checked the outputs against my own results, and reviewed each suggestion before using it. The analysis, interpretation and reflections in my projects reflect my own understanding, and using AI helped me learn faster and build stronger, more reliable models.<br>

## Projects Completed in This Course<br>

| # | Project | Dataset | Key Techniques | Result |
|---|---------|---------|----------------|--------|
| 1 | Chapter 1: Machine Learning Review | California Housing | Pipelines, KNN, GridSearchCV / RandomizedSearchCV | Tuned regression model |
| 2 | Chapter 3: Classification | MNIST (digits 5 and 3) | SGDClassifier, cross-validation, ROC AUC | ROC AUC ≈ 0.96 |
| 3 | Chapter 5: Support Vector Machines | Wine (178 samples, 3 classes) | LinearSVC, RBF SVC, RandomizedSearchCV | ≈ 97.7% CV accuracy |
| 4 | Chapter 6: Decision Trees | Moons (10,000 samples) | DecisionTreeClassifier, GridSearchCV | ≈ 87% test accuracy |
| 5 | Chapter 8: Dimensionality Reduction | MNIST | PCA, LLE, t-SNE | 95% variance kept |
| 6 | Chapter 10: Artificial Neural Networks | MNIST | Keras Sequential, TensorBoard | ≈ 97.8% test accuracy |
| 7 | Chapter 16: Natural Language Processing | SMS Spam | Text cleaning, CountVectorizer (char n-grams), Keras | ≈ 98.1% test accuracy |

Project 1 Chapter 1: Machine Learning Review<br>
Project 2 Chapter 3: Classification<br>
Project 3 Chapter 5: Support Vector Machines<br>
Project 4 Chapter 6: Decision Trees<br>
Project 5 Chapter 8: Dimensionality Reduction<br>
Project 6 Chapter 10: Artificial Neural Networks<br>
Project 7 Chapter 16: Natural Language Processing<br>

---

## Link to the Project Notebooks<br>
[Link to Project on Google Drive](https://drive.google.com/drive/folders/1YBT3o9fvnCf0ugUUSrad58tfpdrSdF3v?usp=sharing)<br>

---

## How to Run<br>
1. Open the Drive link above.<br>
2. Open any `.ipynb` file with Google Colab.<br>
3. Click **Runtime → Run all**. Project 5 takes about 10 minutes because of t-SNE and LLE.<br>
