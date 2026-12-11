# Applied AI Solutions for Business and Technology<br>

**Sai Priya Guduru**<br>
Southwest Baptist University<br>
CIS 5523 - Applied AI Solutions for Business and Technology<br>

---

## Reflection<br>

**What I learned across all modules**<br>
In this course I completed seven projects that took me from the basics of machine learning to neural networks and natural language processing. I started with a review of machine learning concepts and an end-to-end project, then moved on to classification with the MNIST dataset, Support Vector Machines on the Wine dataset, Decision Trees, Dimensionality Reduction, Artificial Neural Networks with Keras, and an NLP project that classifies SMS messages as spam or ham.<br>
The classification project taught me that evaluating a model takes more than checking its accuracy. The classifier for digit 5 reached about 90% accuracy, but the classes were imbalanced and a dummy classifier could score almost the same. For digit 3, the accuracy was 0.9583, and looking at precision (0.9111), recall (0.6554), F1-score (0.7624), and ROC-AUC (0.9599) gave me a better picture of how the model performed.<br>
In the SVM project I saw how much preprocessing and hyperparameter tuning matter. LinearSVC scored about 91% on the raw data and about 97.7% after I scaled the features with StandardScaler. The default kernelized SVM scored about 97.0% in cross-validation, and after tuning C and gamma with RandomizedSearchCV the model reached about 97.8% on the test set. In the Decision Trees project I learned about overfitting and trained a forest of 1,000 trees on small subsets, using majority voting to get a slightly better result than a single tree. In Dimensionality Reduction I compared PCA, LLE, MDS, LDA, and t-SNE, and t-SNE gave the clearest visualization of the MNIST digits.<br>

**Skills I developed**<br>
- Data preprocessing: feature scaling, pipelines, and cleaning text by lowercasing and removing punctuation and stopwords before converting it to numbers with Bag-of-Words.<br>
- Model training and evaluation: cross-validation, confusion matrix, precision, recall, F1-score, ROC-AUC, and test set accuracy.<br>
- Model tuning: RandomizedSearchCV for the SVM, hyperparameter search for Decision Trees, and learning rate search, early stopping, and TensorBoard for neural networks.<br>
- Visualization: plotting results with Matplotlib, visualizing dimensionality reduction results, and comparing predicted and actual results.<br>
- Tools: Python, NumPy, Pandas, Matplotlib, Scikit-learn, and TensorFlow/Keras.<br>

**How these projects prepare me for real-world ML tasks**<br>
These projects gave me practice with the full workflow of a machine learning task: understanding the data, preparing it, choosing a model, training it, tuning it, and judging the results with suitable metrics. The topics connect to real uses such as fraud detection, credit scoring, medical diagnosis support, and spam filtering. My NLP spam classifier reached about 98.1% test accuracy and my neural network reached about 97.5% on the test data, so I have hands-on experience building models that give useful results on real datasets.<br>

## AI Statement<br>

I used Generative AI tools, mainly Gemini, as a learning assistant throughout these projects. I did not use it to skip the work. At the start of each assignment, I used it to clarify the instructions and to break unfamiliar topics into smaller steps. It helped me understand concepts such as classification metrics like precision, recall and ROC-AUC, how SVM kernels work, how PCA and t-SNE differ, how a neural network is structured and how text is converted into numbers with Bag-of-Words. In the neural network project, it also helped me visualize the network architecture so that I could understand how the layers connect.<br>

I also used AI to read and understand the code in my notebooks, to find the causes of errors and possible fixes, and to make sense of outputs that confused me. I read each explanation carefully, then ran and tested the code myself and made changes where they were needed. The results, tables and charts in my notebooks come from running that code. I wrote my own answers and reflections for each assignment, and I am responsible for the work I submitted. Using AI this way helped me understand the material more deeply, and I can explain the work in my own words.<br>

## Projects Completed in This Course<br>

**Project 1 Chapter 1: Machine Learning Review**<br>
I reviewed the fundamentals of machine learning and worked through an end-to-end machine learning project on housing data. This covered exploring and visualizing the data, preparing it with pipelines, training several models, comparing them with cross-validation, and fine-tuning the best one with Grid Search and Randomized Search.<br>

**Project 2 Chapter 3: Classification**<br>
I trained binary classifiers on the MNIST dataset for the digits 5 and 3 and measured them with cross-validation, the confusion matrix, precision, recall, F1-score, and the ROC curve.<br>

**Project 3 Chapter 5: Support Vector Machines**<br>
I trained SVM models on the Wine dataset, compared LinearSVC with kernelized SVM, and tuned C and gamma with randomized search to reach about 97.8% test accuracy.<br>

**Project 4 Chapter 6: Decision Trees**<br>
I trained Decision Tree classifiers, tuned their hyperparameters, and built a Random Forest by hand from 1,000 trees using majority voting. I also wrote about overfitting and real-world uses such as credit scoring and medical diagnosis.<br>

**Project 5 Chapter 8: Dimensionality Reduction**<br>
I used PCA, LLE, MDS, LDA, and t-SNE on MNIST images to reduce features and visualize the data, and compared classifier performance before and after reducing the dimensions.<br>

**Project 6 Chapter 10: Artificial Neural Networks**<br>
I built and trained neural networks with Keras, found a good learning rate, used early stopping and TensorBoard, and wrote about how a perceptron works and the advantages and disadvantages of ANNs.<br>

**Project 7 Chapter 16: Natural Language Processing**<br>
I built an SMS spam classifier using text preprocessing, tokenization, Bag-of-Words with CountVectorizer, and a TensorFlow/Keras neural network that reached about 98.1% test accuracy. I also made a flowchart of the process and an interactive interface for testing messages.<br>

## Link to the Project Notebooks<br>

[Link to Project on Google](https://drive.google.com/drive/folders/1GUxvXhqrEzuVH72qBXZEh6WrxCGjVUFb?usp=sharing)<br>

---

## Conclusion<br>

Completing these seven projects was a valuable learning experience for me. Each assignment showed me a different machine learning technique, and doing the work myself helped me connect the theory from the chapters with real programming. I can now choose a suitable algorithm, prepare the data, train a model, and judge the results with metrics such as precision, recall, and F1-score along with accuracy.<br>
This course has increased my interest in Artificial Intelligence and how it can be used in business and technology. I look forward to using these skills in future projects and real-world work.<br>

**Thank you for visiting my AI for Business Learning Portfolio!**<br>
