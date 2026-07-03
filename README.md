# Medical Insurance Charge Predictor

A Flask web application with JWT-based authentication that predicts medical insurance charges using a Linear Regression model.

---

## Features

- User Registration, Login, and Forgot Password
- JWT token-based route protection
- Medical insurance charge prediction via ML model
- MongoDB for user and prediction data storage

---

## Project Structure

```
├── artifacts/
│   ├── linear_reg_med_ins.pkl       # Trained Linear Regression model
│   └── med_ins_column_data.json     # Encoded column mappings
├── data/
│   └── medical_insurance.csv        # Dataset
├── src/
│   ├── notebooks/
│   │   └── Linear Regression - Medical Insurance.ipynb
│   ├── database.py                  # MongoDB connection helper
│   └── utils.py                     # MedicalInsurance prediction class
├── static/
│   └── images/
│       └── medical_insuracne_image.webp
├── templates/
│   ├── login.html
│   ├── register.html
│   ├── forget_password.html
│   ├── prediction.html
│   └── index.html
├── config.py                        # App configuration
├── main.py                          # Flask app entry point
└── requirement.txt
```

---

## Prerequisites

- Python 3.8+
- MongoDB running on `localhost:27017`

---

## Installation

```bash
pip install -r requirement.txt
```

---

## Configuration

Edit `config.py` to update settings:

| Variable               | Default                        | Description                  |
|------------------------|--------------------------------|------------------------------|
| `FLASK_HOST`           | `0.0.0.0`                      | Flask server host            |
| `FLASK_PORT`           | `5005`                         | Flask server port            |
| `MONGO_URL`            | `mongodb://localhost:27017`    | MongoDB connection URL       |
| `db_name`              | `test_db`                      | MongoDB database name        |
| `user_collection_name` | `collection_user`              | Collection for user accounts |
| `data_collection_name` | `collection_data`              | Collection for predictions   |

---

## Running the App

```bash
python main.py
```

Visit: [http://localhost:5005](http://localhost:5005)

---

## API Endpoints

### Public Routes

| Method | Endpoint             | Description                  |
|--------|----------------------|------------------------------|
| GET    | `/`                  | Redirects to login page      |
| GET    | `/login_page`        | Login UI                     |
| GET    | `/register_page`     | Register UI                  |
| GET    | `/forget_password_page` | Forgot password UI        |
| POST   | `/register`          | Register a new user          |
| POST   | `/login`             | Login and receive JWT token  |
| POST   | `/forget_password`   | Reset password using DOB     |

### Protected Routes (JWT Required)

| Method | Endpoint            | Description                        |
|--------|---------------------|------------------------------------|
| GET    | `/gender_options`   | Returns available gender values    |
| GET    | `/smoker_options`   | Returns available smoker values    |
| GET    | `/region_options`   | Returns available region values    |
| POST   | `/predict_charges`  | Predicts medical insurance charges |

---

## Prediction Input Fields

| Field      | Type   | Description                        |
|------------|--------|------------------------------------|
| `age`      | int    | Age of the individual              |
| `gender`   | string | Gender (from `/gender_options`)    |
| `bmi`      | float  | Body Mass Index                    |
| `children` | int    | Number of children                 |
| `smoker`   | string | Smoker status (from `/smoker_options`) |
| `region`   | string | Region (from `/region_options`)    |

---

## Dependencies

```
Flask==3.1.3
Flask-JWT-Extended==4.7.4
pymongo==4.17.0
pandas==3.0.3
```

---

## Notes

- JWT tokens expire after **10 minutes**. Re-login to get a new token.
- Passwords are stored as plain text — consider hashing with `bcrypt` for production.
- The prediction result is saved to MongoDB along with the input data.
