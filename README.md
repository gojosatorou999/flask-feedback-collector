# Flask Feedback Collector

A simple and efficient Flask-based API for collecting and managing user feedback entries. This application uses SQLite for storage and SQLAlchemy as the ORM.

## Features

- **Feedback Submission**: Store user names, emails, ratings, and messages.
- **Feedback Retrieval**: List all submitted feedback or retrieve specific entries.
- **SQLite Database**: Lightweight and portable data storage.
- **RESTful Endpoints**: Clean JSON API for easy integration.

## API Endpoints

### 1. Submit Feedback
- **URL**: `/feedback`
- **Method**: `POST`
- **Content-Type**: `application/json`
- **Body**:
  ```json
  {
    "name": "John Doe",
    "email": "john@example.com",
    "rating": 5,
    "message": "Great service!"
  }
  ```
- **Response (201 Created)**:
  ```json
  {
    "message": "Feedback submitted successfully",
    "feedback": { ... }
  }
  ```

### 2. Get All Feedback
- **URL**: `/feedback`
- **Method**: `GET`
- **Response**: A list of all feedback entries, sorted by most recent.

### 3. Get Specific Feedback
- **URL**: `/feedback/<id>`
- **Method**: `GET`
- **Response**: The feedback entry with the specified ID.

## Setup Instructions

1. **Install Dependencies**:
   ```bash
   pip install flask flask-sqlalchemy
   ```

2. **Run the Application**:
   ```bash
   python app.py
   ```
   The server will start on `http://127.0.0.1:5000`.

3. **Database**:
   The application automatically creates a `feedback.db` file in the root directory on the first run.
