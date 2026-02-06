# 🩺 Diabetes Prediction using Machine Learning

## 📌 Project Overview
This project builds a machine learning model to predict whether a person is diabetic based on medical attributes such as glucose level, blood pressure, BMI, and age.  
The model is trained using the **Support Vector Classifier (SVC)** with a linear kernel, and includes steps for data preprocessing, training, evaluation, and deployment.

---

## 👩‍💻 Author
**Mehjabin Tonny**

---

## ⚙️ Tech Stack
- Python (NumPy, Pandas, Scikit-learn)
- Jupyter Notebook / Google Colab
- Streamlit (for deployment)
- Pickle (for model saving/loading)

---

## 📂 Dataset
- **Source:** `diabetes.csv`  
- **Shape:** 768 rows × 9 columns  
- **Target Variable:** `Outcome` (1 = Diabetic, 0 = Not Diabetic)

---

## 🚀 Workflow
1. **Data Loading & Exploration**
   - Read dataset with Pandas
   - Inspect shape, summary statistics, and missing values
   - Analyze target distribution

2. **Data Splitting**
   - Features (`X`) and target (`Y`)
   - Train-test split (80% train, 20% test)

3. **Model Training**
   - Support Vector Classifier (SVC) with linear kernel
   - Fit model on training data

4. **Evaluation**
   - Accuracy on training and test sets
   - Predictions on sample input

5. **Model Deployment**
   - Save trained model using Pickle
   - Load model for future predictions
   - Build predictive system for real-time input

---

## 📊 Results
- Training Accuracy: ~ (printed in notebook)  
- Test Accuracy: ~ (printed in notebook)  
- Example Prediction:  
  - Input: `(5,166,72,19,175,25.8,0.587,51)`  
  - Output: **Diabetic**

---

## 🛠️ How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/username/diabetes-prediction.git
   cd diabetes-prediction
   
Install dependencies:

bash
pip install -r requirements.txt
Run the notebook:

bash
jupyter notebook 9_Deploying_Machine_Learning_Model_Using_Streamlit.ipynb
(Optional) Deploy with Streamlit:

bash
streamlit run app.py
🤝 Contributing
Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

📄 License
This project is licensed under the MIT License.
[Watch Demo Video](Diabetes_Prediction_Web_App_Video.mp4)

