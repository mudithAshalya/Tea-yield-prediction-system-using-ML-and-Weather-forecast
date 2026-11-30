Sri Lanka Tea Yield Prediction System

A full-stack web application that predicts 30-day tea harvest yields (in total kilograms and kilograms per hectare) for Sri Lankan tea estates using a trained CatBoost machine learning model, real-time forecast data from the Open-Meteo Weather API, a FastAPI backend, a React (Vite) frontend, and a SQL Server Express database.

Key Features

30-Day Estate Yield Forecasting: Takes tea region/location, estate size in acres, and last fertilized date to calculate 30-day harvest projections (kg and kg/ha) as well as annualized estimates.

Live Weather Integration: Asynchronously fetches forecast weather data (temperature, rainfall, and sunshine duration) from Open-Meteo for Sri Lankan tea regions.

Agronomic & Feature Engineering: Computes fertilizer decay factors (based on 150 kg/acre every 90 days), seasonal classifications (Yala, Maha, Inter-monsoon), and engineered interaction/polynomial features before running the ML pipeline.

Authentication & Role Access: Supports user registration, login with JWT tokens and Bcrypt password hashing, user prediction history tracking, and admin controls.

Tech Stack

Frontend: React, Vite, JavaScript, CSS

Backend: Python, FastAPI, Uvicorn, Pydantic, HTTPX, Passlib, Python-Jose

Machine Learning: CatBoost, Scikit-learn, Pandas, NumPy, Joblib

Database: Microsoft SQL Server Express, SQLAlchemy ORM, PyODBC

Dependency Installation Guide

1. Clone the Repository

git clone <your-github-repository-url>
cd <your-project-folder>


2. Backend Dependencies (Python & FastAPI)

Make sure Python 3.10+ (Python 3.12 recommended) is installed on your machine.

Create and activate a virtual environment:

# Windows (Command Prompt / PowerShell)
python -m venv venv
venv\Scripts\activate

# macOS / Linux
python3 -m venv venv
source venv/bin/activate


Install backend and machine learning packages:

pip install -r requirements.txt


(Ensure catboost, fastapi, uvicorn, sqlalchemy, pyodbc, httpx, pandas, numpy, and scikit-learn are installed cleanly.)

3. Frontend Dependencies (React & Vite)

Make sure Node.js (LTS recommended) and npm are installed.

cd frontend
npm install


Return to the project root directory when finished:

cd ..


Database Creation & Setup Guide (SQL Server)

The backend connects to SQL Server Express using SQLAlchemy and PyODBC with Windows Authentication by default.

Step 1: Install SQL Server & ODBC Driver

Install Microsoft SQL Server Express (default instance .\SQLEXPRESS) and SQL Server Management Studio (SSMS).

Install ODBC Driver 17 for SQL Server (or ODBC Driver 18 for SQL Server) from Microsoft.

Step 2: Create the TeaYieldDB Database

Open SQL Server Management Studio (SSMS) (or run sqlcmd) and execute:

IF NOT EXISTS (SELECT name FROM sys.databases WHERE name = N'TeaYieldDB')
BEGIN
    CREATE DATABASE TeaYieldDB;
END
GO

USE TeaYieldDB;
GO


Step 3: Verify Database Configuration

Check app/core/config.py and update the database settings if your instance name or ODBC driver differs:

Server: .\SQLEXPRESS

Database Name: TeaYieldDB

ODBC Driver: ODBC Driver 17 for SQL Server (or ODBC Driver 18 for SQL Server)

Step 4: Table Creation

When you start the FastAPI backend, SQLAlchemy automatically creates the required database tables via Base.metadata.create_all(bind=engine) if they do not already exist.

Running the Application

1. Start the Backend Server

From the project root directory (with your virtual environment activated):

python run.py


API Base URL: http://127.0.0.1:8000

Interactive API Docs (Swagger): http://127.0.0.1:8000/docs

2. Start the Frontend Development Server

In a separate terminal:

cd frontend
npm run dev


Web Application URL: http://127.0.0.1:5173

Model & Data Files

Trained Model: Placed under app/ml/model/ (e.g., tea_yield_xgb_model.joblib or best_tuned_tea_yield_model.joblib).

Location Metadata: data/raw/locationData.csv containing Sri Lankan locations, coordinates, and elevation values.


