❤️ Real-Time Heart Rate Monitoring & Dataset Analysis using rPPG

Web App | Computer Vision | Signal Processing | Flask | UBFC Dataset | Real-Time Video Streaming

🚀 Project Overview

This project is a complete full-stack system for real-time, camera-based heart rate estimation using Remote Photoplethysmography (rPPG).
It also includes an automated dataset analysis pipeline to validate the algorithm using the UBFC-rPPG dataset.

The application provides:

📸 Real-time heart rate monitoring using webcam

🧠 Advanced rPPG-based PPG signal extraction

🔬 FFT + Peak detection–based heart rate estimation

📊 Dataset analysis with UBFC ground truth

🎛 Full Flask web application with user login

🔄 Asynchronous background processing

🧰 Dashboard, results storage, and auto-generated plots

This system replicates the principles used in Apple Face rPPG, Samsung Health, and research-grade touchless HR monitors.

🧠 How It Works (Core Concept)

Remote Photoplethysmography (rPPG) detects tiny color variations in human skin caused by blood volume changes.
These variations are captured by a normal webcam → processed → transformed into a heart rate.

Your app:

✔ Detects Face

✔ Extracts forehead ROI
✔ Computes green-channel intensity changes
✔ Applies detrending + bandpass filtering
✔ Uses FFT to estimate dominant pulse frequency
✔ Uses peak detection as validation
✔ Generates HR every few seconds
✔ Displays it live on web browser

🏗 Features
🔹 Real-Time Heart Rate Monitoring

Live webcam feed

Face detection with forehead ROI

Real-time signal extraction

FFT + Peak detection

Moving average smoothing

Continuous BPM display

🔹 UBFC Dataset Analysis

Reads UBFC *-gt folders

Parses gtdump.xmp ground truth files

Normalizes PPG signals

Estimates HR with your rPPG algorithms

Computes:

Accuracy

Error

Min/Max HR

Per-subject metrics

Auto-saves plots:

PPG waveform

Heart rate over time

Estimated vs Ground Truth

FFT spectrum

🔹 Full Flask Web Application

User authentication (login/register)

Dashboard to view past analyses

Start/stop real-time monitoring

Background-thread dataset processing

API endpoints for:

Live results

Progress tracking

Dataset result retrieval

🔹 Database Integration

Uses SQLAlchemy to store:

User accounts

Real-time session results

Dataset analysis sessions
