# Hi, I'm Ayush Wadje 👋

I build the full path **from sensor to screen**: on-device models, backends, and the apps on top.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ayush%20Wadje-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ayush-wadje-a897a9234/)
[![Email](https://img.shields.io/badge/Email-ayushwadje%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:ayushwadje@gmail.com)

---

## 🛠️ Selected Work

### Aerolung
A lung stress index for asthma and COPD risk. It combines live air quality (PM2.5, O₃, NO₂) with the user's SpO₂ and breathing rate, and a TensorFlow/Keras model rates flare-up risk from **Low** to **Extreme**. The FastAPI backend uses JWT auth and keeps an exposure timeline in SQLite. The Expo app shows animated lungs and a live AQI heatmap.

`FastAPI` `TensorFlow/Keras` `React Native` `SQLite`

### Smart Insole Gait Analysis *(research, ongoing)*
A wearable insole that classifies a person's gait in real time. FSR402 pressure sensors and an MPU-6050 IMU feed TinyML inference on a Seeed XIAO nRF52840, and the result streams over BLE to a Flutter app.

`Embedded C++` `TinyML` `BLE` `Flutter`

### Secure Shared Storage
A three-VM lab that uses OpenLDAP for identity and MIT Kerberos for ticket-based single sign-on (realm `LAB.LOCAL`). It serves NFSv4 exports secured with `sec=krb5`.

`Linux` `OpenLDAP` `Kerberos` `NFSv4` `VirtualBox`

### ToxPredict-Transformer
A transformer that predicts chemical compound toxicity using self-attention over molecular features. Preprocessing, tokenization, training and evaluation are modular and reproducible. Models are scored with ROC-AUC and precision-recall, because on imbalanced data accuracy can look good while toxic compounds are missed.

`Python` `PyTorch` `Transformers` `Scikit-learn`

---

## 🔗 From Sensor to Screen

Both of my main projects follow the same pattern: **read a signal → run a model → send the result → show it.**

```mermaid
flowchart LR
    subgraph Insole["Smart Insole"]
        direction LR
        A1["FSR402 + IMU"] --> A2["TinyML on nRF52840"] --> A3["BLE"] --> A4["Flutter app"]
    end
    subgraph Aero["Aerolung"]
        direction LR
        B1["Air quality + vitals"] --> B2["Keras model"] --> B3["FastAPI + JWT"] --> B4["React Native app"]
    end
```

---

## 🐞 Debugging Notes: Kerberos Lab

| Issue found | Impact |
|---|---|
| 42-hour clock drift between VMs | Broke ticket validation |
| FQDN service principal missing from the keytab | Service authentication failed |
| Misconfigured `krb5.conf` on the NFS server | NFS could not use Kerberos |

**Tools used:** `kvno`, `klist`, `journalctl`
**Result:** Authenticated NFSv4 storage shared across all VMs.

---

## 🧰 Toolbox

| Area | Technologies |
|---|---|
| **Languages** | Python, Java, Kotlin, C++ (Arduino/embedded), JavaScript, SQL |
| **Backend & Cloud** | FastAPI, Flask, REST, JWT, Docker, Google Cloud Run, AWS, CI/CD |
| **Linux & Security** | Linux administration, OpenLDAP, MIT Kerberos, NFSv4 |
| **Machine Learning** | PyTorch, TensorFlow/Keras, Scikit-learn, Transformers, TinyML |
| **IoT & Embedded** | ESP32, Raspberry Pi, nRF52840, MQTT, BLE |
| **Mobile** | React Native (Expo), Flutter, Android SDK, Firebase |
| **Data & Tools** | MySQL, SQLite, Git, GitHub, VS Code |

---

## 🎓 Background

- 🏆 **Winner, HackNexus 2.0** with Team Copy-Paste. Our five-person team fixed last-minute bugs and shipped a working build before the deadline.
- ☁️ Deployed a containerized AI agent to **Google Cloud Run** with Docker, my first production deployment.
- 🎓 **B.Tech, Internet of Things**, Yeshwantrao Chavan College of Engineering, Nagpur (2024–2027)
- 🎓 **Diploma, Computer Engineering** (2020–2023)
- 📜 **Certifications**
  - Database Structures and Management with MySQL (Meta, Coursera, Nov 2025)
  - Complete UNIX & Linux OS Fundamentals Training (Infosys Springboard, Nov 2025)

---

<p align="center">
  <b>Hiring for an entry-level software role?</b><br>
  Reach me at <a href="mailto:ayushwadje@gmail.com">ayushwadje@gmail.com</a> or on <a href="https://www.linkedin.com/in/ayush-wadje-a897a9234/">LinkedIn</a>.
</p>
