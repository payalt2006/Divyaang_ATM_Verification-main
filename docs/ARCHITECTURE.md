# Architecture - Divyaang ATM Verification

## Overview

Divyaang ATM Verification is a Python/Flask interface that identifies and authenticates visually impaired users before an ATM transaction. It combines RFID, face recognition, fingerprint verification, mobile location checks and speech recognition, then processes the withdrawal amount spoken by the user and drives hardware (Arduino servo) through a serial connection.

## Tech stack

- Python
- Flask
- OpenCV
- face_recognition (dlib)
- TensorFlow / Keras
- librosa
- SpeechRecognition
- pyttsx3
- pyserial
- Arduino

## How it fits together

- Flask provides the browser interface and exposes the `/` and `/speech` routes.
- Per-modality scripts encapsulate verification: face embeddings with `face_recognition`, fingerprint and RFID through Arduino sketches, and voice embeddings from a trained CNN.
- `parameters.py` centralises audio processing constants (sample rate, frame length, FFT size) and model/embedding paths.
- Serial communication at 9600 baud sends servo angles to the Arduino after a successful spoken amount check.
- Text-to-speech (pyttsx3) narrates each state so the interface is usable without reading the screen.

## Project layout

```
app.py                          -> Flask routes including /speech amount handling
faceRec.py / fingerRec.py       -> face and fingerprint verification helpers
locationRec.py                  -> mobile location verification
feature_extraction.py / preprocess.py -> voice feature pipeline (MFCC, VAD)
parameters.py                   -> model paths, sample rate and threshold config
recognize_final.py / test.py    -> voice recognition scripts
new_user_registration_final.py  -> enrollment flow for new users
templates/                      -> Flask HTML templates
Arduino/                        -> sketches for RFID, fingerprint and servo control
data/embed & data/wav           -> enrolled speaker embeddings and samples
```

## Design notes

- Voice-first interaction: every step is confirmed aloud for visually impaired users.
- Sequential verification reduces cognitive load - one factor at a time.
- Hardware feedback (servo) confirms a successful transaction in addition to audio prompts.
