# SVIAMS Journal

_This file joins two earlier files: Part 1, the text as first supplied by the team, and Part 2, the working draft._

---

## Part 1: Text as supplied

SVIAMS: A Handheld Automated Gate Verification and Vehicle Inspection System Combining Plate Recognition and RFID Card Verification

Abubakar S.O, et al
Department of Mechatronics Engineering, Federal University of Agriculture, Abeokuta.

Abstract

Keywords: RFID, Automated gate, Vehicle inspection, Plate Recognition, embedded systems

Introduction
1.1
In the Federal University of Agriculture, Abeokuta, there was a need to identify and tag each privately-owned vehicle that went into the campus every day. So the management decided to implement a manual system of handing out plastic tags and manually filling out the tag number against the plate number of the vehicle in a paperback book. But there were problems with that system. It was painfully slow, there was no secure database, information recorded could not be sourced and accessed easily. So we decided to build the SVIAMS.
This paper presents SVIAMS, a handheld unit built on a Raspberry Pi 4 that checks both at once. At entry it binds a registered RFID card to the plate read at the gate. At exit it reads the card and the plate again and reports whether they match. Every check is logged in a local database that an administrator can review.
The contributions are:

1. A portable, battery-powered gate checker that pairs a plate read with an RFID card read.
2. A plate recognition model trained on real plates from the FUNAAB gate and a strict Nigerian plate format.
3. An evaluation of the model on a cleaned test set and on fresh gate plates captured with the device's own camera. The second result is still to come.

* 1.2 Statement of the Problem
* 1.3 Aim and Objectives of the Study
* 1.4 Research Significance / Justification
* 1.5 Scope and Limitations
* 1.6 Contribution of the Research

2. Literature Review
Reviews existing research and identifies the gap your project addresses.

* 2.1 Conceptual Review
* 2.2 Review of Existing Systems / Related Technologies
* 2.3 Review of Related Studies
* 2.4 Comparison of Existing Approaches
* 2.5 Identified Research Gap

3. Methodology
Explains how the research was designed, developed and conducted.

* 3.1 Research Design
* 3.2 System Requirements and Specifications
* 3.3 System Architecture
* 3.4 Hardware Design
* 3.5 Software Design
* 3.6 System Development / Implementation
* 3.7 Algorithms and Workflow
* 3.8 Testing and Evaluation Method
* 3.9 Data Collection and Analysis

4. Results
Presents the actual outcomes of your implementation and experiments.

* 4.1 Prototype / System Implementation Results
* 4.2 Hardware Testing Results
* 4.3 Software Testing Results
* 4.4 Performance Evaluation
* 4.5 Tables, Graphs, Images and Measurements

5. Discussion
Interprets the results and explains their meaning.

* 5.1 Interpretation of Results
* 5.2 System Performance Analysis
* 5.3 Comparison with Previous Studies
* 5.4 Strengths of the Developed System
* 5.5 Challenges and Limitations

6. Conclusion and Future Work

* Summarizes the findings and states what can be improved in future research.
* 6.1 Conclusion
* 6.2 Recommendations
* 6.3 Future Work

End matter
Acknowledgment (optional)
References

* All cited sources.
* IEEE numbered citation format, e.g., [1], [2], [3].

Appendices (optional)

* Circuit diagrams
* Detailed algorithms or source-code extracts
* Additional test data
* Questionnaire or evaluation forms
* Detailed component specifications


---

## Part 2: Working draft

# SVIAMS: A Handheld Automated Gate Verification and Vehicle Inspection System Combining Plate Recognition and RFID Card Verification

Abubakar S.O, et al. Department of Mechatronics Engineering, Federal University of Agriculture, Abeokuta.

**Keywords:** RFID, Automated gate, Vehicle inspection, Plate Recognition, embedded systems

## Abstract

_To be written last, once results exist._

## 1. Introduction

### 1.1 Background

