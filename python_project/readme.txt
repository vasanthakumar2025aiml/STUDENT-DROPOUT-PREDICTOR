STUDENT DROPOUT PREDICTOR
==========================

Overview
--------
This project uses a Random Forest classifier to predict whether a student will
Dropout, Enroll, or Graduate. It includes a Flask web interface and a JSON API.

Requirements
------------
- Python 3.9 or later
- The packages listed in requirements.txt

Setup
-----
1. Open a terminal in the python_project directory.
2. Create and activate a virtual environment:

   python -m venv .venv
   .venv\Scripts\activate

3. Install dependencies:

   python -m pip install -r requirements.txt

Train the Model
---------------
Ensure dataset.csv contains a column named "Target". Then run:

python train_model.py

This creates model.joblib, label_encoder.joblib, and model_features.joblib
inside the models directory.

Run the Application
-------------------
Start the Flask server:

python app.py

Open http://localhost:5000 in your browser.

Test the API
------------
With app.py running, open another terminal and run:

python test_api.py

The test script sends a 34-value feature array to:

POST http://localhost:5000/predict

Example request body:

{
  "features": [1, 8, 2, 11, 1, 1, 1, 1, 2, 6, 4, 1, 0, 1, 1, 1, 1, 19, 0, 0, 6, 14, 2, 10.0, 0, 0, 6, 6, 0, 0.0, 0, 13.9, -0.3, 0.79]
}

Project Files
-------------
app.py                  Flask web application and prediction API
train_model.py          Dataset preprocessing and model training
test_api.py             Example API test client
dataset.csv             Training dataset
requirements.txt        Python dependencies
templates/index.html    Web interface
models/                 Saved model and preprocessing artifacts
