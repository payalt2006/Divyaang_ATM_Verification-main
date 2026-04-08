# Multi-Factor Verification Flow

The ATM session walks the user through identification, authentication and withdrawal steps in order.

## 1. Identification

1. **RFID** - the Arduino reads the user's card and forwards the identifier.
2. **Face recognition** - `faceRec.py` captures an image with OpenCV, encodes the face and compares it with the stored encoding for the enrolled user.

## 2. Authentication

3. **Fingerprint** - template match handled through the fingerprint module and Arduino bridge (`fingerRec.py`).
4. **Mobile location** - `locationRec.py` checks the coordinates shared by the companion `locationtrack` app against the expected ATM location.
5. **Voice authentication** - `feature_extraction.py` / `preprocess.py` extract MFCC features and compare the speaker embedding with `data/embed/*.npy` using the cosine threshold in `parameters.py`.

## 3. Withdrawal

6. The Flask route `/speech` records the spoken amount with `SpeechRecognition`, confirms it with `pyttsx3` text-to-speech, and sends the matching servo angle over serial to the Arduino.

If any factor fails, the interface prompts the user to retry or aborts the session. Paths for models and embeddings are configured in `parameters.py`.
