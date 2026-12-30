<div align="center">

  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=180&section=header&text=Harshith%20Ganjam&fontSize=44&fontColor=ffffff&fontAlignY=38&desc=CS%20%26%20AI%2FML%20Student%20%40%20VIT-AP%20University%2C%20Amaravati&descSize=16&descAlignY=62" width="100%" alt="Harshith Ganjam header banner" />

  <br>

  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=19&duration=3500&pause=1400&color=7AA2F7&center=true&vCenter=true&width=620&lines=Building+practical+ML+%26+human-centered+tools.;Computer+Vision+%E2%80%A2+Assistive+Tech+%E2%80%A2+Core+CS+%26+DSA.;Always+learning.+Shipping+clean%2C+honest+systems." alt="Typing SVG tagline" />

  <br>

  <a href="https://github.com/harshithganjam-prog?tab=followers">
    <img src="https://img.shields.io/github/followers/harshithganjam-prog?style=for-the-badge&color=3D59A1&labelColor=1A1B26&logo=github&logoColor=white" alt="GitHub Followers" />
  </a>
  &nbsp;
  <a href="https://github.com/harshithganjam-prog/CareGesture">
    <img src="https://img.shields.io/github/stars/harshithganjam-prog/CareGesture?style=for-the-badge&color=6E56CF&labelColor=1A1B26&logo=github&logoColor=white&label=CareGesture" alt="CareGesture Stars" />
  </a>
  &nbsp;
  <img src="https://img.shields.io/badge/Focus-AI%2FML%20%C2%B7%20CV%20%C2%B7%20DSA-3D59A1?style=for-the-badge&labelColor=1A1B26" alt="Focus: AI/ML, CV, DSA" />

</div>

<br>

---

## About Me

I'm **Harshith Ganjam**, a **CS & AI/ML student** at **VIT-AP University, Amaravati**, building practical machine learning and human-centered software.

