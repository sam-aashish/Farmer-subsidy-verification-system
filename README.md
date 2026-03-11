# Farmer Subsidy Verification System using Aadhaar and SMS Alerts

## Overview
Agricultural subsidies are essential for supporting farmers in India, but issues such as fraud, misallocation, and lack of transparency often prevent benefits from reaching the intended beneficiaries.

This research project proposes a **Farmer Subsidy Verification System** that integrates Aadhaar-based identification with SMS verification to create a transparent and farmer-verifiable subsidy distribution process.

The system enables government officers to log subsidy allocations through a web interface and automatically notify farmers through SMS alerts, allowing them to confirm whether the subsidy has been received.

---

## Research Objective
The goal of this project is to introduce a **two-way verification mechanism** into subsidy disbursal systems, ensuring that farmers actively participate in confirming subsidy receipt and enabling faster fraud detection.

---

## Key Features

- Aadhaar-based farmer identity verification
- Subsidy allocation logging through a Streamlit interface
- Real-time SMS alerts sent to farmers
- Farmer response mechanism to report non-receipt
- Automatic dispute flagging for investigation
- Secure database for farmer records

---

## System Architecture

The system consists of three major components:

1. **Officer Portal**
   - Built using Streamlit
   - Allows agricultural officers to register farmers and log subsidies.

2. **Central Database**
   - SQLite database storing farmer identity and subsidy records.

3. **SMS Verification Layer**
   - Twilio API sends SMS notifications to farmers.
   - Farmers can confirm or dispute subsidy receipt.

---

## Technology Stack

- Python
- Streamlit
- SQLite
- Twilio API
- Data Visualization (Matplotlib)

---

## Repository Structure

---

## Research Contribution

This work introduces a **lightweight and scalable subsidy verification mechanism** that enhances transparency in agricultural welfare distribution.

Unlike infrastructure-heavy approaches such as blockchain or biometric systems, this solution uses simple digital identity verification and SMS-based feedback, making it suitable for rural environments.

---

## Results

Experimental testing demonstrated:

- 75% of farmers confirmed subsidy receipt
- 15% of cases were flagged as disputes
- 10% SMS delivery failures due to inactive numbers

The system significantly improved transparency and fraud detection in subsidy distribution workflows.

---

## Author

**Aashish Vishwakarma**  
MCA Graduate | Data Analytics | AI Research

---

## Research Paper

The complete research paper is available in the repository documentation folder.
