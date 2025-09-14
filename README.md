# PhishDetector 🔍

A machine learning-based application designed to detect phishing emails with high accuracy. This project demonstrates robust software engineering practices, including comprehensive unit testing, containerization with Docker, and model serving.

## 🚀 Features

- **ML-Powered Detection**: Utilizes a Scikit-learn model to classify emails as "Phishing" or "Legitimate".
- **Data Preprocessing**: Cleans and transforms raw email text into meaningful features.
- **RESTful API**: Provides a simple endpoint for email classification.
- **Fully Tested**: High test coverage for all core components including data processing, feature extraction, and model inference.
- **Containerized**: Packaged with Docker for consistent, reproducible environments.

## 🛠️ Tech Stack

- **Language**: Python 3.9+
- **ML Framework**: Scikit-learn, Pandas, NumPy
- **Testing**: Pytest, Pytest-cov (for coverage)
- **Containerization**: Docker
- **Web Framework**: Flask (or FastAPI)

## 📦 Installation

### Prerequisites
- Docker
- Git

### Using Docker (Recommended)
1.  Clone the repository:
    ```bash
    git clone https://github.com/yash-katiyar-22/PhishDetector.git
    cd PhishDetector
    ```
2.  Build the Docker image:
    ```bash
    docker build -t phishdetector .
    ```
3.  Run the container:
    ```bash
    docker run -p 5000:5000 phishdetector
    ```
The application will be available at `http://localhost:5000`.

### Local Development Setup
1.  Create a virtual environment and install dependencies:
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows: venv\Scripts\activate
    pip install -r requirements.txt
    ```
2.  Run the application:
    ```bash
    python app/app.py
    ```

## 🧪 Testing

This project emphasizes Test-Driven Development (TDD) and high test coverage.

- To run the entire test suite:
    ```bash
    pytest -v
    ```
- To run tests with coverage report:
    ```bash
    pytest --cov=app --cov-report=term-missing
    ```
- The test suite includes:
    - Unit tests for data preprocessing functions.
    - Unit tests for feature extraction logic.
    - Unit tests for the ML model's prediction function.
    - Integration tests for the API endpoints.

## 📁 Project Structure
