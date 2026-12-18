# Car Price Prediction API

An end-to-end Machine Learning project that provides car price predictions through a RESTful API built using **FastAPI**. The project combines machine learning, API development, authentication, caching infrastructure, containerization, and application monitoring.

## Overview

This project focuses on building a structured and deployable car price prediction system.

The application uses a trained Machine Learning model to generate price predictions through API endpoints. FastAPI handles API requests, while supporting components provide authentication, logging, exception handling, caching infrastructure, and monitoring.

## Features

- **Machine Learning:** Uses a trained Scikit-learn model for car price prediction.
- **REST API:** FastAPI-based backend for handling prediction requests.
- **Authentication:** Authentication functionality using Python-JOSE.
- **Data Validation:** Request validation using Pydantic.
- **Redis Integration:** Redis-based supporting infrastructure.
- **Logging:** Custom middleware for application logging.
- **Exception Handling:** Centralized exception handling.
- **API Monitoring:** Prometheus metrics using `prometheus-fastapi-instrumentator`.
- **Containerization:** Docker support for consistent application deployment.
- **Monitoring Stack:** Prometheus and Grafana integration.
- **Deployment:** Render deployment configuration.

## Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Backend Framework | FastAPI |
| Machine Learning | Scikit-learn |
| Data Processing | Pandas |
| Model Serialization | Joblib |
| Authentication | Python-JOSE |
| Validation | Pydantic |
| Caching Infrastructure | Redis |
| Monitoring | Prometheus |
| Visualization | Grafana |
| Containerization | Docker, Docker Compose |
| Deployment | Render |

## Project Structure

```text
car-price-prediction-project/
│
├── app/
│   ├── api/                 # API routes
│   ├── core/                # Core application functionality
│   ├── middleware/          # Custom middleware
│   ├── models/              # Model artifacts
│   └── main.py              # FastAPI application entry point
│
├── data/                    # Dataset files
│
├── notebooks/               # Jupyter notebooks
│
├── training/                # Model training components
│
├── Dockerfile               # Docker configuration
├── docker-compose.yml       # Multi-container configuration
├── prometheus.yml           # Prometheus configuration
├── render.yml               # Render deployment configuration
├── requirements.txt         # Python dependencies
└── .gitignore
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/SoumyaJain1407/car-price-prediction-project.git

cd car-price-prediction-project
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**macOS / Linux**

```bash
source venv/bin/activate
```

**Windows**

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Configure the environment variables required by the application:

```env
API_KEY=your_api_key
JWT_SECRET_KEY=your_secret_key
REDIS_URL=redis://localhost:6379
MODEL_PATH=app/models/model.joblib
```

Use your own secure credentials instead of the example values. Ensure the model artifact exists at the configured path.

### 5. Run the Application

Start the Redis server separately if you are running the application locally.

Run FastAPI using:

```bash
uvicorn app.main:app --reload
```

The application will be available at:

```text
http://localhost:8000
```

## API Documentation

FastAPI provides interactive API documentation.

Once the application is running, access:

- **Swagger UI:** http://localhost:8000/docs
- **ReDoc:** http://localhost:8000/redoc

The API includes authentication and prediction route groups.

## Docker Deployment

The project includes Docker and Docker Compose configurations for running the application and its supporting services.

### Run with Docker Compose

```bash
docker compose up --build
```

This configuration starts the following services:

| Service | Port |
|---|---|
| FastAPI | 8000 |
| Redis | 6379 |
| Prometheus | 9090 |
| Grafana | 3000 |

### Stop Containers

```bash
docker compose down
```

## Monitoring

The project integrates Prometheus and Grafana for application monitoring.

**Prometheus**

Prometheus collects application metrics exposed by the FastAPI instrumentation.

Access:

```text
http://localhost:9090
```

**Grafana**

Grafana provides a visualization interface for monitoring metrics.

Access:

```text
http://localhost:3000
```

## Deployment

The repository includes a `render.yml` configuration for deploying the FastAPI application on Render using Docker.

The deployment configuration uses the repository's Dockerfile and specifies the trained model path through the `MODEL_PATH` environment variable.

Ensure that all required environment variables and model artifacts are available in the deployment environment.

## Dependencies

All Python dependencies are maintained in:

```text
requirements.txt
```

Install them using:

```bash
pip install -r requirements.txt
```

## Future Improvements

- Improve model performance through additional experimentation and hyperparameter tuning.
- Introduce automated testing for API endpoints.
- Enhance prediction logging and monitoring.
- Implement CI/CD automation.
- Improve API security and configuration management.

## License

No license has been specified for this project.
