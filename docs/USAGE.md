# Usage Guide - Divyaang ATM Verification

This walkthrough covers the main flow of Divyaang ATM Verification.

## Walkthrough

1. Start the Flask server (`python app.py`) and open the local URL in a browser.
2. Complete each verification prompt in order: RFID, face, fingerprint, location and voice.
3. After successful authentication, speak the withdrawal amount when prompted.
4. The app repeats the amount via text-to-speech and signals the Arduino to dispense.
5. Use the enrollment scripts (`new_user_registration_final.py`, `Enrollment full code.ipynb`) to add new users' face and voice samples.

## Tips

- Review [docs/CONFIGURATION.md](CONFIGURATION.md) for tunable options.
- If a step fails, check [docs/TROUBLESHOOTING.md](TROUBLESHOOTING.md).
