# 🔐 Face Access Control System

**A Python-powered facial recognition-based access control system with a real-time web interface.**

Face Access Control is a local web application that uses facial recognition to identify enrolled users and simulate an access control experience. It features webcam-based face detection, user enrollment, access verification, live feedback, and event logging.

> 🎓 Developed as a demonstration project at **Brainware University**.

---

## ✨ Features

- **Facial Recognition:** Identify enrolled individuals through a webcam.
- **User Enrollment:** Register users by capturing five facial photographs.
- **Real-Time Access Verification:** Display Access Granted or Access Denied results.
- **Interactive Dashboard:** Modern web interface with Users, Access, and Log tabs.
- **Visual Access Feedback:** Translucent green success screen with a tick and red denial screen with a cross.
- **Student Portal Simulation:** Automatically displays a demo Brainware University Student Portal after successful authentication.
- **Access History:** Record granted and denied events in `access_log.csv`.
- **Log Management:** Delete individual entries, select multiple records, or clear the complete log.
- **Local Execution:** Runs on your computer through a local web server.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.12 | Backend development |
| DeepFace | Facial recognition |
| OpenCV | Image and camera processing |
| HTML, CSS, JavaScript | Frontend interface |
| CSV | Access event logging |
| Flask / Local Web Server | Web application backend |

---

## 📁 Project Structure

```text
face-access/
│
├── known/
│   └── <person_name>/
│       └── *.jpg
│
├── test_data/
│   └── Testing images only
│
├── static/
│   ├── index.html
│   ├── style.css
│   └── app.js
│
├── app.py
├── engine.py
├── requirements.txt
├── README.md
└── start_access.bat
```

**Folder description:**

- `known/` – Stores enrolled users' facial photographs.
- `test_data/` – Contains external datasets for testing.
- `static/` – Contains the frontend interface.
- `app.py` – Runs the web application and server.
- `engine.py` – Handles facial recognition and matching.
- `requirements.txt` – Contains pinned Python dependency ranges.
- `start_access.bat` – Automates environment setup and application startup.

---

## 🚀 Getting Started

### 1. Prerequisites

- Windows computer
- Python 3.12
- Webcam
- Internet connection (required during initial setup)
- Git (optional, for cloning the repository)

### 2. Clone the Repository

```bash
git clone https://github.com/bwubca23667-sketch/face-access.git
```

Navigate into the project directory:

```bash
cd face-access
```

### 3. Launch the Application

Double-click:

```text
start_access.bat
```

Alternatively, run it from the VS Code terminal:

```powershell
.\start_access.bat
```

**First-time setup automatically:**

1. Creates a Python virtual environment (`.venv`).
2. Installs the required dependencies.
3. Downloads the facial recognition model.
4. Starts the local web server.
5. Opens the application in your default browser.

The first launch may take several minutes. Subsequent launches should be much faster.

### 4. Open the Application

Once the console displays `READY`, open:

**http://localhost:8765**

Keep the console window open while using the application. Close it to stop the server.

---

## 📸 How to Use

### Step 1 – Register a User

1. Open the **Users** tab.
2. Enter the person's name.
3. Click **Capture 5 photos**.
4. The captured photographs are saved in the `known/` directory.

You can also manually add photographs to the appropriate folder and click **Rescan known/ folder**.

### Step 2 – Verify Identity

1. Navigate to the **Access** tab.
2. Look directly at the webcam.
3. The system compares your face with enrolled users.

### Step 3 – View Access Results

**Successful recognition:**

- Displays ACCESS GRANTED.
- Shows the enrolled user's name.
- Displays a translucent green screen with a tick.
- Opens a simulated **BRAINWARE UNIVERSITY – Student Portal**.

**Unsuccessful recognition:**

- Displays ACCESS DENIED.
- Shows a translucent red screen with a cross.

Use **Sign out** to return to the camera and test again.

### Step 4 – Monitor Access Logs

Open the **Log** tab to view recorded access events.

Available management options:

- Delete selected records.
- Remove an individual entry.
- Clear all records.

The application also maintains an `access_log.csv` file.

---

## ⚙️ Configuration (Optional)

The application supports environment variables for recognition tuning.

| Variable | Default | Description |
|---|---|---|
| `FACE_THRESHOLD` | `0.50` | Cosine distance threshold. Lower values make matching stricter. |
| `FACE_DETECTOR` | `opencv` | Face detection backend. |
| `FACE_MIN_PX` | `80` | Minimum face width in pixels. |
| `FACE_PORT` | `8765` | Local web server port. |

**Detector options:** The default detector is `opencv`. You can experiment with `yunet` for alternative face detection.

---

## ⚠️ Important Security Considerations

This project is designed for educational and demonstration purposes.

- Do not place LFW, CelebA, or FaceScrub datasets inside `known/`. Doing so may cause strangers to be treated as enrolled users.
- Keep enrolled facial photographs private.
- Use clear, front-facing, well-lit photographs.
- Test false acceptance and false rejection rates in your own environment.
- Do not connect a physical door-lock relay before extensive security testing.
- Webcam-based facial recognition can be fooled by photographs or videos. This application does not provide reliable liveness detection or enterprise-grade access security.

**This is a demonstration system, not a production-ready security solution.**

---

## 🔧 Troubleshooting

| Problem | Possible Solution |
|---|---|
| Python not found | Install Python 3.12 and enable Add Python to PATH. |
| Application stuck on Getting ready | Check your internet connection. The first launch downloads a model of approximately 40 MB. |
| DLL load failed | Install the Microsoft Visual C++ Redistributable (x64). |
| Nobody is enrolled yet | Register a user through the Users tab. |
| Camera is blocked | Allow camera access in your browser and close other camera applications. |
| Move closer | Ensure your face is at least approximately 80 pixels wide. |
| Always Looking for a face | Face the camera directly with adequate lighting in front of you. |

**Microsoft Visual C++ Redistributable:**

https://aka.ms/vs/17/release/vc_redist.x64.exe

### Clean Installation

If the application encounters dependency-related problems, delete the `.venv` directory and run `start_access.bat` again.

For unresolved issues, check the console output and review the final error messages.

---

## 🎯 Project Objective

The objective of this project is to demonstrate how facial recognition technology can be integrated into a local web-based access control system.

It explores computer vision, biometric identification, backend development, frontend interaction, and access event management through a single application.

---

## 👨‍💻 Developer

**Aditya Mondal**

BCA – Brainware University

GitHub: https://github.com/bwubca23667-sketch

---

⭐ If you find this project interesting, consider giving the repository a star!

**Built for learning, experimentation, and exploring the possibilities of computer vision.**
