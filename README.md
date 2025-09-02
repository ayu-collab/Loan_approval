#  Loan Approval Prediction App

This project is a **Machine Learning-powered Loan Approval Prediction App** built with **Streamlit**.  
It predicts whether a loan application will be **Approved** or **Rejected** based on applicant details.

---

##  Project Overview
- **Data**: Loan dataset (historical loan applications).  
- **Model**: Linear Regression.  
- **Features**: Includes applicant income, loan amount, dependents, property area, etc.  
- **Frontend**: Streamlit app for interactive predictions.  

---

## Running the App Locally

1. **Clone the repository**  
   ```bash
   git clone <your-repo-url>
   cd Project
   ```

2. **Install dependencies**  
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the Streamlit app**  
   ```bash
   streamlit run app.py
   ```

4. **Open browser**  
   Streamlit will provide a local URL (e.g., `http://localhost:8501`). Open it to use the app.

---

## Repository Structure

```
Project/
│── data.csv                 # Dataset
│── script.ipynb             # EDA + Model training notebook
│── model_rf.pkl             # Saved model
│── feature_list.pkl         # Feature order used in training
│── preproc_meta.pkl         # Preprocessing metadata
│── _encoders.pkl            # Encoders used for categorical variables
│── scaler.pkl               # Scaler used for feature normalization

│── app.py                   # Streamlit application
│── requirements.txt         # Dependencies
│── README.md                # Project documentation

```

---

##  Output (Optional)
You can add screenshots of the Streamlit app UI here.

---

##  Acknowledgements
- Dataset: Kaggle Loan Prediction dataset  
- Tools: Python, Scikit-learn, Streamlit, Pandas, Numpy  
