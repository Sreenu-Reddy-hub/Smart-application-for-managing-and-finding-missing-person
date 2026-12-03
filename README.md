# Unified Digital Framework for Community-Assisted Missing-Person Case Management

## Prototype scope

This repository contains a browser-based research prototype for recording and reviewing missing-person cases and possible sightings. Its implemented functions are:

- role-selection demonstration screens for police and public/family users;
- missing-person case entry, search, filtering, status review, and case-detail display;
- image-file selection for a reviewer to use while examining active case records;
- client-side case persistence using the browser's `localStorage`;
- dashboard, alert, and analytics visualizations based on prototype data.

The prototype is **not a production system**. It does not provide server-side credential verification, server-side role-based access control, encrypted central storage, persistent uploaded-image storage, or automated identity matching of an uploaded photograph to a missing-person record. A displayed candidate must always be reviewed and confirmed by an authorized human investigator.

## Image-review workflow

The Search and Match screen currently accepts an image selection and lets a user review active case records. The selected image filename is compared with the case photo filename only to demonstrate the screen flow; the application does not extract facial features, calculate image similarity, or infer a person's identity. It must therefore be described as an **image-selection and manual case-review workflow**, not automated facial recognition.

## Data persistence and authentication

- Case records are stored in the current browser's `localStorage`; they usually remain after a browser restart on the same device, but can be removed by clearing browser data and are not shared with other devices.
- Uploaded case photos and sighting photos are not stored by this prototype. Only the selected case photo filename is retained with a case record.
- A submitted public-sighting form updates an in-memory demonstration counter. It is not a durable report submission.
- The login screen is a demonstration interface: any syntactically valid email and nonempty password are accepted. It is not secure authentication and must not be presented as production role-based access control.

## Offline identification benchmark

The repository also includes a separate, offline research/demo benchmark using the Olivetti Faces dataset. It is not connected to the web application's case workflow and is not a missing-person identification result.

- Dataset: 400 grayscale facial images representing 40 labelled identities.
- Split: stratified 50/50 train-test split with random seed 2026; 200 enrolled training images and 200 held-out test images.
- Method: PCA with 80 components followed by a 1-nearest-neighbour classifier using Euclidean distance.
- Correctness rule: a top-1 prediction is correct only when its predicted identity label equals the known Olivetti test-image label.
- Recorded result: 169 correct and 31 incorrect predictions from 200 held-out images, yielding 84.5% top-1 accuracy.
- Timing scope: after one warm-up prediction, the script measures only `model.predict` for each individual held-out image. The recorded total is 980.673 ms and the mean is 4.903 ms/image. Model fitting, dataset loading, browser activity, image upload, and application persistence are excluded.

The raw per-image predictions and timings are in `data/benchmark/olivetti_test_predictions.csv`; the summary is in `data/benchmark/olivetti_benchmark_report.json`; the repeatable script is `scripts/benchmark_olivetti.py`. Record the computing environment and rerun the benchmark before using its values in a manuscript. Do not substitute unrecorded values such as 946.2 ms or 4.731 ms.

## Reproducing the benchmark

The benchmark requires Python with `numpy` and `scikit-learn`, plus the cached Olivetti dataset included under `data/benchmark`.

```bash
python scripts/benchmark_olivetti.py
```

The run overwrites the report and prediction CSV with the current measurements. Capture the operating system, processor, memory, Python version, NumPy version, scikit-learn version, and whether timing includes a warm-up before reporting results.

## Running the web prototype

```bash
npm install
npm run dev
```

## Required work before production or an automated-matching claim

1. Add a server-side identity and access-management service with authenticated roles.
2. Add a database and protected object storage for cases, photographs, and sighting reports.
3. Implement an image-processing and matching service with documented preprocessing, feature representation, comparison procedure, thresholds, audit logging, and human-review controls.
4. Evaluate that connected workflow using consented or public research data with no training/test overlap, reproducible raw records, and clearly defined timing boundaries.

## Research and privacy note

Photographs and missing-person data are sensitive. Any automated candidate result should be treated as an investigative lead only and require authorized human confirmation. Use appropriately consented data and follow applicable privacy, data-protection, and institutional-ethics requirements.
