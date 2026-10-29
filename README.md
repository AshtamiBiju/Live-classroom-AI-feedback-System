
<div align="center">

# 🤖 PRO-BOT

### Live Classroom AI Feedback System

**Turning classroom expressions into actionable learning insights.**

An AI-powered computer vision application that analyzes facial expressions during classroom sessions and visualizes estimated engagement patterns through a real-time feedback dashboard.

<br/>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![Computer Vision](https://img.shields.io/badge/Computer_Vision-AI-7C3AED?style=for-the-badge)
![Status](https://img.shields.io/badge/Project-Academic-0F766E?style=for-the-badge)

<br/>

**Observe. Analyze. Understand. Improve.**

</div>

---

## ✨ Overview

Traditional classrooms often rely on verbal feedback and manual observation to understand whether students are following a lesson. But confusion can go unspoken, attention can drift, and monitoring an entire classroom is difficult.

**PRO-BOT** explores how artificial intelligence and computer vision can help bridge that feedback gap.

The system processes classroom video, detects faces, analyzes facial expressions, and maps recognized emotions into classroom-oriented engagement categories. The results are presented through a web-based dashboard, giving educators a visual overview of estimated classroom engagement.

Instead of waiting until the end of a lecture to discover that a topic was difficult, teachers can use these signals as an additional reference when adapting their teaching approach.

> 💡 **The idea:** Make classroom feedback more visible, interactive, and data-informed using AI.

## 🎯 Key Features

| Feature | Description |
|---|---|
| 🎥 Live Video Analysis | Capture classroom video through a connected webcam. |
| 👤 Face Detection | Detect faces in video frames using computer vision and the MTCNN-based emotion detection pipeline. |
| 🧠 Emotion Recognition | Analyze facial expressions using a FER-based emotion recognition model. |
| 📊 Engagement Visualization | Display classroom-level emotion and engagement summaries through charts and statistics. |
| 🔄 Real-Time Feedback | Stream processed video and retrieve current detection results through the Flask backend. |
| 📝 Session Summary | Generate a visual summary of the emotion categories accumulated during a session. |
| 🌐 Web-Based Interface | Interact with the system through a browser-based classroom interface. |

## 🖥️ See PRO-BOT in Action

<div align="center">

<!-- Replace these placeholders with screenshots committed to your repository. -->

<!--
<img src="assets/home.png" width="85%" alt="PRO-BOT home screen"/>
-->

**01 · Classroom Interface**

The entry point for starting a classroom feedback session.

<br/>

<!--
<img src="assets/live-dashboard.png" width="85%" alt="Live classroom analysis dashboard"/>
-->

**02 · Live Feedback Dashboard**

Visualize detected faces, predicted engagement categories, and classroom-level statistics.

<br/>

<!--
<img src="assets/session-summary.png" width="85%" alt="PRO-BOT session summary"/>
-->

**03 · Session Summary**

Review the aggregated emotion distribution after a session.

</div>

> 📸 **Add your actual screenshots:** Create an `assets/` directory and place your screenshots there. Uncomment the corresponding image tags above after adding the files. GitHub will then render them directly in this section.

---

## ⚙️ How It Works

PRO-BOT follows a modular video-processing pipeline, connecting camera input to AI inference and dashboard visualization.

```mermaid
flowchart TD
    A["🎥 Webcam / Video Input"] --> B["Frame Capture<br/>OpenCV"]
    B --> C["Face Detection &<br/>Region Extraction"]
    C --> D["Emotion Recognition<br/>FER Model"]
    D --> E["Classroom Category Mapping"]
    E --> F["Engagement Statistics"]
    F --> G["Flask Backend"]
    G --> H["📊 Web Dashboard"]
    H --> I["Session Summary"]
    
    style A fill:#172554,color:#ffffff,stroke:#3b82f6
    style D fill:#312e81,color:#ffffff,stroke:#8b5cf6
    style H fill:#064e3b,color:#ffffff,stroke:#10b981
```

### 🔍 Pipeline Breakdown

**01 — Video Capture**

OpenCV captures frames from the connected webcam. These frames provide the visual input for subsequent processing.

**02 — Face Detection**

The emotion detection pipeline uses MTCNN through the FER integration to locate faces and extract facial regions for analysis.

**03 — Emotion Recognition**

The FER model estimates facial emotion probabilities. The emotion with the highest score is selected as the predicted emotion for the detected face.

**04 — Classroom Category Mapping**

The predicted emotion is mapped to a classroom-oriented category to make the results easier to interpret in the context of a lecture.

**05 — Dashboard Visualization**

The Flask backend serves the processed video stream and detection data. The frontend presents visual feedback, engagement statistics, and a session summary.

---

## 🧠 Emotion Mapping

The implementation maps recognized facial emotions into a smaller set of classroom-oriented categories.

| Recognized Emotion | PRO-BOT Category |
|---|---|
| Happy | Engaged |
| Surprise | Engaged |
| Neutral | Confused |
| Sad | Bored/Frustrated |
| Angry | Bored/Frustrated |
| Fear | Bored/Frustrated |
| Disgust | Bored/Frustrated |

**Important:** These labels are heuristic mappings implemented by the application, not verified measurements of a student's actual mental state. A neutral expression does not necessarily mean confusion, and a happy expression does not necessarily mean engagement.

---

## 🛠️ Technology Stack

<div align="center">

| Technology | Role |
|---|---|
| **Python** | Core application logic and integration |
| **Flask** | Web server, routes, and backend communication |
| **OpenCV** | Video capture, image processing, and frame streaming |
| **FER** | Facial emotion recognition |
| **MTCNN** | Face detection within the emotion recognition pipeline |
| **NumPy** | Numerical operations and face-feature comparison |
| **HTML & CSS** | Web interface and dashboard layout |
| **JavaScript** | Browser-side interactions, where implemented |
| **Matplotlib** | Visualization support in the project design |

</div>

---

## 🏗️ Project Architecture

The application is organized around the following logical components:

```text
PRO-BOT/
│
├── app.py                  # Flask application and video streaming
├── emotion_model.py        # Face detection and emotion processing
│
├── templates/
│   ├── Pro-BotV5.2.html    # Main classroom interface
│   └── summary.html        # Session summary page
│
├── assets/                 # Screenshots and project visuals
│
├── requirements.txt        # Python dependencies
└── README.md               # Project documentation
```

**Note:** This is a suggested repository layout based on the project report and sample code. Adjust the paths and filenames to match the actual contents of your GitHub repository. Do not create empty folders just to make the tree look impressive. We have enough imaginary infrastructure already.

### Backend Responsibilities

- Manage the Flask application and its routes.
- Start and stop classroom feedback sessions.
- Capture and process webcam frames.
- Maintain the latest detection results.
- Stream processed frames to the browser.
- Serve detection data and session summaries.

### Important Application Routes

| Route | Purpose |
|---|---|
| `/` | Render the main interface |
| `/video_feed` | Stream processed video frames |
| `/data` | Return the latest face-detection results as JSON |
| `/start_session` | Initialize and start a feedback session |
| `/stop_session` | Stop the active session and redirect to its summary |
| `/summary` | Render the session summary |

These routes are based on the sample Flask implementation documented in the project report.

---

## 🚀 Getting Started

Follow these steps to run PRO-BOT locally.

### Prerequisites

Make sure you have:

- Python installed.
- Git installed.
- A webcam connected to your computer.
- A working internet connection for installing dependencies.
- A browser to access the dashboard.

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd <YOUR_REPOSITORY_FOLDER>
```

Replace the placeholders with your actual GitHub repository URL and folder name.

### 2. Create a Virtual Environment

**Windows**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**Linux / macOS**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

If your repository includes a `requirements.txt` file:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If it does not, install the dependencies documented by the actual implementation:

```bash
pip install Flask opencv-python numpy mtcnn fer
```

Depending on the FER and MTCNN versions, additional dependencies such as TensorFlow may be required. Use compatible versions for your Python environment.

> ⚠️ **Dependency note:** The command above is a starting point, not a guaranteed reproducible environment. The report's sample code uses FER, MTCNN, OpenCV, NumPy, and Flask. Pin and test compatible package versions before treating the installation as production-ready.

### 4. Run the Application

From the directory containing `app.py`, run:

```bash
python app.py
```

Open the local address shown in the Flask terminal output, typically:

```text
http://127.0.0.1:5000
```

Allow camera access if the browser or operating system requests it.

### 5. Start a Feedback Session

1. Open the PRO-BOT home page.
2. Start a classroom feedback session.
3. Allow the application to access the webcam.
4. Observe the live video feed and detected emotion categories.
5. Stop the session to view the summary.

**Troubleshooting tip:** If the webcam does not open, close other applications that may be using it and verify that the camera is available to Python.

---

## 🔐 Privacy & Responsible AI

Classroom analytics involve sensitive visual information. Privacy and responsible interpretation must be part of the design, not a footnote added after the demo.

PRO-BOT is designed around local video processing and does not require a cloud-based inference service in the documented implementation.

However, **local processing alone does not guarantee privacy**. Camera access, browser permissions, network exposure, application logs, and data retention must also be considered.

Before using the system in an actual classroom:

- Obtain informed consent from students and follow institutional policies.
- Avoid recording or retaining identifiable video unless explicitly necessary and authorized.
- Restrict access to the application and its endpoints.
- Do not use predicted emotions to grade students, discipline them, or make high-stakes decisions.
- Treat model predictions as uncertain signals rather than facts about attention, understanding, or mental state.
- Evaluate performance across different lighting conditions, camera angles, skin tones, and other relevant variations.

The system is an academic prototype for exploring AI-assisted classroom feedback, not a validated psychological assessment tool.

---

## 🚧 Limitations

Like any computer vision prototype, PRO-BOT has practical constraints.

- **Expression ambiguity:** Facial expressions do not reliably reveal what a person is thinking or feeling.
- **Environmental sensitivity:** Lighting, occlusion, camera placement, and face orientation can affect detection.
- **Model limitations:** Emotion predictions depend on the recognition model and the data used to train it.
- **Category simplification:** Mapping several emotions into a single classroom category can lose important context.
- **Tracking limitations:** Lightweight face matching can confuse identities across frames or similar-looking faces.
- **Performance variability:** Processing speed depends on the computer, camera, and installed model dependencies.
- **Privacy considerations:** Real-world deployment requires appropriate consent, safeguards, and institutional approval.

These limitations make further evaluation and refinement important before any real-world deployment.

---

## 🔮 Future Enhancements

Potential extensions identified for the project include:

- 📈 **Advanced Engagement Analytics:** Analyze trends throughout a lecture rather than relying only on aggregated counts.
- 🏫 **Multi-Classroom Support:** Extend the architecture to support multiple classroom feeds.
- 🗺️ **Engagement Heatmaps:** Visualize aggregate classroom-level patterns.
- 🖥️ **Smart Board Integration:** Display relevant feedback alongside teaching materials.
- 📚 **Learning Platform Integration:** Explore connections with learning management systems.
- 🧪 **Model Evaluation:** Measure classification performance on appropriate, diverse datasets.
- 🔒 **Stronger Privacy Controls:** Add consent workflows, access controls, and explicit data-retention policies.
- 💬 **Teacher-Oriented Insights:** Explore contextual teaching suggestions without treating emotion predictions as ground truth.

---

## 🎓 Project Information

| Detail | Information |
|---|---|
| Project Name | PRO-BOT |
| Full Title | Live Classroom AI Feedback System |
| Project Type | Academic Minor Project |
| Domain | Artificial Intelligence & Computer Vision |
| Primary Language | Python |
| Backend Framework | Flask |
| Core Application | Real-time classroom emotion and engagement visualization |

---


## 👩‍💻 Author

<div align="center">

### Ashtami B.

*Computer Science | Artificial Intelligence | Computer Vision*

Exploring how AI can support more responsive and data-informed learning environments.

</div>


---

## 📄 License

No license has been specified for this repository yet.

If you intend to make the project open source, choose an appropriate license and add a `LICENSE` file. Until then, do not assume that others have permission to redistribute or modify the code.

---

<div align="center">

**PRO-BOT · AI-powered classroom feedback**

*Making classroom signals more visible, one frame at a time.*

⭐ If you find this project interesting, consider starring the repository.

</div>
