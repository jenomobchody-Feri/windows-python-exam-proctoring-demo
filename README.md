# Remote Exam Proctoring Identity Check on Windows Python

Verify test takers at the start of an online exam and during the session.

Remote Exam Proctoring Identity Check, built on the FaceOnLive SDK, for Windows (Python) developers who want something concrete to extend.

## Highlights

- Identity check before the exam starts
- Periodic liveness checks during the session
- Matching against the registered student photo
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Windows), written in Python
- Includes a browser capture page in `frontend/` and a backend in Python

## Quick start

1. Download the SDK files from [Face-Liveness-Detection-SDK-Windows releases](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Windows/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [Face-Liveness-Detection-SDK-Windows](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Windows).
4. Start the on-premise SDK service on port 8093, activate it with your license, then start this backend and open `frontend/index.html` in a browser.

Tip: Create a virtual environment so the SDK dependencies stay isolated from other projects.

## Requirements

- Python 3
- Windows 10 or Windows 11
- The FaceOnLive Windows liveness package

## About this use case

Proctoring checks run at the start of an exam and at random points during it. Store each result with a timestamp and let reviewers see the match outcome rather than the full video.

## Security notes

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## Project layout

```
windows-python-exam-proctoring-demo/
├── README.md
├── .gitignore
├── app.py
├── requirements.txt
├── frontend/index.html
├── frontend/styles.css
└── frontend/app.js
```

## Related FaceOnLive SDKs

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

Released as-is for learning and integration testing. Version history for the engine lives in [Face-Liveness-Detection-SDK-Windows](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Windows).
