<div align="center">

# Hey, I'm Eddie 👋

### AI/ML Engineer · Data Engineering · Software Engineering · IT & Systems

**I build machine learning that runs outside the notebook, and the systems it runs on.**

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=16&pause=1200&color=14B8A6&center=true&vCenter=true&width=650&lines=Machine+Learning+%C2%B7+LLM+Apps+%C2%B7+Data+Pipelines+%C2%B7+Cloud;Windows+%C2%B7+Windows+Server+%C2%B7+Linux+%C2%B7+Networking+%C2%B7+Security;Python+%C2%B7+TypeScript+%C2%B7+SQL+%C2%B7+React+%C2%B7+AWS;MSCS+%40+Stevens+%C2%B7+AWS+Certified+AI+Practitioner" alt="Typing SVG" />

<br>

<a href="https://www.linkedin.com/in/sungjune-moon-972007237"><img src="https://img.shields.io/badge/LinkedIn-0F766E?style=flat-square&logo=linkedin&logoColor=white" /></a>
<a href="mailto:sungjune.moon@gmail.com"><img src="https://img.shields.io/badge/Gmail-0F766E?style=flat-square&logo=gmail&logoColor=white" /></a>
<a href="https://github.com/EMoon-03?tab=repositories"><img src="https://img.shields.io/badge/All_Repos-0F766E?style=flat-square&logo=github&logoColor=white" /></a>

</div>

---

## 👨‍💻 About Me

I'm an **MSCS student at Stevens Institute of Technology** (ML & AI, GPA 3.83) with a B.A. in Computer Science from Rutgers, based in northern New Jersey near NYC.

I care about the part of ML that comes *after* the notebook: turning models into **APIs, CLIs, and full-stack apps** that people can actually run, test, and trust. Most of what I build is Python, with React and TypeScript when it needs a face.

I'm just as comfortable on the systems side: installing software as a service on **Linux and Windows**, wiring it to email and databases, and keeping machines secure. I coach high school teams for the **CyberPatriot** cyber defense competition, where they find and fix security weaknesses on Windows, Windows Server, and Linux.

### 🏆 Highlights