In the Federal University of Agriculture, Abeokuta, there was a need to identify and tag each privately-owned vehicle that went into the campus every day. So the management decided to implement a manual system of handing out plastic tags and manually filling out the tag number against the plate number of the vehicle in a paperback book. But there were problems with that system. It was painfully slow, there was no secure database, and information recorded could not be sourced and accessed easily. So we decided to build SVIAMS.

This paper presents SVIAMS, a handheld unit built on a Raspberry Pi 4 that reads a vehicle's plate and the driver's RFID card and checks them against each other. At entry it binds a registered RFID card to the plate read at the gate. At exit it reads the card and the plate again and reports whether they match. Every check is logged in a local database that an administrator can review.

### 1.2 Statement of the Problem

The paper-book tag system is slow, so queues form at the gate. The records are not secured, and a past entry cannot be found without searching the book page by page. The system also cannot show that the vehicle leaving carries the tag it entered with, because a tag number written in a book is not checked against anything at exit.

### 1.3 Aim and Objectives of the Study

The aim is to design and build a handheld unit that verifies a vehicle at the gate by pairing its plate with an RFID card.

The objectives are to:

1. Read the plate from a photograph taken at the gate, with exact-match accuracy at or above a target the team sets before testing.
2. Read an RFID card and identify it by its UID.
3. Bind a card to a plate at entry and compare the two at exit, giving one of five outcomes.
4. Store every check in a secured database that an administrator can search by date, plate, card and result.
5. Run on battery power and show results on a touchscreen for the gate operator.

### 1.4 Research Significance / Justification

The system replaces a paper book with a searchable log and a check at exit. It is portable, so it works at any gate without fixed installation, and it uses low-cost parts (Raspberry Pi, a CSI camera and an RC522 reader).

### 1.5 Scope and Limitations

- One gate, one handheld unit, used by a gate operator.
- Nigerian plates in the LLL-NNN-LL format.
- The unit does not control a barrier.
- The plate model has been tested on a cleaned test set. Testing on fresh gate plates with the device's own camera is still to come.

### 1.6 Contribution of the Research

1. A portable, battery-powered gate checker that pairs a plate read with an RFID card read.
2. A plate recognition model trained on real plates from the FUNAAB gate and a strict Nigerian plate format.
3. An evaluation of the model on a cleaned test set and on fresh gate plates captured with the device's own camera. (The second result is still to come. Remove this contribution if the blind test is not done before submission.)

## 2. Literature Review

This chapter reviews the technologies SVIAMS uses and the studies closest to it. Only sources I have opened are cited so far.

### 2.1 Conceptual Review

Three ideas underpin the system: automatic plate recognition (ANPR), which finds a plate in an image and reads its characters; RFID, where a reader identifies a card by its unique ID (UID); and an embedded web application, here Flask on a Raspberry Pi with an SQLite database.

- [ ] Add one cited reference per concept (ANPR survey, RFID/NFC basics, Raspberry Pi and Flask).

### 2.2 Review of Existing Systems / Related Technologies

Fixed gate systems use cameras, access cards and barriers. Mobile approaches run plate recognition on a phone or a small computer.

- [ ] Add commercial or deployed gate systems, with sources.

### 2.3 Review of Related Studies

Yaacob et al. applied image-processing-based plate recognition to monitor vehicle entry and exit at a university campus gate, to work alongside existing access cards and gate remotes. They report 91.58% detection accuracy, a 91% segmentation rate and 80% recognition accuracy [1]. Liew studied plate recognition with a moving camera on Android, using Sobel edge detection and morphology to find the plate and a CNN or feed-forward network to classify each character. The CNN performed better; the page opened gives no accuracy figures [2].

- [ ] Open the CAPSI 2025 page (aisel.aisnet.org/capsi2025/9) and IEEE abstract 10525336 and send me the title and abstract, so they can be added here.
- [ ] Send the ResearchGate PDF on Android CNN plate recognition as a file.

### 2.4 Comparison of Existing Approaches

