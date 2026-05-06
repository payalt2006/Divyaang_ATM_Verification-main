# Frequently Asked Questions - Divyaang ATM Verification

### Why is dlib bundled as a wheel?

Windows wheels for dlib 19.19 are included in `face_recog_dlib_file/` because building dlib from source is slow and error-prone.

### Which Python version should I use?

Python 3.7 or 3.8 matches the bundled wheels best. Python 3.10 may work if you install a compatible dlib build.

### Do I need all the hardware to test?

No. You can test individual modules with the sample data in `data/`, though the full flow expects serial hardware on the configured COM port.
