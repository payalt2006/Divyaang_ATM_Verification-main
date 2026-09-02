# Testing Guide - Divyaang ATM Verification

## Manual verification

- Run `python app.py` and confirm the Flask page loads.
- Test face recognition with enrolled images in `images/`.
- Test the `/speech` route with short spoken amounts and confirm serial output.

## Before opening a pull request

1. Run the checks above on your machine.
2. Re-run any affected flow after your final change.
3. Mention what you tested in the pull request description.

## Future improvements

Automated tests are tracked on the roadmap. Contributions adding unit or end-to-end tests are welcome.
