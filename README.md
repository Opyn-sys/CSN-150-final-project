#  Local Network Port Scanner & Security Analyzer

## Project Overview

The **Local Network Port Scanner & Security Analyzer** is a Python-based defensive cybersecurity tool designed to identify open and closed network ports on a target system. Open ports may indicate active services that could be exploited if not properly secured. This project demonstrates a fundamental cybersecurity technique used for system auditing, network monitoring, and attack surface analysis.

The tool focuses on **defensive security awareness**, helping users understand which services are exposed on their systems and why monitoring open ports is critical for cybersecurity.

---

## Resources & Tools Used

### Software

* **Python 3**
* Built-in Python `socket` library
* Command-line interface (CLI)

### Environment

* Windows 10 / Windows 11
* Linux (Ubuntu/Kali)
* macOS (Python 3 installed)

### References

* Python Socket Documentation
* Basic Network Security & Port Scanning Concepts (CSN150 course material)

## ⚙️ Step-by-Step Installation & Configuration

### 1 Prerequisites

* Python 3 installed
  Verify installation:
  
python --version

### 2 Clone the Repository

- git clone https://github.com/your-username/port-scanner-project.git
cd port-scanner-project

### 3 Run the Tool

- python port_scanner.py

### 4 Configuration (Optional)

You can modify the following values inside `port_scanner.py`:

* **Target IP address**
* **Ports to scan**
* **Timeout duration**

Example:
python
target = "127.0.0.1"
ports = [21, 22, 80, 443, 3389]

## How It Works

* The tool attempts to connect to common service ports
* If a connection is successful, the port is marked **OPEN**
* If not, the port is marked **CLOSED**
* Results are displayed directly in the terminal

## Troubleshooting & Challenges Encountered

### Issue: Slow Scan Times

**Cause:** Socket timeout values were too high
**Solution:** Reduced timeout to balance speed and accuracy

### Issue: Inconsistent Results

**Cause:** Some services were not running consistently
**Solution:** Verified active services before scanning

### Issue: Port Selection

**Cause:** Too many ports created cluttered output
**Solution:** Focused on commonly exploited service ports

## 📸 Screenshots & Visual Documentation
<img width="924" height="815" alt="port scanner" src="https://github.com/user-attachments/assets/0bcdd84c-6b03-4b3c-beff-e1c916983b0b" />

##  Security Relevance

This project demonstrates:

* Network monitoring fundamentals
* Exposure analysis
* Defensive reconnaissance techniques
* Understanding of attack surface reduction

##  Future Improvements

* Add logging to file
* Implement banner grabbing
* Scan IP ranges instead of single host
* Export scan reports (CSV or TXT)

##  Author

**Ivan Reyes**
CSN150 – Cybersecurity
Fall 2025

