# 🚗 Car Price Prediction using Machine Learning

This project is a **Machine Learning web application** that predicts the price of a used car based on various features such as car brand, year of manufacture, fuel type, kilometers driven, engine capacity, mileage, and more.

The application is built using **Python, Scikit-learn, and Streamlit**, providing an interactive web interface for users to input car details and get an estimated price instantly.

---

## 📌 Features

* Predicts **used car prices using Machine Learning**
* Interactive **web interface using Streamlit**
* Uses **real-world car dataset**
* Accepts multiple car parameters:

  * Brand
  * Year
  * Fuel Type
  * Transmission
  * Seller Type
  * Owner Type
  * Mileage
  * Engine Capacity
  * Max Power
  * Number of Seats
* Displays **instant price prediction**

---

## 🛠 Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Streamlit
* Pickle (for model serialization)

---

## 📂 Project Structure

```
CarPricePredict/
│
├── app.py              # Streamlit web application
├── model.pkl           # Trained machine learning model
├── Cardetails.csv      # Dataset used for training
├── README.md           # Project documentation
```

---

## ⚙ Installation

### 1️⃣ Clone the repository

```
git clone https://github.com/your-username/CarPricePredict.git
```

### 2️⃣ Navigate to the project folder

```
cd CarPricePredict
```

### 3️⃣ Install required libraries

```
pip install pandas numpy scikit-learn streamlit
```

---

## ▶ Running the Application

Run the Streamlit app using the following command:

```
streamlit run app.py
```

After running the command, open the **local URL shown in the terminal** (usually):

```
http://localhost:8501
```

---

## 📊 Input Parameters

The model predicts car prices based on the following features:

* Car Brand
* Manufacturing Year
* Kilometers Driven
* Fuel Type
* Seller Type
* Transmission Type
* Owner Type
* Mileage
* Engine Capacity
* Max Power
* Number of Seats

---

## 📈 Machine Learning Model

The model was trained using **Scikit-learn** on a dataset containing various car attributes and their prices.
The trained model is stored using **Pickle (`model.pkl`)** and loaded in the Streamlit application for prediction.

---

## 📷 Application Interface

Users select car details from dropdown menus and sliders, then click **Predict** to estimate the car price.

---

## 🚀 Future Improvements

* Add more datasets for better accuracy
* Deploy the app on **Streamlit Cloud / Heroku**
* Improve UI design
* Add graphical data visualization
* Add model performance metrics

---

## 👨‍💻 Author

**Jayesh Pawar**

---

## 📄 License

This project is open-source and available for learning and educational purposes.
