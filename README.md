🍉 Fruit Price Prediction Web App

A full-stack Machine Learning project that predicts the price of any fruit (Apple, Banana, Grapes, Mango, Watermelon) based on the selected month.

This project includes:
✔ Data Cleaning (Handling Missing Values)
✔ Replacement Method
✔ Training ML Models (Linear Regression)
✔ Flask Backend
✔ HTML + CSS Frontend
✔ Multiple Models (one model per fruit)
✔ A clean UI for prediction

🧠 Project Overview

This project uses a fruits dataset containing monthly fruit prices.
Using Linear Regression, the app predicts future fruit prices based on seasonal trends.

User selects:

Fruit

Month

And the app displays the predicted price.

📊 Dataset Used

Columns:
date
apple(1kg)
banana(1 dozen)
grapes(1kg)
mango(1kg)
Water Melons(1)

Some values were missing, so the project uses:
fillna()
interpolate()
dropna()
Forward Fill & Backward Fill
Replacement (replace())

⚙️ Tech Stack Used
Machine Learning
pandas
scikit-learn
Linear Regression

Backend
Flask (Python)

Frontend
HTML
CSS

🧼 Data Cleaning (Task 1 & Task 2)

The dataset had missing values, so the following techniques were used:

df = df.replace({"": None, " ": None, -99999: None, -88888: None})
df = df.fillna(method='ffill').fillna(method='bfill')
df = df.interpolate()
df = df.dropna()

🧠 Training the ML Models

One model was trained for each fruit:

model_apple.pkl  
model_banana.pkl  
model_grapes.pkl  
model_mango.pkl  
model_watermelon.pkl  

Using:
model = LinearRegression()
model.fit(X, y)

Models are saved using:
pickle.dump(model, open("model_apple.pkl", "wb"))

🌐 Flask Backend

Backend loads all models:

models = {
    "Apple": pickle.load(open("model_apple.pkl", "rb")),
    "Banana": pickle.load(open("model_banana.pkl", "rb")),
    "Grapes": pickle.load(open("model_grapes.pkl", "rb")),
    "Mango": pickle.load(open("model_mango.pkl", "rb")),
    "Watermelon": pickle.load(open("model_Water Melons.pkl", "rb"))
}


Prediction route:

@app.route("/predict", methods=["POST"])
def predict():
    fruit = request.form["fruit"]
    month = request.form["month"]
    ...

🎨 Frontend (HTML + CSS)
The UI allows users to select a fruit & month and view the predicted price.
▶️ How to Run This Project

1️⃣ Install dependencies:
pip install flask pandas scikit-learn

2️⃣ Train the models:
python train_models.py

3️⃣ Run the Flask app:
python app.py

4️⃣ Open the app:
http://127.0.0.1:5000/

📂 Project Structure
FruitPricePrediction/
│── app.py
│── train_models.py
│── fruits_data.csv
│── model_apple.pkl
│── model_banana.pkl
│── model_grapes.pkl
│── model_mango.pkl
│── model_Water Melons.pkl
│── templates/
│     └── index.html
│── static/
│     └── style.css
│── README.md



⭐ Author
Student at APJ Abdul Kalam Technological University (KTU)
Skills: Python, Java, Machine Learning, Full Stack Development
