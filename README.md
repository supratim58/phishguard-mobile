

:::writing{variant="standard" id="48291"}
# 📱 PhishGuard – Privacy-Preserving Phishing Detection System

PhishGuard is an on-device mobile security system that detects phishing SMS and emails in real time and isolates suspicious messages for user review — without sending any data to the cloud.

---

## 🚀 Features

- 🔍 Real-time phishing detection (on-device ML)
- 🔒 Privacy-first (no cloud, no data sharing)
- 📥 SMS ingestion and classification
- 🚨 Automatic quarantine of suspicious messages
- 🧑‍💻 User review dashboard (mark safe / phishing)
- 🔁 Feedback loop for model improvement
- ⚙️ Custom sensitivity & allow-list controls

---

## 🧠 How It Works

1. Incoming message is intercepted
2. Text is preprocessed
3. On-device ML model classifies it
4. If suspicious → moved to quarantine
5. User reviews and provides feedback

---

## 🏗️ Architecture

See full diagram: [`docs/architecture.md`](docs/architecture.md)

---

## 📂 Project Structure

phishguard-mobile/
├── app/ # Android app
├── ml/ # ML training + TFLite export
├── docs/ # Architecture + screenshots
├── README.md


---

## 🧪 Tech Stack

- Android (Kotlin)
- TensorFlow Lite (on-device ML)
- SQLite (local storage)
- Python (model training)

---

## 🔐 Privacy & Security

- All processing is done locally
- No message data leaves the device
- Encrypted storage (SQLCipher recommended)
- Minimal permissions required

---

## 📊 Model Details

- TF-IDF + Logistic Regression (MVP)
- Optimized for mobile inference
- Handles class imbalance with weighted training

---

## ⚡ Performance

- Inference time: <100ms
- Model size: <10MB
- Fully offline

---

## 🛠️ Setup Instructions

### 1. Clone the repo
```bash
git clone https://github.com/your-username/phishguard-mobile.git
cd phishguard-mobile

