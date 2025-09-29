1. 🏠 House Price Prediction & Search Application (Streamlit):

This repository contains a full-stack house price prediction application built using Streamlit and scikit-learn. It allows users to estimate the value of a house based on various features (Prediction Page) and search through the underlying dataset for houses within a specific budget (Search Page).

2. ✨ Features:

Price Prediction: Predicts the final sale price using a trained Random Forest Regressor model based on user-provided house features.

Model Persistence: The trained model, label encoders, scaler, and feature list are saved (.pkl files) to allow for fast loading without retraining every time the application starts.

House Search: Enables users to filter the raw housing data by a minimum and maximum price range.

Responsive UI: Built using Streamlit's interface with custom CSS for a clean, modern aesthetic.

3. ⚙️ Model and Data:

Model: Random Forest Regressor
Data Source: The application utilizes the data.csv file for training.

4. Preprocessing Steps:

Missing numerical values are imputed using the median.
Categorical features (city, statezip, condition, etc.) are processed using LabelEncoder.
Numerical features are scaled using StandardScaler.

5. 🚀 How to Run the Application;

This application requires Python and the following libraries:

1. Clone the repository:

Assuming you have cloned this project

2. Install dependencies:

pip install streamlit pandas numpy scikit-learn

3. Ensure data.csv is present:

Make sure your data.csv dataset is in the same directory as house_price_predictor.py.

4. Run the Streamlit App:

streamlit run house_price_predictor.py

The application will automatically open in your browser. If it is the first run, it will train the model, save the necessary files (house_model.pkl, etc.), and then display the interface. Subsequent runs will load the saved model instantly.