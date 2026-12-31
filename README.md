# EyeComm: Webcam Eye-Gaze Communication System

EyeComm is a Final Year Project (FYP) prototype that lets a person communicate with their eyes and an ordinary webcam. The user looks left or right to move across a message board and closes both eyes deliberately to select a message, which is then spoken aloud. A separate caregiver dashboard shows messages and emergency alerts.

## Contents

1. [Overview](#1-overview)
2. [Architecture and tech stack](#2-architecture-and-tech-stack)
3. [Prerequisites](#3-prerequisites)
4. [Installation and setup](#4-installation-and-setup)
5. [Configuration](#5-configuration)
6. [Running the project](#6-running-the-project)
7. [Key modules reference](#7-key-modules-reference)
8. [Testing and troubleshooting](#8-testing-and-troubleshooting)
9. [Status, roadmap and acknowledgments](#9-status-roadmap-and-acknowledgments)

## 1. Overview

**Problem:** people who cannot easily speak or use their hands need another way to express needs and call for help.

**Target users:** patients, with a focus on people with ALS (the gaze model is trained on ALS participant data), and their caregivers.

**Key features**

| Feature | What it does |
|---|---|
| Personal calibration | Records the user's center, left and right gaze and normal eye opening |
| Gaze navigation | Classifies gaze as `LEFT`, `CENTER` or `RIGHT`; holding a side gaze moves the highlight |
| Blink selection | Selects when both eyes close for 0.40 to 1.60 seconds, then reopen |
| Auto-Scan | Moves the highlight every 1.35 seconds, so the user only needs to blink |
| Multi-page board | Four default pages: Basic Needs, Feelings, Health and Emergency |
| Text-to-speech | Speaks selected messages and caregiver responses |
| Emergency confirmation | Needs a second blink within 8 seconds before an alert is sent |
| Caregiver dashboard | Emergency alarm, acknowledge/resolve, message history and board editor |
| Research tools | Labelled data logging, Random Forest training and evaluation |

## 2. Architecture and tech stack

EyeComm is a desktop application. It has no web frontend, HTTP API or server. Two Python processes run on the same computer and share local files.

```text
Webcam
  |
  v
patient_app.py  (OpenCV window)
  |-- gaze_tracker.py      MediaPipe landmarks, calibration, eye metrics
  |-- blink_detector.py    deliberate blink detection
  |-- gaze_logger.py       Random Forest prediction, research CSV logging
  |-- speech_service.py    text-to-speech
  |
  |-- data/eyecomm_caregiver.db   (messages, alerts, caregiver responses)
  |-- communication_words.json    (board pages)
  |
caregiver_dashboard.py  (Tkinter window)
```

| Layer | Technology |
|---|---|
| Patient interface | OpenCV |
| Caregiver interface | Tkinter |
| Face and iris tracking | MediaPipe Face Mesh |
| Gaze classification | scikit-learn Random Forest, or a calibrated rule-based filter |
| Data handling | NumPy, pandas, joblib |
| Database | SQLite (local file) |
| Speech | pyttsx3 (SAPI5 on Windows) |
| Charts | Matplotlib, seaborn |
| Third-party web APIs | None |

**Folder structure**

```text
.
├── launch_eyecomm.py            # Starts both applications
├── launch_caregiver.py          # Starts only the dashboard
├── patient_app.py               # Patient application
├── caregiver_dashboard.py       # Caregiver dashboard and board editor
├── caregiver_store.py           # SQLite event store
├── board_config.py              # Board loading, validation and defaults
├── communication_words.json     # Board pages and phrases
├── gaze_tracker.py              # Tracking, calibration, gaze filter
├── blink_detector.py            # Blink detection
├── gaze_logger.py               # Research logging and model inference
├── speech_service.py            # Speech queue
├── train_als_model.py           # Model training and evaluation
├── generate_thesis_charts.py    # Chart generation (see Known issues)
├── logs/ml_evaluation_summary_v2.txt
├── models/als_gaze_rf.joblib    # Trained model
└── thesis_figures/              # Exported PNG and PDF figures
```

**Files created while running** (ignored by Git)

| Path | Contents |
|---|---|
| `calibration_profile.json` | Saved calibration |
| `data/eyecomm_caregiver.db` | Messages, alerts and their status |
| `logs/als_core_dataset_v2.csv` | Research data for the `ALS_PATIENT` cohort |
| `logs/students_generality_eval_v2.csv` | Research data for the `HEALTHY_STUDENT` cohort |

## 3. Prerequisites

| Requirement | Notes |
|---|---|
| Python 3.11 or 3.12 (64-bit) | See the MediaPipe note below |
| Git | To clone the repository |
| Webcam | Camera 0 is tried first, then camera 1; 1280 × 720 is requested |
| Tkinter | Needed by the dashboard; normally included with Python on Windows |
| Text-to-speech voice | At least one must be installed on the system |
| Speakers | For speech and the emergency alarm |

**Operating system:** Windows is the main target. The code has Windows-specific handling for the camera, speech and alarm sound, with fallbacks for other systems.

> **MediaPipe version matters.** The code uses `mediapipe.python.solutions`, which is missing from MediaPipe 1.5.0, the version a plain `pip install mediapipe` was installing in December 2026. Use the pinned version below.

> TODO: add minimum computer and webcam specifications, and confirm behaviour on macOS and Linux.

## 4. Installation and setup

**1. Clone the repository**

```bash
git clone https://github.com/ImranZahidi/EyeCoordination_FYP.git
cd EyeCoordination_FYP
```

**2. Create and activate a virtual environment**

Windows (PowerShell):

```powershell
py -3.12 -m venv venv
.\venv\Scripts\Activate.ps1
```

macOS or Linux:

```bash
python3.12 -m venv venv
source venv/bin/activate
```

**3. Install the dependencies**

The repository has no `requirements.txt`, so install the packages directly:

```bash
python -m pip install "mediapipe==0.10.21" "scikit-learn==1.9.1" pandas joblib pyttsx3 matplotlib seaborn
```

MediaPipe installs compatible versions of OpenCV and NumPy, so don't install `opencv-python` separately. scikit-learn is pinned to the version that saved the included model.

**4. Check the main imports**

```bash
python -c "from mediapipe.python.solutions import face_mesh; import cv2, sklearn, tkinter; print('Setup OK')"
```

> TODO: add a `requirements.txt` with the exact versions used by the team.

## 5. Configuration

### Environment variables

All are optional and are read by `patient_app.py`. They label research data; normal use doesn't need them.

| Variable | Default | Purpose |
|---|---|---|
| `EYECOMM_PARTICIPANT_ID` | `UIA-S01` | Pseudonymous participant code |
| `EYECOMM_COHORT` | `HEALTHY_STUDENT` | Must be `ALS_PATIENT` or `HEALTHY_STUDENT`; selects the CSV file |
| `EYECOMM_GLASSES` | `none` | Free-text glasses label |
| `EYECOMM_LIGHTING` | `bright` | Free-text lighting label |

Set them in the same terminal before launching. The values below are placeholders.

Windows (PowerShell):

```powershell
$env:EYECOMM_PARTICIPANT_ID = "TEST-01"
$env:EYECOMM_COHORT = "HEALTHY_STUDENT"
$env:EYECOMM_GLASSES = "none"
$env:EYECOMM_LIGHTING = "bright"
python launch_eyecomm.py
```

macOS or Linux:

```bash
export EYECOMM_PARTICIPANT_ID="TEST-01"
export EYECOMM_COHORT="HEALTHY_STUDENT"
python launch_eyecomm.py
```

Use codes, never real names. The project needs no API keys, passwords or `.env` file.

### Communication board

Edit pages in the dashboard's **Communication Board Editor** tab, or in `communication_words.json`:

```json
{
  "label": "WATER",
  "spoken_phrase": "Please bring me a glass of water",
  "category": "Needs",
  "action": "speak"
}
```

- Each page holds 1 to 6 buttons, and labels must be unique within a page.
- Labels can have up to 18 characters and page titles up to 32.
- `action` must be `speak` or `clear`.
- A button labelled `HELP`, or with the category `Emergency`, is treated as an emergency.
- The patient app reloads saved changes while it is running.

## 6. Running the project

There are no URLs or ports, because everything runs locally in desktop windows.

| Task | Command |
|---|---|
| Start both applications | `python launch_eyecomm.py` |
| Patient application only | `python patient_app.py` |
| Caregiver dashboard only | `python launch_caregiver.py` |
| Calibrate only (press C, L, R in turn) | `python gaze_tracker.py` |
| Test blink detection only | `python blink_detector.py` |
| Train and evaluate the model | `python train_als_model.py` |

### First use

1. Run `python launch_eyecomm.py`.
2. Click the patient window so it receives key presses, then press **Space**. Look at the center, left and right targets in turn.
3. Close both eyes for about half a second, then reopen them to unlock the board.
4. Hold your gaze left or right to move the highlight, and blink deliberately to select.
5. For an emergency message, blink a second time within 8 seconds to send the alert.

On later runs the saved calibration is loaded and the app starts at step 3.

### Keyboard controls (patient window)

| Key | Action |
|---|---|
| `Space` | Start automatic calibration (calibration screen) |
| `K` | Recalibrate |
| `A` | Turn Auto-Scan on or off |
| `G` | Switch between Random Forest and the rule-based filter |
| `S` | Speak the current message again |
| `U` / `X` | Remove the last word / clear the message |
| `M` | Show or hide the camera preview |
| `T` | Guided test: records 30 frames each for left, center and right |
| `R` | Research mode on or off; then `1` left, `2` center, `3` right, `0` pause |
| `Q` or `Esc` | Quit |

### Training the model

Training needs `logs/als_core_dataset_v2.csv`, which is **not in the repository**. Collect data with `T` or `R` while the cohort is `ALS_PATIENT`. At least 30 valid frames per direction are required, and leave-one-subject-out validation needs at least two participants.

If `logs/students_generality_eval_v2.csv` also exists, the script evaluates the model on it. Training **overwrites** `models/als_gaze_rf.joblib` and `logs/ml_evaluation_summary_v2.txt`, so back them up first.

> TODO: state how an examiner can request the datasets, if they can be shared.
>
> TODO: add a demo video link.

## 7. Key modules reference

| Module | Main parts | Role |
|---|---|---|
| `gaze_tracker.py` | `Calibrator`, `GazeFilter`, `Navigator`, `eye_metrics` | Computes the iris ratio and Eye Aspect Ratio (EAR), and validates and saves calibration |
| `blink_detector.py` | `BlinkDetector` | Accepts two-eye closures of 0.40 to 1.60 s; resets on one-eye closure or lost tracking |
| `patient_app.py` | `run_app`, `ErgonomicGazeFilter`, `ErgonomicNavigator` | Runs the main loop, navigation, selection and emergency confirmation |
| `gaze_logger.py` | `EyeCommMLLogger` | Extracts seven features, predicts direction and writes research CSV rows |
| `speech_service.py` | `SpeechService` | Queues speech on a separate thread |
| `caregiver_store.py` | `log_patient_event`, `acknowledge_event`, `resolve_event` | Reads and writes the `patient_events` table |
| `caregiver_dashboard.py` | `CaregiverDashboard` | Monitoring, alarm and board editing |
| `board_config.py` | `load_pages`, `save_pages` | Validates, loads and saves board pages |
| `train_als_model.py` | `grouped_validation`, `make_classifier` | Trains the model and writes the evaluation summary |

**Patient application screens**

| Screen | Purpose |
|---|---|
| `CALIBRATING` | Records center, left and right gaze |
| `BLINK_TEST` | Checks a deliberate blink before unlocking the board |
| `COMM_BOARD` | Main board, Auto-Scan and research tools |

**Gaze model:** a Random Forest with 150 trees, a maximum depth of 10 and balanced class weights. Its inputs are `ratio_x`, `ear_left`, `ear_right`, `ear_mean`, `ear_diff`, `rel_ear_left` and `rel_ear_right`. The app uses it by default when a compatible model file loads, and otherwise uses the rule-based filter.

## 8. Testing and troubleshooting

### Tests

The repository has no automated test suite. Use these manual checks:

1. `python blink_detector.py`: a deliberate blink should show `DELIBERATE BLINK DETECTED`.
2. `python gaze_tracker.py`: calibration should end with a saved profile.
3. `python launch_eyecomm.py`: select a normal message and check that it is spoken and appears in the dashboard history.
4. Confirm an emergency message and check that the dashboard alarm sounds.

> TODO: add automated tests.

### Troubleshooting

| Problem | What to do |
|---|---|
| `No module named 'mediapipe.python'` | MediaPipe is too new. Install the pinned version from section 4. |
| MediaPipe 0.10.21 won't install | Check that Python is 64-bit 3.11 or 3.12. On platforms without that build, `"mediapipe<1"` may select a compatible older one. |
| `[ML RandomForest active]` doesn't appear at startup | The model did not load and the rule-based filter is in use. Check that scikit-learn is 1.9.1. |
| `Cannot open camera` | Close other apps using the webcam and check camera permission. |
| `TRACKING LOST` | Face the camera, improve the lighting and keep the whole face in view. |
| `Unstable/insufficient data` | Hold still on each target and retry. |
| `Invalid L/C/R separation` | Look further left and right, then start again from center. |
| Navigation feels wrong for a new user | Press `K` to recalibrate; the saved profile belongs to the previous user. |
| `Speech unavailable` or no voices | Install a text-to-speech voice in the operating system. |
| `No module named 'tkinter'` | Install Tkinter for your Python version. |
| `cohort must be ALS_PATIENT or HEALTHY_STUDENT` | Correct `EYECOMM_COHORT`. |
| `CSV schema mismatch` | Back up and move the old CSV, then start with a new file. |
| `ALS core dataset not found` | Collect or obtain the dataset before training. |

### Known issues

- **`generate_thesis_charts.py` does not run.** It fails with `SyntaxError: '(' was never closed` at line 65, where two versions of the heatmap code appear to have been merged. TODO: fix the script.
- An emergency that has been acknowledged can no longer be marked as resolved from the dashboard.
- `S` repeats only the words that are on the currently open page.
- Starting, calibrating and turning on Auto-Scan need a keyboard.
- The dashboard and patient app must share the same local files; alerts are not sent to other devices.
- The local database is not encrypted and there is no login.

## 9. Status, roadmap and acknowledgments

**Status:** working FYP prototype. It is not a medical device and must not replace a normal emergency call system.

**Committed evaluation:** `logs/ml_evaluation_summary_v2.txt`, dated 30 November 2026, covers 609 frames from one ALS participant. It states that leave-one-subject-out validation was not performed and that the student evaluation is pending, so the repository contains no accuracy result yet.

> TODO: commit the final evaluation summary, model and figures if newer results exist.

**Roadmap** (based on the gaps above)

- [ ] Fix `generate_thesis_charts.py`
- [ ] Add `requirements.txt` and automated tests
- [ ] Allow acknowledged emergencies to be resolved
- [ ] Publish the final evaluation results
- [ ] TODO: add the team's planned features

**Contributors**

| GitHub account | Role |
|---|---|
| [ImranZahidi](https://github.com/ImranZahidi) | TODO: full name and role |
| [adamdurrany](https://github.com/adamdurrany) | TODO: full name and role |

**Acknowledgments:** TODO: add the supervisor, university, partner organisations and participants. Built with MediaPipe, OpenCV, scikit-learn and the other open-source libraries listed above.

**License:** no license file is present. TODO: choose and add one.
