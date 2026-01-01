#  Heart Disease Prediction System

A machine learning–based web application that predicts whether a person has heart disease based on medical parameters.  
The system uses a trained Random Forest model and provides predictions through a Flask web interface with MySQL database support.

---

##  Features
- User Registration & Login
- Heart Disease Prediction
- Machine Learning Model Integration
- Data storage using MySQL (XAMPP)
- Web interface using Flask, HTML, and CSS

---

##  Machine Learning Details
- Algorithm Used: Random Forest Classifier
- Dataset: Heart Disease Dataset
- Accuracy Achieved: ~90%
- Model saved using: `joblib` (`.pkl` file)

---

##  Technologies Used
- Python
- Flask
- Scikit-learn
- Pandas, NumPy
- MySQL (XAMPP)
- HTML, CSS

---

## 📂 Project Structure
ML project/
│
├── app_sql.py
├── Heart_ Disease_ Prediction Final.py
├── heart.csv
├── requirements.txt
│
├── templates/
│ ├── index.html
│ ├── login.html
│ └── register.html
│
├── static/
│ └── images
│
└── README.md

yaml
Copy code

---

##  How to Run the Project

### 1️ Clone the repository
```bash
git clone https://github.com/bhuvangujjarbhuvan-ctrl/heart-disease-prediction.git
cd heart-disease-prediction
2️ Install dependencies
bash
Copy code
pip install -r requirements.txt
3️ Start MySQL (XAMPP)
Open XAMPP Control Panel

Start MySQL

Create database ddbb

Create table user_register

4️ Run the Flask application
bash
Copy code
python app_sql.py
5️ Open browser
cpp
Copy code
http://127.0.0.1:5000/

=> Input Parameters
Age

Sex

Chest Pain Type

Resting Blood Pressure

Cholesterol

Fasting Blood Sugar

Rest ECG

Maximum Heart Rate

Exercise Induced Angina

Oldpeak

Slope

CA

Thal

=>Future Enhancements
Password hashing

User session management

Deployment on cloud (Render / PythonAnywhere)

Improved UI with Bootstrap

Model confidence score display