| Work | Method | Reported result | Limitation relevant here |
| --- | --- | --- | --- |
| Yaacob et al., 2021 [1] | Image processing, campus gate | 91.58% detection, 80% recognition | Plate only; no card check; hardware not stated |
| Liew, 2019 [2] | Sobel + morphology, character CNN, Android | Not stated on the page | Moving-camera setting; no card check |
| SVIAMS | LPRNet on cropped plates, RFID card pairing, handheld Pi | 76.24% exact match, cleaned test set | Blind-camera test pending |

The figures are not directly comparable: the studies use different datasets and different definitions of accuracy. SVIAMS reports exact match, meaning every character is correct.

### 2.5 Identified Research Gap

The studies opened so far read plates and do not pair the read with a card carried by the driver. Do not state this as the gap until you have searched for plate-plus-RFID gate systems and checked the two unopened links.

## 3. Methodology

### 3.1 Research Design

The work followed a design-and-build approach: define requirements, design the hardware and software, build and integrate them, then test against the objectives in Section 1.3.

### 3.2 System Requirements and Specifications

- Read a plate and a card at the gate, one vehicle at a time.
- Give one of five outcomes: ASSIGNED, MATCH, MISMATCH, NO PLATE, NO CARD.
- Log every ASSIGNED, MATCH and MISMATCH check.
- Let an administrator register cards, change card status and search the log.
- Run from a battery, with a touchscreen for the operator.

### 3.3 System Architecture

A single Flask application on the Raspberry Pi serves the operator screen and the admin panel. It calls a camera module, a plate-reading module and a card-reading module, and stores results in SQLite.

- [ ] Insert the block diagram as Figure 1 (from the team guide).

### 3.4 Hardware Design

| Part | Role |
| --- | --- |
| Raspberry Pi 4 (2 GB) | Runs the plate model, web app and database |
| CSI camera (Picamera2) | Captures the plate image |
| RC522 RFID reader (SPI, 3.3 V only) | Reads the card UID |
| 3.5 inch touchscreen, about 480x320 (HDMI/USB) | Operator screen in a Chromium kiosk window |
| 2S 18650 pack, BMS, XL4015 converter at 5.15 V, 3 A fuse, USB-C | Battery power |

- [ ] Add the wiring diagram (Figure 2) and the power budget.

### 3.5 Software Design

SQLite holds three tables: `tags` (registered cards and the plate assigned to each), `transactions` (every logged check) and `admins`. Each tag change and its log row are saved in one database transaction. An operator override records the reason only.

### 3.6 System Development / Implementation

The backend (database, decision rules, Flask routes) was written first with mock plate and card readings, so the logic could be tested before the hardware was connected. The camera, RFID and plate-reading modules are then connected in turn.

- [ ] Update this paragraph as each hardware module is completed.

### 3.7 Algorithms and Workflow

At entry, a card with no plate assigned is bound to the plate read at the gate (ASSIGNED). At exit, the plate read is compared with the plate stored on the card.

| Outcome | Meaning | Logged |
| --- | --- | --- |
| ASSIGNED | An available card was bound to the plate at entry | Yes |
| MATCH | The plate read equals the stored plate | Yes |
| MISMATCH | The plate read differs from the stored plate | Yes |
| NO PLATE | No confident plate read | No |
| NO CARD | No card read in time | No |

The plate model is LPRNet (high-resolution variant) taking a cropped plate resized to 192x48 pixels. A probabilistic format corrector forces the output into the pattern LLL-NNN-LL, and a read that cannot be made to fit is rejected. Training used about 500 real FUNAAB gate plate crops, synthetic plates and Albumentations augmentation. The plan for the Pi is ONNX Runtime with a NumPy decoder.

- [ ] Insert the entry and exit flow chart as Figure 3.
- [ ] Get from the trainer: epochs, batch size, optimiser, train/validation/test split sizes, how the test set was cleaned, the confidence threshold, and how plates are cropped.

### 3.8 Testing and Evaluation Method

Plate accuracy is measured as exact match: a read counts only if every character is correct. It is measured on the cleaned test set and on a blind set of 50 to 100 fresh gate plates photographed with the Pi camera. The decision rules are tested with scripted cases for each of the five outcomes, and card-read reliability, response time and battery life are measured on the finished unit.

