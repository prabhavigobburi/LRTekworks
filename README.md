# 🍷 Wine Quality Prediction using Linear Regression

## 📌 Project Overview

This project is a Machine Learning web application built using:
- Python
- Scikit-learn
- Streamlit

The application predicts the **quality of wine** based on its chemical properties using the **Linear Regression algorithm**.

The project also includes:
- Data Cleaning
- Data Preprocessing
- Feature Scaling
- Model Training
- Model Evaluation
- Model Saving
- Interactive Streamlit User Interface

---

# 📂 Project Structure

```bash
wine_quality_project/
│
├── app.py
├── model.py
├── preprocess.py
├── requirements.txt
├── wine_quality.csv
├── model.pkl
├── scaler.pkl
└── README.md
```

---

# 📊 Dataset Information

Dataset used:
Wine Quality Dataset

The dataset contains different chemical properties of wine samples.

## Features

- Fixed Acidity
- Volatile Acidity
- Citric Acid
- Residual Sugar
- Chlorides
- Free Sulfur Dioxide
- Total Sulfur Dioxide
- Density
- pH
- Sulphates
- Alcohol

## Target Variable

```python
quality
```

The target variable represents the wine quality score.

---

# ⚙️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Streamlit
- Joblib

---

# 🧹 Step 1: Data Cleaning

Data cleaning is performed in:
```python
preprocess.py
```

### Cleaning Steps

## 1. Remove Duplicate Rows

```python
df = df.drop_duplicates()
```

Duplicate records are removed to improve model accuracy.

---

## 2. Handle Missing Values

```python
df = df.dropna()
```

Rows containing null values are removed.

---

# 🔄 Step 2: Data Preprocessing

## Feature and Target Separation

```python
X = df.drop("quality", axis=1)
y = df["quality"]
```

- `X` → Input Features
- `y` → Output Variable

---

## Train-Test Split

```python
train_test_split()
```

Dataset is divided into:
- 80% Training Data
- 20% Testing Data

---

## Feature Scaling

Feature scaling is done using:
```python
StandardScaler()
```

### Why Scaling?

Different features have different ranges.
Scaling helps:
- Faster training
- Better convergence
- Improved model performance

---

# 🤖 Step 3: Model Training

Model training is performed in:
```python
model.py
```

## Algorithm Used

### Linear Regression

Linear Regression predicts continuous numerical values.

In this project:
- Input → Wine chemical properties
- Output → Predicted wine quality score

---

## Model Creation

```python
model = LinearRegression()
```

---

## Model Training

```python
model.fit(X_train, y_train)
```

The model learns relationships between features and wine quality.

---

# 📈 Step 4: Model Evaluation

The following metrics are used:

## Mean Squared Error (MSE)

```python
mean_squared_error()
```

Measures prediction error.

Lower MSE = Better model.

---

## R² Score

```python
r2_score()
```

Measures how well the model explains the data.

Closer to 1 = Better model.

---

# 💾 Step 5: Saving Model

The trained model is saved using:
```python
joblib.dump()
```

Files created:
- `model.pkl`
- `scaler.pkl`

These files are later used in the Streamlit application.

---

# 🌐 Step 6: Streamlit User Interface

The frontend application is built using:
```python
Streamlit
```

File:
```python
app.py
```

---

## Features of the UI

✅ User-friendly interface  
✅ Real-time prediction  
✅ Interactive input fields  
✅ Instant wine quality prediction  

---

# ▶️ How to Run the Project

## Step 1: Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Step 2: Train the Model

```bash
python model.py
```

This generates:
- `model.pkl`
- `scaler.pkl`

---

## Step 3: Run Streamlit Application

```bash
streamlit run app.py
```

---

# 🖥️ Streamlit Input Parameters

The user enters:

- Fixed Acidity
- Volatile Acidity
- Citric Acid
- Residual Sugar
- Chlorides
- Free Sulfur Dioxide
- Total Sulfur Dioxide
- Density
- pH
- Sulphates
- Alcohol

After clicking:
```python
Predict Quality
```

the model predicts the wine quality score.

---

# 📌 Example Prediction

Input:
```python
Alcohol = 10.5
pH = 3.2
Sulphates = 0.65
```

Output:
```python
Predicted Wine Quality: 6.25
```

---

# 📚 Machine Learning Workflow Used

```text
Dataset Collection
        ↓
Data Cleaning
        ↓
Data Preprocessing
        ↓
Feature Scaling
        ↓
Train-Test Split
        ↓
Model Training
        ↓
Model Evaluation
        ↓
Save Model
        ↓
Deploy with Streamlit
```

---

# 🎯 Advantages of This Project

- Beginner-friendly
- Real-world dataset
- Covers complete ML pipeline
- Interactive UI
- Easy deployment
- Good for resume and mini-projects

---

# 🚀 Future Improvements

Possible enhancements:
- Add multiple ML algorithms
- Improve UI design
- Add visualization graphs
- Deploy on Streamlit Cloud
- Add classification models
- Hyperparameter tuning

---

# 📖 Conclusion

This project demonstrates the complete implementation of a Machine Learning workflow using Linear Regression and Streamlit.

The application:
- Cleans and preprocesses data
- Trains a regression model
- Evaluates performance
- Provides real-time predictions through a web interface

It is a strong beginner-to-intermediate level Machine Learning project suitable for:
- Academic submissions
- Resume projects
- Mini-project demonstrations
- ML learning practice
