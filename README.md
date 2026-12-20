<!-- Header: animated waving banner (capsule-render) -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1F3A5F,100:2088FF&height=180&section=header&text=Ayush%20Wadje&fontSize=46&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=From%20sensor%20to%20screen&descAlignY=58&descSize=18" width="100%" alt="Ayush Wadje: From sensor to screen" />

<div align="center">

<a href="https://github.com/AyushWadje">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1000&color=2088FF&center=true&vCenter=true&width=600&lines=Self-healing+CI%2FCD+with+GitHub+Actions+%2B+n8n;Linux+%7C+Cloud+%7C+IoT+%7C+ML;Open+to+entry-level+software+roles" alt="Typing animation: Self-healing CI/CD, Linux, Cloud, IoT, ML, open to entry-level roles" />
</a>

I build the full path **from sensor to screen**: on-device models, backends, and the apps on top.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ayush%20Wadje-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ayush-wadje-a897a9234/)
[![Email](https://img.shields.io/badge/Email-ayushwadje%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:ayushwadje@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-AyushWadje-181717?style=flat&logo=github&logoColor=white)](https://github.com/AyushWadje)

</div>

---

## 🛠️ Selected Work

### 🆕 Self-Healing CI/CD Pipeline *(latest)*

[![CI Pipeline](https://github.com/AyushWadje/Self-healing-CI-CD-pipeline-using-n8n/actions/workflows/main.yml/badge.svg)](https://github.com/AyushWadje/Self-healing-CI-CD-pipeline-using-n8n/actions/workflows/main.yml)
![GitHub Actions](https://img.shields.io/badge/CI-GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![n8n](https://img.shields.io/badge/Automation-n8n-EA4B71?style=flat&logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/AI-OpenAI-412991?style=flat&logo=openai&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-20-339933?style=flat&logo=nodedotjs&logoColor=white)

When a build on `main` fails, GitHub Actions calls an n8n workflow. The workflow fetches the run logs and the changed file through the GitHub REST API, asks an OpenAI model for a fix, and opens a pull request from a `ci-fix/` branch. CI then tests that pull request: on a pass you get an email with the link, and on a fail the AI tries again, up to three attempts.

**Safeguards:** fixes to tests or workflow files are blocked · webhooks need a shared secret · nothing is merged automatically, so a person reviews every fix.

<!-- Demo GIF: record the real pipeline run, save it as docs/demo.gif in the pipeline repo, then remove this comment's arrows to show it.
<p align="center">
  <img src="https://raw.githubusercontent.com/AyushWadje/Self-healing-CI-CD-pipeline-using-n8n/main/docs/demo.gif" width="720" alt="Demo: a failed build becomes a fix pull request that passes its tests" />
</p>
-->

```mermaid
flowchart LR
    A["Push to main"] --> B["GitHub Actions:<br/>build and test"]
    B -- fails --> C["n8n webhook"]
    C --> D["Fetch logs + file<br/>(GitHub REST API)"]
    D --> E["OpenAI proposes a fix"]
    E --> F{"Guardrail:<br/>touches tests<br/>or workflows?"}
    F -- yes --> X["Email: could not fix"]
    F -- no --> G["Open fix PR<br/>(ci-fix/ branch)"]
    G --> H["CI tests the PR"]
    H -- pass --> I["Email: ready to review"]
    H -- "fail (under 3 tries)" --> E
    H -- "fail (3 tries)" --> X
```

`GitHub Actions` `n8n` `OpenAI` `GitHub REST API` `Node.js` · [**View the repo →**](https://github.com/AyushWadje/Self-healing-CI-CD-pipeline-using-n8n)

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

Both of my main IoT projects follow the same pattern: **read a signal → run a model → send the result → show it.**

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

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,java,kotlin,cpp,js,linux,aws,gcp,docker,githubactions,git,github&perline=12" alt="Python, Java, Kotlin, C++, JavaScript, Linux, AWS, Google Cloud, Docker, GitHub Actions, Git, GitHub" />
  <br/>
  <img src="https://skillicons.dev/icons?i=fastapi,flask,mysql,sqlite,pytorch,tensorflow,arduino,raspberrypi,flutter,react,firebase,vscode&perline=12" alt="FastAPI, Flask, MySQL, SQLite, PyTorch, TensorFlow, Arduino, Raspberry Pi, Flutter, React Native, Firebase, VS Code" />
</p>

| Area | Technologies |
|---|---|
| **Languages** | Python, Java, Kotlin, C++ (Arduino/embedded), JavaScript, SQL |
| **Backend & Cloud** | FastAPI, Flask, REST, JWT, Docker, Google Cloud Run, AWS |
| **CI/CD & Automation** | GitHub Actions, n8n, GitHub REST API, webhooks |
| **Linux & Security** | Linux administration, OpenLDAP, MIT Kerberos, NFSv4 |
| **Machine Learning** | PyTorch, TensorFlow/Keras, Scikit-learn, Transformers, TinyML |
| **IoT & Embedded** | ESP32, Raspberry Pi, nRF52840, MQTT, BLE |
| **Mobile** | React Native (Expo), Flutter, Android SDK, Firebase |
| **Data & Tools** | MySQL, SQLite, Git, GitHub, VS Code |

---

## 🐍 Contribution Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AyushWadje/AyushWadje/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/AyushWadje/AyushWadje/output/github-snake.svg" />
    <img alt="Snake eating my GitHub contribution graph" src="https://raw.githubusercontent.com/AyushWadje/AyushWadje/output/github-snake.svg" />
  </picture>
</p>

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

<!-- Footer: matching waving bar -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2088FF,100:1F3A5F&height=100&section=footer" width="100%" alt="" />
