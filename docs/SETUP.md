# Local Setup - Divyaang ATM Verification

## Prerequisites

- Python 3.8 - 3.10 recommended (prebuilt dlib wheels are bundled for cp37/cp38)
- Working microphone and webcam
- Arduino board connected over USB (COM port configured in `app.py`)
- Optional: fingerprint/RFID hardware modules used by the sketches

## Installation

```
git clone https://github.com/payalt2006/Divyaang_ATM_Verification-main.git
cd Divyaang_ATM_Verification-main
python -m venv .venv && .venv\Scripts\activate
pip install -r requirements.txt
# install face_recognition / dlib using the wheel in face_recog_dlib_file if needed
```

## Run

```
python app.py
# open http://127.0.0.1:5000 and follow the verification prompts
```

## Verify the setup

- Run `python app.py` and confirm the Flask page loads.
- Test face recognition with enrolled images in `images/`.
- Test the `/speech` route with short spoken amounts and confirm serial output.
