
# Face-based Attendance System (Python + OpenCV)

[![made-with-python](http://ForTheBadge.com/images/badges/made-with-python.svg)](https://www.python.org/)

A simple face-recognition attendance system implemented in Python using OpenCV. The project lets you register students' faces, train a recognizer, and automatically take attendance into CSV files per subject.

## Features
- Register new students by capturing face images
- Train a face recognizer from collected images
- Automatic attendance capture via webcam
- Save attendance records as per-subject CSV files

## Requirements
- Python 3.8+ (3.9 recommended)
- See `requirements.txt` for exact Python packages

## Quick setup
1. Clone or copy this repository to your machine.
2. Create and activate a Python virtual environment (recommended).
3. Install dependencies:

```powershell
pip install -r requirements.txt
```

4. Ensure these folders exist in the project root (create them if missing):
- `TrainingImage/`
- `TrainingImageLabel/`
- `Attendance/`

## Usage
- Register a student: run `takeImage.py` (or use the GUI ‘Register New Student’) and provide ID and name — the script captures face images into `TrainingImage/`.
- Train the recognizer: run `trainImage.py` (or use the GUI ‘Train Image’) to generate the trained model in `TrainingImageLabel/`.
- Automatic attendance: run `automaticAttedance.py` (or use the GUI ‘Automatic Attendance’), enter the subject name, and the system will record present students to a CSV file in `Attendance/`.

Example commands:

```powershell
python takeImage.py
python trainImage.py
python automaticAttedance.py
```

## Project structure (important files)
- `attendance.py` / `automaticAttedance.py` — main attendance scripts
- `takeImage.py` — capture images for a student
- `trainImage.py` — train face recognizer
- `haarcascade_frontalface_default.xml` — face detector cascade
- `TrainingImage/` — collected face images
- `TrainingImageLabel/` — trained model/labels
- `Attendance/` — output CSV attendance files

## Notes & tips
- Adjust file paths in scripts if you move files or run from a different working directory.
- For better recognition accuracy, provide multiple clear face images per student under different angles/lighting.

## License & Contact
This repository has no explicit license. If you want one, I can add an open-source license for you.

If you want further edits (improve docs, add examples, or create a GUI installer), tell me and I will proceed.

---
Updated README to include setup and usage instructions.
