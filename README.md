Heart Disease Prediction Using Machine Learning.
This project aims to predict whether a patient is suffering from heart disease based on various medical attributes. Multiple machine learning algorithms are applied, compared, and evaluated to determine the 
best-performing model.

📌 Project Objectives:
To perform exploratory data analysis (EDA) on heart disease dataset
To clean, preprocess, and visualize the dataset
To apply ML algorithms for prediction
To evaluate models using metrics like Accuracy, Confusion Matrix, ROC Curve, and AUC
To build a reliable classification model for early detection of heart disease

📂 Project Structure
Heart-Disease-Prediction/
│── HEART_DISEASE_PREDICTION.ipynb
│── heart.csv
│── README.md
│── requirements.txt (optional)
└── images/ (optional graphs & screenshots)

📊 Dataset Description

The dataset contains clinical features collected from heart patients.
Features include:
Feature	Description
Age	Age of the patient
Sex	Gender (1 = male, 0 = female)
cp	Chest pain type
trestbps	Resting blood pressure
chol	Serum cholesterol level
fbs	Fasting blood sugar
restecg	Resting electrocardiographic results
thalach	Maximum heart rate achieved
exang	Exercise-induced angina
oldpeak	ST depression induced by exercise
slope	Slope of the peak exercise ST segment
ca	Number of major vessels
thal	Thalassemia
target	0 = No heart disease, 1 = Heart disease

🧹 Data Preprocessing Steps:
Handling missing values:
Converting categorical columns into numeric form
Detecting and removing outliers
Scaling numeric features (if required)
Train-test splitting

🔍 Exploratory Data Analysis (EDA):
The notebook includes various visualizations:
Count plots
Correlation heatmap
Histogram distribution of features
Pair plots
Boxplots for outlier detection
EDA helps understand the pattern & importance of each feature toward disease prediction.

🧠 Machine Learning Models Applied:
The following algorithms were trained and compared:
Logistic Regression
Decision Tree Classifier
Random Forest Classifier
K-Nearest Neighbors (KNN)

📈 Model Evaluation Metrics:
Models were evaluated using:
Accuracy Score
Confusion Matrix → to check TP, TN, FP, FN
Precision, Recall, F1-score (Classification Report)
ROC Curve → True Positive Rate vs False Positive Rate
AUC Score → Area under the ROC curve
These metrics help identify the best performing model.

🏆 Best Performing Model:
From the experiments, Random Forest Classifier showed the best accuracy and strong ROC–AUC score, making it the most reliable model for prediction.

▶️ How to Run the Project:
1. Install Dependencies
pip install numpy pandas matplotlib seaborn scikit-learn
2. Launch Jupyter Notebook
jupyter notebook
3. Open and Run
HEART_DISEASE_PREDICTION.ipynb

📝 Conclusion:
This ML-based approach provides a reliable method for predicting heart disease using medical parameters.
With proper data preprocessing and model tuning, the predictions can support early diagnosis and help medical professionals.

##Future Enhancements

Deploy the model using Streamlit / Flask
Use Deep Learning for more advanced prediction
Integrate with a real-time medical dashboard
Improve accuracy with hyperparameter tuning

Author
Akanksha Chougule
MCA (Data Science & Machine Learning)
Python | Machine Learning | Data Analytics
