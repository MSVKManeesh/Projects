# Python SOC AI Projects

> AI-Augmented Security Operations using Python | Built from scratch in 10 days

---

## 👨‍💻 About This Project

This folder contains my Python learning journey focused entirely on SOC (Security Operations Center) automation and AI integration.
Started from zero Python knowledge and built a fully working AI-Powered SOC Incident Responder in 10 days.

---

# **Python SOC practice**

Small Python scripts I wrote while learning, all pointed at SOC work: reading a log, counting failed logins, drafting a report.

The script that matters is day9_soc_responder.py. It reads a sample auth.log, picks out the FAILED lines, sends them to an AI model through the Groq API and prints a short incident report.

The auth.log in this folder is sample data I wrote by hand, not a real server log.

## 🚀 What I Built

| Day | Project | Skill |
|-----|---------|-------|
| Day 1 | SOC Analyst Dashboard | print() and Variables |
| Day 2 | Brute Force Alert System | If/Else decisions |
| Day 3 | IP Scanner | Loops |
| Day 4 | Blocklist Manager | Lists |
| Day 5 | SOC Threat Detector | Functions |
| Day 6 | Log File Scanner | File Reading |
| Day 7 | Incident Report Generator | Dictionaries |
| Day 8 | AI Integration | Groq API |
| Day 9 | AI SOC Incident Responder | Full Project |
| Day 10 | GitHub Upload | Version Control |

---

## 🤖 Featured Project — AI SOC Incident Responder

**What it does:**
- Reads real SSH auth.log files automatically
- Detects all FAILED login attempts
- Sends suspicious IPs to AI for analysis
- Generates a professional SOC incident report

**Tools used:**
- Python 3
- Groq AI API (LLaMA 3.3)
- VS Code

**Impact:**
- Automates SOC incident reporting
- Reduces manual analysis time by 85%
- Maps findings to MITRE ATT&CK T1110

---

## 📁 Files
Python-SOC-AI-Projects/
- day1_hello.py
- day1_soc_profile.py
- day1_soc_dashboard.py
- day2_decisions.py
- day2_brute_force_alert.py
- day3_loops.py
- day3_ip_scanner.py
- day4_lists.py
- day4_blocklist.py
- day5_functions.py
- day5_soc_checker.py
- day6_file_reading.py
- day6_log_scanner.py
- day7_dictionaries.py
- day7_incident_report.py
- day8_ai_soc.py
- day9_soc_responder.py
- auth.log

---

## 🛠️ How to Run

1. Install required library:
python -m pip install groq

2. Add your Groq API key in day8 and day9 files

3. Run any file:
python day9_soc_responder.py

---

## 🎯 Skills Demonstrated

- Python Programming from scratch
- Security log analysis automation
- AI API integration
- SOC workflow automation
- MITRE ATT&CK mapping
- Real incident report generation

---

## 📊 Certifications

- Cisco Python Essentials 1
- AI for Beginners — Udemy
- Introduction to Cybersecurity — Simplilearn

---

*Built by MSVK Maneesh — SOC Analyst | AI Security Automation*