- 🔭 **Currently building:** [CareGesture](https://github.com/harshithganjam-prog/CareGesture) — a privacy-first assistive communication platform combining hand-gesture recognition and caregiver workflows.
- 🧠 **Exploring:** Applied Machine Learning, Artificial Intelligence, and real-time Computer Vision pipelines.
- ☕ **Practicing:** Data Structures & Algorithms in **Java** and **Python**.
- 🧪 **Engineering mindset:** Clean abstractions, honest evaluation metrics, graceful fallbacks, and solid tests.

---

## Featured Project

### ✋ [CareGesture](https://github.com/harshithganjam-prog/CareGesture)
> **Healthcare Gesture Recognition & Caregiver Assistance Platform**  
> *Assistive communication prototype only — not for emergency use and not clinically validated.*

Patients with limited speech can trigger routine care requests via large touch controls or optional hands-free hand gestures, while caregivers monitor, filter, acknowledge, and audit requests in real time.

| Aspect | Highlights |
|:---|:---|
| **Architecture** | Dual-role **Patient & Caregiver** Streamlit app with Light & Night-Shift CSS theming and local **SQLite (WAL mode)** storage |
| **Verification** | Pure-Python state machine enforcing confidence, stability duration, cooldown, frame freshness, and duplicate suppression |
| **ML Pipeline** | Isolated `.venv-ml` subprocess running **MediaPipe HandLandmarker** + 68-feature extractor + SHA-256-verified **Random Forest** over loopback TCP NDJSON IPC |
| **Reliability** | Simulated **Mock** mode works out of the box with no webcam; Altair evaluation analytics, CSV audit export, and **pytest** coverage |

<details>
<summary><b>View CareGesture system architecture</b></summary>

<br>

```mermaid
flowchart LR
    UI["Streamlit UI\n(Patient & Caregiver)"] --> REC["Recognition Source\n(Mock / RF IPC)"]
    REC --> VER["Verification\nState Machine"]
    VER --> REQ["Request Service\n(Atomic Dedup)"]
    REQ --> DB["SQLite WAL\n(Local Storage)"]
    ML["Isolated ML Worker\n(MediaPipe + Random Forest)"] -. "127.0.0.1 NDJSON" .-> REC
```

</details>

<p>
  <img src="https://img.shields.io/badge/Python-1A1B26?style=flat-square&logo=python&logoColor=3776AB" alt="Python" />
  <img src="https://img.shields.io/badge/Streamlit-1A1B26?style=flat-square&logo=streamlit&logoColor=FF4B4B" alt="Streamlit" />
  <img src="https://img.shields.io/badge/MediaPipe-1A1B26?style=flat-square&logo=mediapipe&logoColor=0097A7" alt="MediaPipe" />
  <img src="https://img.shields.io/badge/scikit--learn-1A1B26?style=flat-square&logo=scikitlearn&logoColor=F7931E" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/OpenCV-1A1B26?style=flat-square&logo=opencv&logoColor=5C3EE8" alt="OpenCV" />
  <img src="https://img.shields.io/badge/SQLite-1A1B26?style=flat-square&logo=sqlite&logoColor=41A2DF" alt="SQLite" />
  <img src="https://img.shields.io/badge/pytest-1A1B26?style=flat-square&logo=pytest&logoColor=0A9EDC" alt="pytest" />
</p>

---

## Tech Stack

| Domain | Technologies |
|:---|:---|
| **Languages** | <img src="https://img.shields.io/badge/Python-1A1B26?style=for-the-badge&logo=python&logoColor=3776AB" alt="Python" /> <img src="https://img.shields.io/badge/Java-1A1B26?style=for-the-badge&logo=openjdk&logoColor=ED8B00" alt="Java" /> |
| **AI / ML & Vision** | <img src="https://img.shields.io/badge/Machine%20Learning-1A1B26?style=for-the-badge" alt="Machine Learning" /> <img src="https://img.shields.io/badge/Artificial%20Intelligence-1A1B26?style=for-the-badge" alt="Artificial Intelligence" /> <img src="https://img.shields.io/badge/PyTorch-1A1B26?style=for-the-badge&logo=pytorch&logoColor=EE4C2C" alt="PyTorch" /> <img src="https://img.shields.io/badge/scikit--learn-1A1B26?style=for-the-badge&logo=scikitlearn&logoColor=F7931E" alt="scikit-learn" /> <img src="https://img.shields.io/badge/MediaPipe-1A1B26?style=for-the-badge&logo=mediapipe&logoColor=0097A7" alt="MediaPipe" /> <img src="https://img.shields.io/badge/OpenCV-1A1B26?style=for-the-badge&logo=opencv&logoColor=5C3EE8" alt="OpenCV" /> <img src="https://img.shields.io/badge/NumPy-1A1B26?style=for-the-badge&logo=numpy&logoColor=4DABCF" alt="NumPy" /> |
| **App, Data & UI** | <img src="https://img.shields.io/badge/Streamlit-1A1B26?style=for-the-badge&logo=streamlit&logoColor=FF4B4B" alt="Streamlit" /> <img src="https://img.shields.io/badge/SQLite-1A1B26?style=for-the-badge&logo=sqlite&logoColor=41A2DF" alt="SQLite" /> <img src="https://img.shields.io/badge/Pandas-1A1B26?style=for-the-badge&logo=pandas&logoColor=9ECE6A" alt="Pandas" /> <img src="https://img.shields.io/badge/Altair-1A1B26?style=for-the-badge" alt="Altair" /> <img src="https://img.shields.io/badge/HTML5-1A1B26?style=for-the-badge&logo=html5&logoColor=E34F26" alt="HTML5" /> <img src="https://img.shields.io/badge/CSS3-1A1B26?style=for-the-badge&logo=css&logoColor=38BDF8" alt="CSS3" /> |
| **CS, Testing & Tools** | <img src="https://img.shields.io/badge/DSA-1A1B26?style=for-the-badge" alt="DSA" /> <img src="https://img.shields.io/badge/pytest-1A1B26?style=for-the-badge&logo=pytest&logoColor=0A9EDC" alt="pytest" /> <img src="https://img.shields.io/badge/Git-1A1B26?style=for-the-badge&logo=git&logoColor=F05032" alt="Git" /> <img src="https://img.shields.io/badge/GitHub-1A1B26?style=for-the-badge&logo=github&logoColor=FFFFFF" alt="GitHub" /> |

---

## Currently Focusing On

| | Focus Area |
|:---|:---|
| ✋ | Iterating on **CareGesture** — gesture reliability, evaluation, and accessible UX |
| 🤖 | Strengthening foundations in **Machine Learning**, **AI**, and **Computer Vision** |
| ☕ | Sharpening **Data Structures & Algorithms** across **Java** and **Python** |
| 📦 | Shipping well-documented public projects and building a consistent commit habit |

---

## GitHub Activity

<div align="center">

  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=harshithganjam-prog&theme=tokyonight" height="165" alt="GitHub Stats" />
  &nbsp;&nbsp;
  <img src="https://streak-stats.demolab.com?user=harshithganjam-prog&theme=tokyonight&hide_border=true" height="165" alt="GitHub Streak" />

  <br><br>

  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=harshithganjam-prog&theme=tokyonight" width="90%" alt="GitHub Profile Details and Contribution Chart" />

</div>

---

## Connect

<div align="center">

  <a href="https://www.linkedin.com/in/harshith-ganjam-16a9273a1">
    <img src="https://custom-icon-badges.demolab.com/badge/LinkedIn-1A1B26?style=for-the-badge&logo=linkedin&logoColor=0A66C2" alt="LinkedIn" />
  </a>
  &nbsp;
  <a href="mailto:harshithganjam@gmail.com">
    <img src="https://img.shields.io/badge/Email-1A1B26?style=for-the-badge&logo=gmail&logoColor=EA4335" alt="Email" />
  </a>
  &nbsp;
  <a href="https://github.com/harshithganjam-prog">
    <img src="https://img.shields.io/badge/GitHub-1A1B26?style=for-the-badge&logo=github&logoColor=FFFFFF" alt="GitHub" />
  </a>

  <br><br>

  <samp>
    🎓 VIT-AP University, Amaravati
    &nbsp;•&nbsp;
    <a href="mailto:harshithganjam@gmail.com">harshithganjam@gmail.com</a>
  </samp>

</div>

---

<div align="center">

  <br>

  > *"Build thoughtfully. Keep it honest. Ship steadily."*

  <br>

  <samp>
    Last Updated: December 2026
  </samp>

  <br><br>

  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=120&section=footer" width="100%" alt="footer banner" />

</div>
