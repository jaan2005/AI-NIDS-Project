# AI-Based Network Intrusion Detection System

This project implements a basic AI-powered Network Intrusion Detection System (NIDS)
using Machine Learning. The system classifies network traffic as either Benign (normal)
or Malicious (attack).

This project is developed as part of an internship major project.

---

## Objective

The objective of this project is to understand how Machine Learning algorithms can be
used in cybersecurity to detect suspicious network activity and potential attacks.

---

## Tools and Technologies Used

- Python
- Streamlit (for dashboard interface)
- Scikit-learn (Random Forest Algorithm)
- Pandas and NumPy (data handling)
- Matplotlib and Seaborn (data visualization)

---

## Dataset

The project uses a simulated dataset inspired by the CIC-IDS2017 network intrusion
dataset. Synthetic data is generated to represent normal and malicious traffic patterns.

---

## How to Run the Project

1. Install Python (version 3.8 or above)
2. Install required libraries using:
   pip install -r requirements.txt
3. Run the application using:
   streamlit run nids_main.py
4. Open the browser and go to:
   http://localhost:8501

---

## Output

- A web-based dashboard is displayed
- Model accuracy and confusion matrix are shown
- Users can test traffic using a live simulator
- The system predicts whether traffic is Benign or Malicious

---

## Limitations

- Uses simulated data
- Does not capture real-time network packets
- Intended only for academic demonstration

---

## Future Scope

- Integration with real network traffic
- Use of advanced machine learning or deep learning models
- Deployment in real-world security environments

---

## Author

Faizan
