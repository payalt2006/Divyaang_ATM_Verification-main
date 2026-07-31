# Troubleshooting - Divyaang ATM Verification

If something is not working, work through the table below first. When opening an issue, include the error message and the steps you followed.

| Problem | Things to check |
| --- | --- |
| `serial.Serial` raises access denied | Close the Arduino IDE Serial Monitor and confirm the COM port in `app.py`. |
| dlib / face_recognition fails to install | Install the bundled `.whl` from `face_recog_dlib_file/` matching your Python version, then install `face_recognition`. |
| Microphone not detected | Install/repair PyAudio for your Python version and check the default input device in system settings. |
| Voice authentication always rejects | Check `MODEL_FILE` and `EMBED_LIST_FILE` paths in `parameters.py` and recalibrate `THRESHOLD`. |

## General checklist

1. Confirm every prerequisite in [SETUP.md](SETUP.md) is installed.
2. Re-read the configuration in `.env.example` and ensure required values are set.
3. Check the terminal or browser console for the first error message - later errors are often consequences.
4. Search existing issues before opening a new one.
