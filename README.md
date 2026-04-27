
# ObservoAI – AI-Based API Observability Platform

ObservoAI is an **AI-powered API monitoring, anomaly detection, and incident management platform** for **large-scale, distributed, multi-environment API ecosystems**.  
It delivers **real-time API health insights**, **predictive analytics**, and **AI-driven incident communication** — all visualized in **custom Grafana dashboards** with a **Next.js** frontend.


Demo Link : https://youtu.be/v2XaY78f0vQ
---
## 🚀 Features

- **Comprehensive API Monitoring**
  - Tracks APIs across **on-prem**, **cloud**, and **multi-cloud** environments.
- **Bank API Simulation**
  - A realistic, high-frequency transaction API to simulate complex, multi-step request journeys for testing.
- **Centralized Logging & Metrics**
  - Loki, Prometheus, and Tempo stack for log aggregation, metrics, and tracing.
- **Advanced Anomaly Detection**
  - **ARIMA** – Time-series forecasting for trend shifts.
  - **LSTM** – Deep learning for sequence-based performance degradation prediction.
  - **Isolation Forest** – Outlier detection for rare anomalies.
  - Each model integrated with **Grafana** via **FastAPI** as **custom metrics**.
- **Chat with Logs**
  - Query metrics & traces interactively using **PromQL** and **TraceQL** through a chat interface.
- **Root Cause Analysis**
  - LLM-powered analysis of anomalies and incident causes.
  - Can send **email reports** automatically when requested.
- **AI-Triggered Automated Phone Calls**
  - Critical incident alerts auto-triggered and handled by AI voice calls.
- **Real-Time Alerts**
  - Environment-aware alerts via **email**, **AI calls**, and **dashboard notifications**.
- **Predictive Analytics**
  - Forecasts upcoming failures and their impact on full request journeys.
- **Emergency Handling**
  - High-priority workflows for critical failures.
- **Scalable & Portable**
  - **Dockerized** for easy deployment and scaling.
- **Modern Frontend**
  - **Next.js** for a responsive, interactive user interface.

---

## 🛠️ Tech Stack

**Backend & AI**
- Python
- FastAPI
- ARIMA, LSTM, Isolation Forest (Scikit-learn, TensorFlow/PyTorch)
- OpenTelemetry SDKs
- LLM for RCA & automated reporting

**Logging, Metrics & Tracing**
- Loki
- Prometheus (PromQL queries)
- Tempo (TraceQL queries)
- Grafana (Custom dashboards & AI metrics)

**Frontend**
- Next.js

**Infrastructure**
- Docker


---

## 📌 Problem Statement

In modern distributed systems, APIs are deployed across **on-prem**, **cloud**, and **multi-cloud** environments.  
Monitoring such systems in real-time, detecting anomalies early, and understanding **cross-environment failures** is extremely complex.

**ObservoAI** solves this by:
- Using **ML & Deep Learning models** (ARIMA, LSTM, Isolation Forest) for multi-type anomaly detection.
- Integrating **metrics & traces directly into Grafana** for instant visualization.
- Enabling **AI-driven root cause analysis** via an LLM.
- Automating **critical alerting** via AI-triggered phone calls and emails.
- Allowing engineers to **chat directly with logs** using PromQL/TraceQL.

---

## 📊 Key Capabilities

### 🔍 Multi-Model Anomaly Detection
- **ARIMA** – Detects pattern shifts in API response time trends.
- **LSTM** – Predicts performance degradation based on sequential data.
- **Isolation Forest** – Flags rare, abnormal API behaviors.
- Each anomaly type is **exported as a Grafana metric** through FastAPI.

### 🤖 AI-Powered Analysis
- LLM root cause analysis with contextual recommendations.
- Interactive log querying via chat (PromQL/TraceQL).
- Auto-email incident reports when prompted.

### 📞 Automated AI-Driven Alerts
- AI-triggered voice calls for critical anomalies.
- Email + dashboard alert integration.
- Emergency priority routing.

### 📈 Predictive Analytics
- Forecasts risk of API journey failures.
- Estimates user impact for proactive action.

---
