# sonar-vs-rock-and-mine-prediction-ml-
🚢 Sonar Rock vs Mine Prediction (Machine Learning Project)

This project is a simple and practical implementation of a machine learning model that classifies objects detected by sonar signals as either Rock or Mine. It uses a Logistic Regression model and basic data analysis techniques.
📌 Project Overview

Sonar signals are used to detect objects underwater. Each signal contains multiple numerical features. In this project, we:

Load and explore sonar dataset
Analyze patterns using visualization
Train a machine learning model
Evaluate its performance

The goal is to correctly predict whether an object is a Rock (R) or a Mine (M).
🛠️ Technologies & Libraries Used

The project is built using Python and the following libraries:

Pandas → Data loading and manipulation
NumPy → Numerical operations
Matplotlib → Data visualization
Seaborn → Advanced visualization (heatmap)
Scikit-learn → Machine learning model & evaluation

📂 Dataset
Dataset used: Sonar Dataset
Contains 208 rows and 61 columns
60 features (numeric sonar readings)
1 label column (R = Rock, M = Mine)

Project Workflow
1️⃣ Data Loading

The dataset is loaded using Pandas:

sonar_data = pd.read_csv('sonar.all-data.csv', header=None)

2️⃣ Data Exploration
Display first few rows → head()
Statistical summary → describe()
Count of classes → value_counts()
Group analysis → groupby()

3️⃣ Data Visualization

A correlation heatmap is used to understand relationships between features:

sns.heatmap(correlation, annot=True, cmap='Greens')

This helps in identifying patterns in sonar signals.

4️⃣ Data Preprocessing
Features (X): All columns except last
Labels (y): Last column
X = sonar_data.drop(columns=60, axis=1)
y = sonar_data[60]

5️⃣ Train-Test Split

Data is divided into training and testing sets:

train_test_split(X, y, test_size=0.1, stratify=y, random_state=1)
90% → Training
10% → Testing

6️⃣ Model Training

We use Logistic Regression:

model = LogisticRegression()
model.fit(X_train, y_train)

7️⃣ Model Evaluation

Accuracy is calculated for both training and testing data:

accuracy_score(y_pred, y_actual)
Training Accuracy → checks learning performance
Testing Accuracy → checks real-world performance

📊 Results

The model performs well with good accuracy on both training and testing datasets, showing that it can effectively classify sonar signals.
