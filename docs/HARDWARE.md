# Hardware Setup and Wiring Guide

This project talks to physical modules through Arduino sketches stored in the `Arduino/` folder.

## Components used

| Module | Purpose | Notes |
| --- | --- | --- |
| Webcam | Face identification | Used by `faceRec.py` with OpenCV and `face_recognition` |
| Microphone | Voice authentication and spoken amount | Used by the Flask `/speech` route and voice model scripts |
| RFID reader | First identification step | Handled by Arduino sketch |
| Fingerprint sensor | Authentication factor | Handled by Arduino sketch |
| Servo motor | Simulates dispensing the requested amount | Driven over serial at 9600 baud |
| GPS / mobile app | Location authentication | Companion `locationtrack` app shares coordinates |

## Serial connection

`app.py` opens `serial.Serial('COM10', 9600)`. Update the port name to match your system:

- Windows: check Device Manager under "Ports (COM & LPT)"
- Linux/macOS: usually `/dev/ttyUSB0` or `/dev/ttyACM0`

Ensure the Arduino IDE Serial Monitor is closed while the Flask app is running, otherwise the port will be busy.

## Servo behaviour

The `/speech` route parses the spoken amount and sends a target angle to the Arduino:

- 1 - 1000: one servo cycle
- 1001 - 2000: two servo cycles
- Values outside the supported range trigger an error prompt

Adjust angles and ranges in `app.py` to match your mechanism.

## Arduino sketches

The `Arduino/` directory contains progressive sketches (`sketch_apr20a` through `sketch_apr24a`) used while developing the RFID, fingerprint and servo integration. Upload the latest sketch to the board with the Arduino IDE before running the Python app.
