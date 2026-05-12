# 🏠 Home Price Prediction Model

A Machine Learning project that predicts house prices based on features such as location, square footage, number of bedrooms, and bathrooms using **Linear Regression**.

This project demonstrates the complete machine learning workflow including:

- Data Cleaning & Preprocessing
- Feature Engineering
- Outlier Removal
- Model Training
- Hyperparameter Tuning
- Model Evaluation
- Model Deployment Ready (.pickle file)

---

## 🚀 Project Overview

This project predicts real estate prices using a trained **Linear Regression model** built with **Python** and **Scikit-learn**.

The model takes the following input features:

- **Location**
- **Total Square Feet**
- **BHK (Bedrooms)**
- **Bathrooms**

And predicts:

- **Estimated House Price**

---

## 🛠 Tech Stack

- **Python**
- **NumPy**
- **Pandas**
- **Scikit-learn**
- **Matplotlib**
- **Pickle**
- **Jupyter Notebook**

---

## 📂 Project Structure

```bash
Home-Price-Prediction/
│
├── Home_price_model.pickle     # Trained ML model
├── columns.json               # Feature columns
├── Bangalore_House_Data.csv   # Dataset
├── model_training.ipynb       # Training notebook
├── server.py                  # Prediction API
├── requirements.txt           # Dependencies
└── README.md
```

---

## ⚙️ Model Training Steps

### 1. Data Collection
Used Bangalore house dataset containing:

- Area type
- Availability
- Location
- Size
- Total sqft
- Bath
- Price

---

### 2. Data Cleaning

Performed:

- Handling missing values
- Removing invalid records
- Converting range values into numeric
- Feature normalization

---

### 3. Feature Engineering

Applied:

- One-Hot Encoding for location
- Numeric transformation
- Dimensionality reduction

---

### 4. Outlier Detection & Removal

Removed outliers using:

- Standard deviation filtering
- Business logic constraints

Example:

- Price per sqft anomalies
- Bathroom > Bedroom anomalies

---

### 5. Model Selection

Tested multiple algorithms:

- Linear Regression ✅
- Lasso Regression
- Decision Tree Regressor

Selected **Linear Regression** for best performance.

---

## 📊 Model Performance

Evaluation Metric:

- **R² Score**
- Cross Validation Accuracy

Achieved strong prediction accuracy on test dataset.

---

## 🔮 Prediction Example

Input:

```python
Location = "1st Phase JP Nagar"
Sqft = 1000
BHK = 2
Bathrooms = 2
```

Output:

```python
Predicted Price: ₹83.49 Lakhs
```

---

## ▶️ How to Run

### Clone Repository

```bash
git clone https://github.com/yourusername/Home-Price-Prediction.git
cd Home-Price-Prediction
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Prediction Server

```bash
python server.py
```

---

## Load Model Manually

```python
import pickle

with open('Home_price_model.pickle', 'rb') as f:
    model = pickle.load(f)

prediction = model.predict(...)
print(prediction)
```

---

## 📈 Future Improvements

- Flask/FastAPI Deployment
- Web Interface
- Real-time API Predictions
- Model Optimization
- Deep Learning Comparison

---

## 🤝 Contribution

Contributions are welcome.

Fork the repository and create a pull request.

---

## 👨‍💻 Author

**Chandra Shekhar Sahu**

MCA | Machine Learning Enthusiast | Data Science Learner

- Python Developer
- Machine Learning Engineer Aspirant
- AI & Data Analytics Enthusiast

---

## ⭐ Support

If you found this useful, please give **star this repository** ⭐
