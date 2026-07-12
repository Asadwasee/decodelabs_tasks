# Task 1
# Rule-Based AI Chatbot

An intelligent, lightweight, and highly efficient rule-based AI chatbot developed as part of the **DecodeLabs Internship Program (Week 1 Project)**.

## Description
This project implements a classic rule-based conversational agent using pure Python. Instead of using resource-heavy deep learning libraries or inefficient, hard-to-maintain `if-elif` conditional ladders, this chatbot utilizes a **Python Dictionary (Hash Map)** structure to match user intents instantly with O(1) time complexity.

### Key Features:
* **Continuous Execution Loop:** Runs seamlessly in a continuous execution loop until a specific exit command is triggered.
* **Input Sanitization & Normalization:** Automatically processes user messages using `.lower()` and `.strip()` to prevent case-sensitivity or leading/trailing spacing issues.
* **Smart Fallback Mechanism:** Uses the dictionary `.get()` method to elegantly handle unknown queries with a default response without crashing.
* **Clean Exit Strategy:** Safely terminates the execution loop and closes the program when the user types 'exit' or 'bye'.

---

## Project Structure
* `chatbot.py` - The main Python script containing the chatbot logic and knowledge base.
* `README.md` - Complete project documentation and execution guide.

---

## How to Run

### Prerequisites
Make sure you have Python installed on your system. You can verify your installation by running this command in your terminal:
```bash
python --version

Steps to Execute
Open your terminal, command prompt, or VS Code terminal inside the project folder.

Run the chatbot script using the following command:

Bash
python chatbot.py

Interact with the chatbot by typing keywords like hello, products, payment, status, or help.

Type exit or bye to cleanly stop the program.
```
---
## Task 2 
# DecodeLabs Project 2: Data Classification Using AI

This repository contains the complete implementation of **Project 2: Data Classification Using AI** as part of the DecodeLabs curriculum. The project demonstrates a complete machine learning pipeline adhering to the **IPO (Input-Process-Output) Framework**.

## Project Overview
The core objective of this project is to build a Supervised Learning classification pipeline. It loads a benchmark dataset, performs feature scaling, splits data for validation, implements the K-Nearest Neighbors (KNN) algorithm, tunes hyperparameters using the Elbow Method, and provides a comparative analysis using an alternative algorithm (Decision Tree Classifier).

## IPO Framework Breakdown

### 1. Input Phase (Data & Preprocessing)
- **Dataset:** The standard Iris Benchmark Dataset (150 samples, 3 balanced classes, 4 structural features).
- **Feature Scaling:** Applied `StandardScaler` to ensure the mean is 0 and variance is 1, neutralizing scaling bias across features.

### 2. Process Phase (Model Training & Tuning)
- **Data Partitioning:** Implemented an 80/20 train-test split with row shuffling to ensure structural integrity and prevent order bias.
- **Primary Model:** Trained a **K-Nearest Neighbors (KNN)** classifier ($K=5$).
- **Hyperparameter Tuning:** Integrated **The Elbow Method** iterating through $K$ values (1 to 14) to monitor and plot the optimal error rate trend.
- **Alternative Solution:** Implemented a **Decision Tree Classifier** to fulfill the unique experimentation requirement.

### 3. Output Phase (Validation & Performance)
- Both the KNN and Decision Tree models achieved exceptional performance on the unseen test set:
  - **Accuracy:** 100% (1.00 Score)
  - Perfect precision, recall, and F1-score across all three classes (*Setosa*, *Versicolor*, *Virginica*).
- **Custom Inference:** Included an inference pipeline for real-time user inputs. A test input of `[[5.1, 3.5, 1.4, 0.2]]` successfully classified the flower as **SETOSA**.

## Technologies Used
- Python
- Google Colab / Jupyter Notebooks
- Scikit-Learn (Data splitting, Scaling, KNN, Decision Tree, Metrics)
- Pandas & NumPy (Data manipulation)
- Matplotlib (Hyperparameter error plotting)

## Conclusion & Next Steps
With the tabular data classification milestone successfully reached, the next phase of this track transitions from structured data into **Deep Learning and Computer Vision (CNNs)** for multi-class image preprocessing and classification.

