# Response to Reviewers — Manuscript ID IDCIoT-042

This document is a draft response. Replace bracketed environment details with the actual values measured during the final rerun, and retain only statements supported by the final manuscript and repository.

## Reviewer 1

### Comment 1: Unsupported 92% matching accuracy

**Response:** The unsupported 92% claim has been removed. The revised manuscript distinguishes the browser prototype from a separate offline benchmark. The benchmark uses PCA with 80 components and a 1-nearest-neighbour classifier evaluated on a stratified 50/50 split of the Olivetti Faces dataset. The recorded result is 169 correct top-1 predictions from 200 held-out images (84.5%). This result is explicitly described as a research/demo benchmark and not as missing-person identification performance or as a capability connected to the web interface.

### Comment 2: Dataset and labels

**Response:** The revised methodology specifies the dataset, identity labels, split, matching criterion, and correctness rule. Olivetti Faces contains 400 grayscale images for 40 labelled identities. A fixed random seed (2026) produces 200 enrolled images and 200 held-out test images. A prediction is counted as correct only if the predicted identity label equals the known held-out image label. The prior 100 simulated profiles are now described only as prototype case-management demonstration data; they were not used for image-matching evaluation.

### Comment 3: Authentication

**Response:** The revised manuscript identifies the login interface as a prototype/demo role-selection interface. It does not claim secure authentication or production role-based access control because the current implementation has no backend credential verification.

### Comment 4: Search and Match workflow

**Response:** The architecture and methodology now describe the implemented workflow accurately: users select an image and manually review relevant active case records. The current implementation compares filenames for screen-flow demonstration only; it does not perform facial feature extraction, image-similarity calculation, or automated identity prediction. Automated matching is listed as future work.

### Comment 5: Processing time, captions, and language

**Response:** The 2.5-second application-processing claim has been removed. The revised paper reports benchmark inference only when accompanied by its precise timing scope: one warmed-up `model.predict` call per held-out image, excluding dataset loading, model fitting, browser upload, persistence, and other application operations. The current recorded mean is 4.903 ms/image (980.673 ms total for 200 images); it must be rerun and reported with the actual hardware and library versions. All figures and tables should have sequential numbers, descriptive captions, and in-text references. Personal pronouns should be replaced with formal passive or third-person phrasing.

## Reviewer 2

### Comment 1: Persistence

**Response:** The revised implementation description explains that case metadata is stored using browser `localStorage` on one device and may survive a browser restart unless browser data is cleared. Images are not persistently stored, and submitted sighting reports do not yet persist as backend records. Server-side data persistence is future work.

### Comment 2: Timing versus browser operations

**Response:** The revised text separates offline classifier inference timing from client-side application operations. No total browser workflow time is claimed. The benchmark timing includes only per-image model prediction after warm-up.

### Comment 3: Accuracy evidence and dashboard

**Response:** The accuracy is supported by the versioned benchmark script, JSON summary, and CSV containing one expected label, one predicted label, correctness flag, and timing for each of 200 held-out images. The dashboard does not generate this result and must label it as a separate offline research/demo benchmark.

### Comment 4: 100 simulated profiles

**Response:** The revised manuscript clarifies that simulated profiles were used only to demonstrate case-management screens. They were not an image-matching dataset and cannot support an accuracy claim.

### Comment 5: Architecture

**Response:** The revised architecture labels the implemented module as image selection and manual case review. An automated image-matching module is shown only as a proposed future component, not as an implemented part of the system.

## Mandatory final checks

- Remove every 92%, 2.5-second, and other unsupported accuracy/time claim from text, tables, figures, and captions.
- Do not report 946.2 ms or 4.731 ms unless a recorded, reproducible experiment produces those exact values.
- Insert the actual benchmark hardware, OS, Python, NumPy, and scikit-learn versions after rerunning the experiment.
- Ensure every figure and table has a number, caption, source/description where needed, and in-text reference.
- State that a candidate result is an investigative lead requiring human confirmation.
