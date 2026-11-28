SenaGistics – AI-Powered Consumables Management System

SenaGistics is an academic AI/ML prototype designed to support the monitoring and analysis of fuel and ammunition consumables at depot level. It combines an interactive dashboard, time-series forecasting, anomaly detection, an intent-based assistant, and an audit-trail interface in a single Streamlit application.
The project demonstrates how machine learning and data-driven decision support can help users monitor consumption patterns, estimate future fuel requirements, and identify unusual consumption behaviour.

Features
Consumption Dashboard: Displays depot-level fuel and ammunition consumption information.
Fuel Forecasting: Uses an LSTM-based sequence model to support next-day fuel consumption forecasting.
Anomaly Detection: Flags potentially unusual consumption patterns for human review.
Agent Assistant: Classifies supported user requests into intent categories and displays relevant recommendations.
Audit Trail: Provides an interface for reviewing recorded events and integrity-related indicators.
Data Handling: Supports local CSV data and simulated demonstration data.

Technology Stack
Python
TensorFlow
Streamlit
LSTM (Long Short-Term Memory)
Machine Learning
Data Visualization
CSV Data Processing

Application Modules
The application contains four main sections:
Overview – Displays consumption-related information.
Forecast & Anomaly – Presents fuel forecasts and unusual consumption indicators.
Agent Assistant – Maps supported user requests to relevant recommendations.
Secure Audit Trail – Displays audit records and integrity-related information.

Data Source
The application can use a local depot_consumption.csv file when available. Otherwise, it generates synthetic data for demonstration purposes.
Synthetic data is used to demonstrate the workflow and should not be interpreted as real-world operational data.

Project Scope
SenaGistics is an academic prototype intended for demonstration and human-reviewed decision support. It is not connected to operational defence infrastructure, does not execute procurement actions, and has not been validated using real-world military logistics data.

Future Improvements
Evaluate forecasting performance using verified datasets.
Improve anomaly detection and intent classification.
Enhance dashboard usability and reporting.
Strengthen audit-trail verification and testing.
Explore deployment and integration possibilities.

Project Type
Academic Major Project – B.E. Artificial Intelligence & Data Science
