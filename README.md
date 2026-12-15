# Real-Time Fraud Detection System

This project is a machine learning-based fraud detection system designed to identify potentially fraudulent financial transactions.

It analyzes transaction details and predicts whether a transaction is **Legitimate, Suspicious, or Fraudulent**. The project also includes a dashboard to display prediction results and help users understand the risk associated with each transaction.

The main goal was to explore how Machine Learning and MLOps practices can be used together to build a practical fraud detection application.

## Features

- Real-time transaction fraud prediction.
- Machine learning-based fraud classification.
- Detection of Legitimate, Suspicious, and Fraudulent transactions.
- Interactive dashboard for viewing prediction results.
- Fraud probability visualization.
- Transaction analysis and result monitoring.
- Separate API and dashboard components.
- Docker configuration for containerization.

## Technologies Used

- **Programming:** Python
- **Machine Learning:** Scikit-learn, XGBoost
- **Data Processing:** Pandas, NumPy
- **API:** FastAPI
- **Dashboard:** Streamlit
- **MLOps:** MLflow
- **Containerization:** Docker, Docker Compose
- **Version Control:** Git, GitHub

## Project Structure

```text
fraud-detection-system/
│
├── api/
├── dashboard/
├── data/
│   └── processed/
├── models/
├── src/
├── tests/
│
├── Dockerfile.api
├── Dockerfile.streamlit
├── docker-compose.yml
├── requirements.txt
├── run_local.bat
├── train_model.py
└── .gitignore
```

## How It Works

1. Transaction data is used to train the machine learning models.
2. The models learn patterns from transaction details.
3. When a transaction is submitted, the system analyzes its details.
4. The trained model predicts the possibility of fraud.
5. The result is displayed on the dashboard.
6. Users can view the transaction classification and its associated risk.

## Getting Started

### 1. Clone the Repository

```bash
git clone <your-repository-link>
cd fraud-detection-system
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Train the Model

```bash
python train_model.py
```

### 4. Run the Application Locally

On Windows, run:

```bash
run_local.bat
```

This batch file is provided to start the local application.


These files provide support for running the API and dashboard using containers.

## Future Improvements

- Improving model performance with more diverse transaction data.
- Adding continuous model monitoring.
- Exploring automated model retraining.
- Improving scalability and deployment.

## Screenshots

### 1. Dashboard

https://github.com/tejuu-k/fraud-detection-system/blob/d51de7d5968562102dcb18efd2670056c1a033a8/dashboard.png

### 2. Legitimate Transaction Prediction

https://github.com/tejuu-k/fraud-detection-system/blob/d51de7d5968562102dcb18efd2670056c1a033a8/legitimate.png

### 3. Suspicious Transaction Prediction

https://github.com/tejuu-k/fraud-detection-system/blob/d51de7d5968562102dcb18efd2670056c1a033a8/suspicious.png

### 4. Fraudulent Transaction Prediction

https://github.com/tejuu-k/fraud-detection-system/blob/d51de7d5968562102dcb18efd2670056c1a033a8/fradulent.png

### 5. Transaction Analysis

https://github.com/tejuu-k/fraud-detection-system/blob/d51de7d5968562102dcb18efd2670056c1a033a8/transaction.png

---

**Project:** Real-Time Fraud Detection System  
**Domain:** Machine Learning | MLOps | Financial Security
