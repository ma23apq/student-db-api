# Student Management API with Database

## Description
A Flask-based REST API that performs CRUD operations with persistent storage using SQLite.

## Features
- Add student (POST)
- View students (GET)
- Update student (PUT)
- Delete student (DELETE)
- Data persistence using SQLite

## Tech Stack
- Python
- Flask
- SQLite
- REST API

## How to Run
1. python3 -m venv venv
2. source venv/bin/activate
3. pip install flask
4. python app.py

## Endpoints
- GET /students
- POST /students
- PUT /students/<id>
- DELETE /students/<id>
