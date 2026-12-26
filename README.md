<div align="center">
  <img src="docs/project-cover.svg" alt="Face Attendance System project cover" width="100%">
</div>

# Face Attendance System

**Academic computer vision prototype | Python, OpenCV and face encodings**

The local webcam prototype loads reference images from a dataset directory, creates face encodings, compares webcam frames with those encodings and writes at most one attendance record per recognized name on the same date to a CSV output.

## Source overview

- `main.py` — reference-image loading, encoding, webcam capture, matching and output logging.
- The repository contains a CSV output file whose contents are not part of this documentation.

## Development notes

The source imports OpenCV, NumPy, Pillow and the `face_recognition` library (which may require native dependencies). The path `DataSet(Direction)` is referenced but the reference images are not included in the repository. A webcam and an appropriate platform camera driver are required; the implementation uses the Windows DirectShow capture backend.

Use only synthetic examples or images of consenting participants, with a fresh local output file. Do not publish face images, identifiable attendance data or inferred identities. The original sample records are not reproduced here. The program has not been independently validated for identification accuracy or operational suitability; do not use it to make real student or employee attendance decisions without appropriate permissions, privacy safeguards and evaluation.

## Verification

Inspection confirms the above source flow. No webcam or biometric-data tests were run.