- **0.824 ROC AUC with XGBoost**, the best of 11 models on 53,501 real NYC building-inspection filings (team project, CS 513)
- **Radio-signal classifier** trained only on simulated signals that names real satellite QPSK (**28 of 28** windows) and says **"uncertain"** instead of guessing on signals it has never seen; **7 signal types at 99.2%**, with a whole-recording scanner
- **One-command install** of a FastAPI + PostgreSQL app as a background service on Linux (systemd) and Windows, with a [live demo](https://job-tracker-demo.onrender.com)
- **AWS Certified AI Practitioner**

> 🎯 **Open to:** internships and full-time roles in **AI/ML engineering, data engineering, software engineering, and IT**. The fastest way to reach me is [email](mailto:sungjune.moon@gmail.com).

---

## 🧠 Model Card

<sub>Every good model ships with a model card. So does this one.</sub>

```yaml
model:        eddie-moon
version:      v2026.12-beta          # stable release expected Dec 2027 (MSCS)
architecture: Python-first, full-stack capable

training_data:
  - B.A. Computer Science · Rutgers University (2021–2025) · Dean's List ×4
  - M.S. Computer Science · Stevens Institute of Technology · ML & AI · GPA 3.83
  - 6 months of live-debugging other people's code (and lab computers) at the Rutgers CS help center
  - Coaching CyberPatriot teams on Windows, Windows Server & Linux security (2026–present)

fine_tuned_on: [FastAPI, React, TypeScript, scikit-learn, XGBoost, PyTorch, LLM APIs, PostgreSQL, Linux, Windows Server]

intended_use:
  - Turning ML ideas into shippable services and tools
  - Backend APIs, data pipelines, developer CLIs
  - Deploying, troubleshooting, and securing Windows & Linux systems

out_of_scope:
  - Leaving a model in a Jupyter notebook forever

known_limitations:
  - Will refactor your CLI into a plugin system
  - Caffeine-dependent (prior production deployment as a barista, 2025–2026)

current_epoch: Job Tracker · NYC facade-safety models with XGBoost and SHAP
next_epoch:    Aircraft-engine predictive maintenance (remaining useful life)
```

---

## ⚡ Featured Engineering

### 📡 SpectrumSense
**Signal Classifier That Knows When to Say "Uncertain"** &nbsp;
![Status](https://img.shields.io/badge/status-v2-14B8A6?style=flat-square)
![Tests](https://img.shields.io/badge/tests-510-14B8A6?style=flat-square)

*Classifies radio I/Q samples as noise, BPSK, or QPSK in the app, and seven signal types (adding 8PSK, 16-QAM, AM, FM) in an extended model. It trains on simulated signals only, names a real satellite recording, and turns a whole SDR recording into a timeline.*

**Highlights**

- 🌍 **Simulated training, real signal:** trained on simulated signals only, it names **all 28** QPSK windows inside the packets of a real satellite recording (0 before), after measuring that a wandering carrier phase, more than pulse shape, was the gap
- 🎯 **Abstains instead of guessing:** **99.7% accurate** on the held-out windows it answers, and it flags **every** unseen 8PSK and pure-tone probe at 5 and 10 dB as **"uncertain"** instead of mislabeling it
- 📈 **A threshold you can defend:** detection curves show what each "uncertain" limit costs in declined known signals, including the model's weak spot, 16-QAM
- ⏱️ **Measures the symbol rate itself:** 125.03 against a true 125 symbols per second on the real recording, then resamples in one click; never a wrong rate in its tests
- 📶 **Seven signal types:** extended model over noise, BPSK, QPSK, 8PSK, 16-QAM, AM and FM at **99.2% accuracy (99.7% when it answers)** across five seeds
- ⚖️ **Measured model choice:** logistic regression matched boosted trees and a random forest on accuracy and on reliability when it answers, so the simpler, fully explainable model won
- 🛰️ **Whole-recording scanner:** classifies every window of an SDR file and reports a timeline of what was on the air, when, and how far above the noise floor
- 📻 Analyze your **own SDR recordings** (SigMF, raw, WAV, CSV), tested against a **real satellite QPSK recording** (CC BY 4.0), with a tool to train on labeled real data using a split in time
- 🔗 **Typed API contract:** frontend types generated from FastAPI's OpenAPI schema
- ✅ **GitHub Actions CI** (Python 3.10 & 3.12, lint + type-checked Next.js build) and **one-click Render deploy** of API and website

<details>
<summary><b>🔍 View pipeline</b></summary>
<br>

```text
   Simulated or uploaded I/Q
               │
               ▼
 Measure symbol rate, resample
               │
               ▼
      Feature extraction
               │
               ▼
      Logistic regression
               │
               ▼
          Confident?
        ┌──────┴──────┐
       yes            no
        ▼             ▼
 Noise·BPSK·QPSK  Uncertain
        └──────┬──────┘
               ▼
            FastAPI
               │
               ▼
       Next.js dashboard
```

</details>

**Stack**
- **ML & DSP:** `Python` `NumPy` `SciPy` `scikit-learn` `Matplotlib` `Plotly`
- **Backend:** `FastAPI` `Uvicorn` `Pydantic` `Streamlit` (original lab)
- **Frontend:** `TypeScript` `Next.js 16` `React 19` `Tailwind CSS 4` `Recharts` `openapi-typescript`
- **Testing & Ops:** `unittest` `httpx` `ESLint` `GitHub Actions` `Render`

<a href="https://github.com/EMoon-03/Spectrum-Sense"><img src="https://img.shields.io/badge/View_Repo-1F2937?style=for-the-badge&logo=github&logoColor=white" /></a>

<br>

### 🏙️ NYC Facade Safety Prediction
**Which NYC Building Inspections Come Back "Unsafe"?** &nbsp;
![Team](https://img.shields.io/badge/team-4_people-14B8A6?style=flat-square)
![ROC AUC](https://img.shields.io/badge/ROC_AUC-0.824-14B8A6?style=flat-square)

*CS 513 team project at Stevens. Predicts Unsafe facade ratings from 53,501 NYC inspection filings across 15,795 buildings, joining Department of Buildings filings with PLUTO building data and each building's earlier violations.*

**My part (1 of 4):** XGBoost, neural network, perceptron, AdaBoost, SHAP, and the cross-team model comparison.

**Highlights**

- 🏆 **Best model of the team's 11:** XGBoost reached **0.824 ROC AUC** on unseen buildings (Random Forest 0.816, neural network 0.779)
- 🎯 **Useful as an inspection queue:** of the 10% of filings it ranks riskiest, **85.5% were rated Unsafe**
- 🧱 **No leakage between buildings:** train/test split and 5-fold cross-validation are grouped by building
- 🔍 **Exact SHAP on all 10,706 test filings:** prior inspection ratings matter most, and XGBoost leans on violation history nearly twice as much as the neural network (17% vs 9%)
- 📈 Adding PLUTO building data lifts every model; for XGBoost from 0.759 to 0.817

**Stack**
- **ML:** `Python` `XGBoost` `scikit-learn` `SHAP` `imbalanced-learn`
- **Data:** `pandas` `NumPy` `NYC Open Data` `PLUTO`
- **Analysis:** `Jupyter` `Matplotlib` `unittest`

<a href="https://github.com/EMoon-03/CS513_Final_Project"><img src="https://img.shields.io/badge/View_Repo-1F2937?style=for-the-badge&logo=github&logoColor=white" /></a>

<br>

### ✈️ One Trip
**Travel Itinerary, Budget & Reminders App** &nbsp;
![Status](https://img.shields.io/badge/status-active-14B8A6?style=flat-square)
![Tests](https://img.shields.io/badge/tests-21-14B8A6?style=flat-square)

*Plan the days, track the budget, never miss a departure. One trip is the hub for its stops, expenses, and reminders.*

**Highlights**

- 🧭 **Linked data model:** an expense can belong to a specific stop (the $52 dinner), and a reminder can be pinned to one ("leave 2h before the flight")
- 🔐 **Multi-user JWT auth** with bcrypt-hashed passwords; every trip is scoped to its owner
- 🗺️ **Swappable geocoding:** Google Places or free OpenStreetMap/Nominatim behind one interface, with the API key kept server-side
- 📊 **Budget dashboard** with per-trip spending charts
- ⚡ Axios interceptors (auth headers, 401 handling) + **TanStack Query** caching
- 🕒 Next up: a scheduled **background worker** for reminders with correct time zones

**Stack**
- **Backend:** `Python` `FastAPI` `SQLModel` `Pydantic` `Uvicorn` `MySQL 8` `SQLite` `PyJWT` `bcrypt` `httpx`
- **Frontend:** `TypeScript` `React 19` `Vite` `React Router` `Axios` `TanStack Query` `Recharts`
- **Maps:** `Google Maps / Places API` `Leaflet` `OpenStreetMap` `Nominatim`
- **Testing & Ops:** `pytest` `Docker Compose`

<a href="https://github.com/EMoon-03/One-Trip"><img src="https://img.shields.io/badge/View_Repo-1F2937?style=for-the-badge&logo=github&logoColor=white" /></a>

<br>

### 📋 Job Tracker
**Job Applications on a Kanban Board, Fed by Your Inbox** &nbsp;
![Status](https://img.shields.io/badge/status-active-14B8A6?style=flat-square)
![Tests](https://img.shields.io/badge/tests-41-14B8A6?style=flat-square)

*Replaced my Excel sheet. Runs quietly in the background on Linux or Windows and picks up recruiting emails from Gmail.*

**Highlights**

- ⚙️ **One-command install:** `jobtracker install` sets it up as a **systemd user service** on Linux or a **sign-in program** on Windows, with an app-launcher / Start-menu entry
- 📬 **Gmail sync over IMAP:** a rule-based classifier spots confirmations, assessment invites, interview requests, and rejections; stage changes wait for approval
- 🗃️ **Plain SQL underneath:** PostgreSQL with SQL migrations and a reporting view you can query from `psql`
- ✅ **41 pytest tests** run against a real PostgreSQL database
- 🌐 [Live demo](https://job-tracker-demo.onrender.com) on Render with invented sample data

**Stack**
- **Backend:** `Python` `FastAPI` `PostgreSQL` `psycopg 3` `IMAP`
- **Frontend:** `JavaScript` `HTML` `CSS`
- **Ops:** `systemd` `uv` `Windows` `Render` `pytest`

<a href="https://github.com/EMoon-03/Job-Tracker"><img src="https://img.shields.io/badge/View_Repo-1F2937?style=for-the-badge&logo=github&logoColor=white" /></a>

---

## 🧩 More Engineering Work

<table>
<tr>
<td width="50%" valign="top">

### 🧞 DevGenie
**AI Developer Assistant for the Terminal**

One CLI over **Ollama (local), OpenAI, and Anthropic**, switchable with one setting. **8 commands:** commit messages, code review, changelogs, docstrings, shell commands, test generation, standups, and error triage.

- Provider plugin system + TOML config
- **29 tests**

`Python` `Click` `Requests` `TOML` `Git` `Ollama` `OpenAI API` `Anthropic API` `pytest`

<a href="https://github.com/EMoon-03/devgenie"><img src="https://img.shields.io/badge/View_Repo-1F2937?style=flat-square&logo=github&logoColor=white" /></a>

</td>
<td width="50%" valign="top">

### 🔢 Face & Digit Classification
**Classifiers From Scratch vs. a Framework**

Compared a **perceptron** and a **three-layer neural network built from scratch** against a **PyTorch** network, on handwritten digits (0–9) and face / not-face images.

- Accuracy and training-time plots per model
- Saved models for a demo script

`Python` `NumPy` `PyTorch` `Matplotlib`

<a href="https://github.com/EMoon-03/Face-and-Digit-Classification"><img src="https://img.shields.io/badge/View_Repo-1F2937?style=flat-square&logo=github&logoColor=white" /></a>

</td>
</tr>
</table>

---

## 🏫 Experience

**🛡️ Cybersecurity Coach** · CyberPatriot Competition, High School Division &nbsp; <sub>Jun 2026 – Present</sub>
- Coach high school students to find and fix security weaknesses on Windows 11, Windows Server 2022, and Linux (Ubuntu, Mint, Debian) systems.
- Design practice questions and training materials on operating system security and Cisco Packet Tracer networking.

**🧑‍🏫 Student Tutor** · Rutgers University CS Help Center &nbsp; <sub>Sept 2024 – Feb 2025</sub>
- Helped students debug and understand assignments across introductory and core CS courses.
- Explained programming concepts one-on-one, adapting to each student's level.
- Troubleshot the Help Center's lab computers, resolving hardware and software issues.

**🐍 Python Instructor & ACSL Coach**
- Teach Python to students preparing for certification exams.
- Coach students for **ACSL** (American Computer Science League) competitions.

---

## 🛠️ Technical Toolkit

**🧠 Machine Learning & Data**<br>
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" />
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
<img src="https://img.shields.io/badge/XGBoost-1F6FB2?style=flat-square" />
<img src="https://img.shields.io/badge/SHAP-1F2937?style=flat-square" />
<img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" />
<img src="https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white" />
<img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square" />
<img src="https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white" />
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" />

**🤖 AI & LLM APIs**<br>
<img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" />
<img src="https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white" />
<img src="https://img.shields.io/badge/Anthropic_API-191919?style=flat-square&logo=anthropic&logoColor=white" />
<img src="https://img.shields.io/badge/Google_Maps_API-4285F4?style=flat-square&logo=googlemaps&logoColor=white" />

**🖥️ Systems, Networking & Security**<br>
<img src="https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white" />
<img src="https://img.shields.io/badge/Windows_Server-0078D6?style=flat-square&logo=windows&logoColor=white" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" />
<img src="https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white" />
<img src="https://img.shields.io/badge/Debian-A81D33?style=flat-square&logo=debian&logoColor=white" />
<img src="https://img.shields.io/badge/Linux_Mint-87CF3E?style=flat-square&logo=linuxmint&logoColor=white" />
<img src="https://img.shields.io/badge/Arch_Linux-1793D1?style=flat-square&logo=archlinux&logoColor=white" />
<img src="https://img.shields.io/badge/systemd-1F2937?style=flat-square" />
<img src="https://img.shields.io/badge/Cisco_Packet_Tracer-1BA0D7?style=flat-square&logo=cisco&logoColor=white" />
<img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" />

**💻 Languages**<br>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white" />

**⚙️ Backend & Databases**<br>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/SQLModel-7E56C2?style=flat-square" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
<img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" />
<img src="https://img.shields.io/badge/JWT_Auth-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" />
<img src="https://img.shields.io/badge/Click_CLI-1F2937?style=flat-square" />
<img src="https://img.shields.io/badge/REST_APIs-0F766E?style=flat-square" />

**🎨 Frontend**<br>
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" />
<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" />
<img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" />
<img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" />
<img src="https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white" />
<img src="https://img.shields.io/badge/Axios-5A29E4?style=flat-square&logo=axios&logoColor=white" />
<img src="https://img.shields.io/badge/Recharts-22B5BF?style=flat-square" />
<img src="https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white" />

**☁️ Cloud & DevOps**<br>
<img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" />
<img src="https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" />
<img src="https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black" />
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" />

**🧪 Testing & Code Quality**<br>
<img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" />
<img src="https://img.shields.io/badge/unittest-3776AB?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/ESLint-4B32C3?style=flat-square&logo=eslint&logoColor=white" />
<img src="https://img.shields.io/badge/CI%2FCD-0F766E?style=flat-square" />

---

<div align="center">

### 🤝 Let's Connect

Hiring for ML, data, software, or IT? I'd love to hear about it. I'm also always up for talking about ML in production, Python tooling, LLM apps, Linux and Windows systems, or whatever bug you're stuck on.

<a href="https://www.linkedin.com/in/sungjune-moon-972007237"><img src="https://img.shields.io/badge/LinkedIn-Connect-0F766E?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="mailto:sungjune.moon@gmail.com"><img src="https://img.shields.io/badge/Email-Reach_Out-0F766E?style=for-the-badge&logo=gmail&logoColor=white" /></a>

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:14B8A6,100:0F766E&height=110&section=footer" width="100%" />