### 3.9 Data Collection and Analysis

The plate data are real crops from the FUNAAB gate plus synthetic plates. Results are reported as percentages and times, in tables and charts.

- [ ] State how the blind-test plates are collected and annotated, and how many.

## 4. Results

Only one result exists so far. Every other row is a measurement still to be taken, and none of them should be filled with an estimate.

### 4.1 Prototype / System Implementation Results

- [ ] Add photos of the assembled unit and screenshots of the operator screen and admin panel (Figures 4 to 6).

### 4.2 Hardware Testing Results

- [ ] Card-read success rate over a set number of taps.
- [ ] Battery life under normal use, and measured supply voltage.

### 4.3 Software Testing Results

- [ ] Results of scripted tests for each of the five outcomes.

### 4.4 Performance Evaluation

| Measure | Result | Status |
| --- | --- | --- |
| Exact match, cleaned test set | 76.24% | Reported by the trainer, 13 November 2026 |
| Exact match, blind set of fresh gate plates (Pi camera) | Not measured | Needs 50 to 100 annotated plates |
| Inference time per plate on the Pi 4 | Not measured | After ONNX export |
| Time from capture to result | Not measured | After integration |

### 4.5 Tables, Graphs, Images and Measurements

- [ ] Add a chart of accuracy by condition (daylight, evening, dirty, angled, glare) once the blind test is done.

## 5. Discussion

### 5.1 Interpretation of Results

At 76.24% exact match on the cleaned test set, about one plate in four is misread, so a correct vehicle can be shown as MISMATCH. The blind-test result will show whether the figure holds on plates photographed at the gate.

### 5.2 System Performance Analysis

The system limits the effect of misreads in three ways: a read that cannot fit the plate pattern returns no plate (NO PLATE), the operator can override a result with a recorded reason, and the plate format is fixed to LLL-NNN-LL.

- [ ] Add speed and battery findings once measured.

### 5.3 Comparison with Previous Studies

Yaacob et al. report 80% plate recognition accuracy at a campus gate [1]. The figures are not directly comparable, because the datasets and the definition of accuracy differ.

### 5.4 Strengths of the Developed System

- It pairs a plate read with a card, which a plate-only system does not do.
- It is portable and battery powered.
- It keeps a searchable log, replacing the paper book.
- The plate model is trained on real plates from the FUNAAB gate.

### 5.5 Challenges and Limitations

- Dirt, glare, angle and poor light lower plate accuracy.
- The model is not yet tested on fresh plates with the device's camera.
- It runs on a Raspberry Pi 4 CPU, so speed depends on the ONNX export.
- One gate and one plate format only.

## 6. Conclusion and Future Work

### 6.1 Conclusion

To be written once the blind test and the hardware tests are done, so that each objective in Section 1.3 is answered with a number.

### 6.2 Recommendations

- [ ] Draft after testing. Likely candidates: a light for low-light plates, a plate-confirmation screen so the operator can correct a read, and near-match flagging at exit.

### 6.3 Future Work

- [ ] Candidates: a plate detector in place of a fixed crop, barrier control, and syncing logs to a central server.

## End matter

### Acknowledgment

- [ ] Optional. Name the trainer, the supervisor and anyone who helped collect plate photos.

### References

[1] N. L. Yaacob, A. A. Alkahtani, F. M. Noman, A. W. M. Zuhdi, and D. Habeeb, "License plate recognition for campus auto-gate system," *Indonesian J. Elect. Eng. Comput. Sci.*, vol. 21, no. 1, pp. 128-136, 2021. [Online](https://irepository.uniten.edu.my/entities/publication/ba55b54f-ae69-4dad-b18b-6c4a3420571a/full)

[2] C. Liew, "Moving camera automatic number plate recognition using neural network in Android platform," M.S. thesis, Faculty of Computing and Informatics, Universiti Malaysia Sabah, 2019. [Online](https://eprints.ums.edu.my/25121/)

### Appendices

- [ ] Circuit and wiring diagrams, key code extracts, the full test data, and component specifications.
