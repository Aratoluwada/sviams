# SVIAMS: A Handheld Automated Gate Verification and Vehicle Inspection System Combining Plate Recognition and RFID Card Verification

Abubakar S.O, et al
Department of Mechatronics Engineering, Federal University of Agriculture, Abeokuta.

## Abstract

At the Federal University of Agriculture, Abeokuta (FUNAAB), vehicles entering the campus are tagged by hand and recorded against their plate numbers in a paperback book. The method is slow, has no secure database, and cannot show that the vehicle leaving is the one that entered. This paper presents SVIAMS, a handheld, battery-powered unit that verifies a vehicle with two independent identifiers: its number plate and a reusable RFID tag. At entry, the gateman photographs the plate, an on-device model reads it, and the plate is logged together with the tag issued to the vehicle. At exit, the tag is scanned and the plate read again, and the system checks the plate against the entry record, tolerating a difference of one character. A confidence threshold of 0.85 and a logged guard override keep a person in control of uncertain reads. The unit is built on a Raspberry Pi 4B with a CSI camera, an RC522 reader and a 3.5 inch touchscreen, and an admin website manages tags and visit history. Plate reading uses a YOLOv8n detector and an LPRNet reader trained on 1,791 Nigerian vehicle images, 720 verified plate crops and 20,000 synthetic plates. On dataset test splits the reader reaches 91.7% exact match and the full pipeline about 93 to 94%. These figures are not yet validated on live Pi-camera images, and the battery supply is not yet reliable, so both are reported as limitations.

**Keywords:** RFID, Automated gate, Vehicle inspection, Plate Recognition, embedded systems

## 1. Introduction

### 1.1 Background

In the Federal University of Agriculture, Abeokuta, there was a need to identify and tag each privately-owned vehicle that went into the campus every day. So the management decided to implement a manual system of handing out plastic tags and manually filling out the tag number against the plate number of the vehicle in a paperback book. But there were problems with that system. It was painfully slow, there was no secure database, and information recorded could not be sourced and accessed easily. So we decided to build SVIAMS.

SVIAMS is a handheld unit built on a Raspberry Pi 4 that checks each vehicle with two independent identifiers, its number plate and a reusable RFID tag. At entry the vehicle is issued a tag and the plate and tag are logged together. At exit the tag is scanned, the plate is read again, and the system checks the plate against the entry record. Every check is stored in a local database that an administrator can review. The system verifies and logs; it does not operate a barrier.

### 1.2 Statement of the Problem

The paper-book tag system has three weaknesses. It is slow, because each vehicle must wait while its plate is read and written in the book. It has no secure database, so records can be altered or lost. And its information cannot be sourced and accessed easily, since a past entry can only be found by turning through pages.

It also cannot show that the vehicle leaving is the vehicle that entered. A tag number written in a book is not checked against the vehicle at exit, so a tag can pass from one vehicle to another unnoticed.

### 1.3 Aim and Objectives of the Study

The aim is to design and build a low-cost, handheld unit that verifies that the vehicle leaving is the vehicle that entered, using its plate and a reusable RFID tag, with an interface a gateman can use.

The objectives are to:

1. Read the plate from a photograph taken at the gate, using a model that runs on the unit itself.
2. Issue a reusable RFID tag at entry, log the plate and tag together, and check them at exit.
3. Keep a person in control of uncertain reads, through a confidence threshold, manual correction and a logged override.
4. Store every visit in a database that an administrator can search, filter and export.
5. Run from a battery, with a touchscreen for the gateman, within a budget of about ₦250,000 to ₦300,000.

### 1.4 Research Significance / Justification

The system replaces a paper book with a searchable record and an exit check, and it uses two independent identifiers instead of one. The agreed bill of materials is ₦285,338, against ₦734,500 for the earlier proposal that used a Raspberry Pi 5 and Camera Module 3. The interface is a touchscreen with a live camera preview, like a phone camera app, so the gateman can centre the plate before capture. Expected users are staff, students and visitors, mainly with private vehicles.

### 1.5 Scope and Limitations

- One handheld unit, used by a gateman at a school gate.
- Standard Nigerian plates. Irregular and dealer plates were excluded from reader training.
- The system verifies and logs. It does not open or close a barrier.
- Plate accuracy is measured on dataset test splits. It has not yet been measured systematically on photographs from the Pi camera in outdoor conditions.
- The battery supply is not yet reliable (Section 4.2).

### 1.6 Contribution of the Research

1. A low-cost, dual-verification handheld system that pairs a number plate with a reusable RFID tag.
2. A lightweight plate recognition pipeline, a YOLOv8n detector and an LPRNet reader, trained on a locally collected Nigerian plate dataset and run on a Raspberry Pi CPU.
3. A human-in-the-loop design: a confidence threshold, fuzzy matching at exit, and a logged guard override.

## 2. Literature Review

### 2.1 Conceptual Review

Automatic number plate recognition (ANPR) finds a plate in an image and reads its characters. A survey of ANPR algorithms notes that accuracy can fall with plate condition, camera quality, lighting, motion blur, weather and hardware limits, and points to integration with RFID, GPS and Android platforms [3]. RFID identifies a tag by a unique ID read over short range, so it needs no image. The two methods fail in different ways, so using both gives two-factor verification of a vehicle.

### 2.2 Review of Existing Systems / Related Technologies

Campus and access-control systems have used plate recognition, RFID, or both. Mohandes et al. combined RFID and ALPR to control vehicle access to Makkah during Pilgrimage seasons: authorised vehicles carry passive tags, and ALPR identifies vehicles without tags [4]. Chisowa built a two-factor authentication system for vehicle parking at the University of Zambia that combines ANPR and RFID with five configurable states using OR and AND logic [5]. Widianto et al. developed an automatic parking system based on RFID and vehicle plate number recognition, using a camera and an Arduino Uno [6].

### 2.3 Review of Related Studies

Yaacob et al. applied image-processing-based plate recognition to monitor vehicle entry and exit at a university campus gate, to work alongside existing access cards and gate remotes. They report 91.58% detection accuracy, a 91% segmentation rate and 80% recognition accuracy [1]. Liew studied plate recognition with a moving camera on Android, using Sobel edge detection and morphology to find the plate and a CNN or feed-forward network to classify each character. The CNN performed better; the source gives no accuracy figures [2]. Mohandes et al. tested their system over two pilgrimage seasons. The RFID subsystem identified all passing vehicles at speeds up to 100 km/h, and ALPR reached 94% recognition for vehicles without tags [4]. Chisowa's survey at the University of Zambia found difficulty finding parking, car theft and manual access control, and most respondents recommended an electronic system; the prototype was built with Arduino and no quantitative performance results are reported [5].

### 2.4 Comparison of Existing Approaches

| Work | Method | Reported result | Limitation relevant here |
| --- | --- | --- | --- |
| Yaacob et al., 2021 [1] | Image processing, campus gate | 91.58% detection, 80% recognition | Plate only; no tag check |
| Liew, 2019 [2] | Sobel + morphology, character CNN, Android | Not stated | Moving-camera setting; no tag check |
| Mohandes et al., 2016 [4] | RFID plus ALPR, Makkah access control | RFID: all vehicles to 100 km/h; ALPR: 94% on untagged vehicles | Tags issued per authorised vehicle; ALPR used for untagged vehicles |
| Chisowa, 2019 [5] | ANPR plus RFID, two-factor, Arduino prototype | No quantitative results reported | Parking-space control; prototype only |
| Widianto et al., 2017 [6] | RFID plus plate recognition, Arduino Uno | Not stated in the source reviewed | Parking system |
| SVIAMS | YOLOv8n + LPRNet on a Pi, reusable RFID tag pool, handheld | 91.7% reader exact match, about 93 to 94% end to end (dataset splits) | Not yet validated on live Pi-camera images |

The figures are not directly comparable: the studies use different datasets and different definitions of accuracy. SVIAMS reports exact match, meaning every character is correct.

### 2.5 Identified Research Gap

Systems that combine RFID with plate recognition already exist [4]-[6], so the gap is not the pairing itself. Among the studies reviewed here, none describes a handheld, battery-powered unit used by a gateman, a pool of reusable tags issued at entry and returned at exit, or a plate model trained on Nigerian plates and run on a single-board computer. SVIAMS addresses that combination, with a guard-in-the-loop design for uncertain reads. The review covers a small number of sources and is not exhaustive.

## 3. Methodology

### 3.1 Research Design

The work followed a design-and-build approach. The design started from a senior group's formal proposal, changed form factor and components on the supervisor's direction, and was built and tested in stages: hardware bring-up, software, model training and deployment, then integration.

### 3.2 System Requirements and Specifications

- Photograph a plate and read its text on the device.
- Read an RFID tag and bind it to the plate at entry.
- At exit, check the tag and the plate against the entry record.
- Let the gateman correct a low-confidence read or override a result, with both logged.
- Provide a touchscreen interface with a live camera preview.
- Let an administrator manage tags, search visits and export records.
- Run from a battery.

The design moved through several decisions. Both ANPR and RFID are used, not either alone. Reusable physical tags are assigned at entry and returned at exit, following the senior group's proposal, instead of permanent per-vehicle cards. The form factor moved from a fixed toll-gate style unit to a handheld, POS-style device. There is no gate actuation. A live touchscreen preview replaced an earlier ultrasonic-trigger idea. The supervisor required an interactive system, and a senior advised designing the battery management properly instead of using raw cells.

### 3.3 System Architecture

A single Raspberry Pi handles the camera, the plate model, RFID, the display and the local database. The kiosk application on the touchscreen is the gateman's interface, and an admin website on the same unit manages tags and visit records.

Other designs were researched and not adopted: ESP32-CAM ANPR projects (including cloud-based OCR), an RFID-based ESP32 smart parking project, and a hybrid ESP32 plus Pi design with a miniature barrier gate.

### 3.4 Hardware Design

| Part | Detail |
| --- | --- |
| Computer | Raspberry Pi 4B, 2 GB |
| Camera | Raspberry Pi 5 MP CSI camera (OV5647 sensor) |
| Display | 3.5 inch KeDei HDLCD (KD0350AV02): HDMI video with SPI resistive touch (ADS7846 controller) |
| RFID | MFRC522 (RC522) reader on SPI1, powered at 3.3 V |
| Tags | 10 tags: white IC cards and blue key fobs |
| Battery | 2S pack of MOTOMA LCR18650 2000 mAh cells with an 8 A 2S BMS |
| Power conversion | XL4015 buck converter set to 5.15 V, 2.5 to 3 A fuse, rocker switch, cut USB-C cable into the Pi |
| Charging | Charging module outputting about 8.4 V into the BMS charge pads |
| Enclosure | 3D-printed, designed in SolidWorks |

The display occupies Pi header pins 1 to 4 and 19 to 26, so the RC522 was moved to SPI1 (overlay `spi1-1cs`): SDA to pin 12, SCK to 40, MOSI to 38, MISO to 35, RST to 29, 3.3 V to pin 17 and GND to pin 14. The display's touch is read over SPI0 with the `ads7846` overlay.

The enclosure follows the form in the proposal's CAD figures: a POS-style slab with the screen on top and a rounded grip at the rear. The Pi sits on the display header, the RFID board sits under a thin skin below the display, and the battery, BMS and buck converter sit in the rear bulge. The camera is on the underside, with a button near the grip and a power switch. It is designed as hollow shells with screws or snap clips, and printing is arranged through the department (budget about ₦30,000).

### 3.5 Software Design

The Pi runs Raspberry Pi OS with the labwc Wayland compositor. All code is Python, in a virtual environment under the project folder.

**Kiosk application (PyQt5).** A fullscreen touch interface with a live camera preview, entry and exit modes, a dashboard, an on-screen keypad for manual plate entry, a result page, a tag registration screen (tap a new tag to register it) and a power menu (Shutdown, Reboot, Close app, Cancel). Old records are purged automatically on a timer, so data is kept for a limited period.

**Admin website (Flask).** It runs as a systemd service on port 5000 with HTTP basic authentication, and the password is read from an environment variable. Its pages are Tags (add, delete, mark lost or available; issued tags cannot be deleted), Visits (search by plate or tag, filter by date or overrides, force exit), Events (log) and Export (CSV by date range). It uses a green school-portal theme with sidebar navigation, card layout and status badges for inside, override, lost and issued.

### 3.6 System Development / Implementation

Development proceeded in stages: bring-up of the display, touch and RFID reader; the kiosk application; the admin website; then model training and deployment. At start-up, the labwc autostart file rotates the display 90 degrees, waits 8 seconds, sets the Wayland environment variables and launches the kiosk application, with output appended to a log file.

Problems met and how they were solved:

- **Display and touch.** The unit is an HDMI display with SPI touch, not an SPI-only display. Touch worked after using the `ads7846` overlay, rotating the screen with `wlr-randr`, and adding a libinput calibration matrix combining rotation with offset and scale corrections measured from corner taps. The driver ignored range parameters, so calibration was placed in the udev rule. A later offset on the on-screen keyboard was corrected by adjusting the matrix offset.
- **RFID header conflict.** The display occupies the header pins the RC522 would normally use, so the reader was moved to SPI1.
- **RFID silent after boot.** From autostart the reader opened but returned nothing for a while, though it worked when run by hand. The cause was reader state at start-up. The fix creates the reader lazily and re-initialises it every 3 seconds until the first successful read, then every 30 seconds. The first read after boot can take a second or two.
- **Camera access.** Pipewire and wireplumber held the camera device nodes and were disabled, which also disables audio, not needed by the kiosk.
- **Autostart reliability.** A delay, explicit Wayland environment variables and a log file were added.

### 3.7 Algorithms and Workflow

**Entry.** The gateman captures the plate. The recogniser returns the plate text and a confidence, and the app then polls the RFID reader. The plate and tag are logged together.

**Exit.** The tag is scanned and the plate must match the entry record. Matching accepts a difference of one character, to tolerate OCR slips. A read below the confidence threshold of 0.85 is shown to the gateman to review or correct. A guard override is possible, and overrides and guard edits are logged.

**Plate recognition pipeline.** A YOLOv8n detector finds the plate, the crop is widened by a margin of 0.12, and an LPRNet reader (under 160k parameters) reads the text. Both are exported to ONNX (detector 12.2 MB, reader 3.1 MB) and run on the Pi CPU. A first test of Tesseract alone on 13 full-vehicle photographs gave 0% exact matches because there was no plate detection or cropping stage, so the pipeline was rebuilt around a detector and a reader.

**Training.** Training ran on a Kaggle T4 GPU. The detector was fine-tuned from a pretrained YOLOv8n. The reader was pretrained on synthetic plates and then fine-tuned on real crops.

### 3.8 Testing and Evaluation Method

The detector is evaluated with mAP50 and mAP50-95, precision and recall on a held-out test split. The reader is evaluated on exact match, where every character must be correct, and on character accuracy. The full pipeline is evaluated end to end on the 72 test plates at crop margins from 0.10 to 0.15. A capture-saving step and a command-line test script were added so that failures on live images can be collected and analysed.

### 3.9 Data Collection and Analysis

- **Detector data:** 1,791 Nigerian vehicle images with plate boxes, compiled from four annotators' files in different formats, including flipped, blurred and low-light variants. The split is 1,404 / 198 / 189 for training, validation and test.
- **Reader data:** 720 verified standard-plate crops, split 565 / 83 / 72. Irregular and dealer plates were excluded.
- **Synthetic data:** 20,000 synthetic plates for reader pretraining.
- **Leakage control:** splits were made by a hash of the plate text, and verified to have no leakage. A corrections file tracks label fixes, including 51 mirrored images that were corrected.

## 4. Results

### 4.1 Prototype / System Implementation Results

The kiosk application, the admin website and the plate pipeline have been built and run on the Raspberry Pi 4B. The display, touch and RFID reader work after the fixes in Section 3.6, and the 3D enclosure has been fully designed. Printing and assembly of the enclosure, with ventilation for the charger and buck converter, are still to be completed.

### 4.2 Hardware Testing Results

**Touch and RFID.** The resistive touchscreen needs a firm press in some areas, and increasing the `xohms` parameter to 600 made touch worse and was reverted. After the start-up fix, the RFID reader reads reliably, with the first read after boot taking about one to two seconds.

**Power.** The battery pack does not yet power the Pi reliably. The first full assembly was covered and glued, and the battery would not power the system, so the charger was connected. The charging module overheated, the hot glue melted and smoke appeared; the Pi was not damaged. A plausible cause is a charger running near its current limit (about 3 A into a 2000 mAh pack) while also feeding the Pi, inside a sealed enclosure. After rework, the pack still browns out the Pi, and the BMS was observed not to output the full battery voltage. The next diagnostic steps are to read the Pi's throttle status for undervoltage and to measure the pack voltage at the BMS output and the buck output at the Pi end of the cable during boot. For demonstrations the Pi can be powered from a 5 V 3 A supply or a PD power bank set to 5 V.

### 4.3 Software Testing Results

The kiosk application and admin website were tested by running them on the unit during bring-up, and the problems found are listed in Section 3.6. No formal pass-fail test suite results have been recorded for the software.

### 4.4 Performance Evaluation

| Stage | Result |
| --- | --- |
| Detector (test split) | mAP50 0.995, mAP50-95 about 0.885, precision and recall 1.0 |
| Reader (test, 72 crops) | 91.7% exact match, 97.7% character accuracy; 6 of 72 wrong |
| End to end on PC (72 plates) | About 93 to 94% exact match at crop margins 0.10 to 0.15 |

Synthetic pretraining raised validation exact match from 80.7% (real data only) to 94.0%. An earlier version of the model, before the data fixes, reported 85% character accuracy and 58% full-plate match; the figures above supersede it.

Typical reader errors were dropped or swapped single characters, and look-alike characters such as B and 8. One read was completely wrong.

### 4.5 Tables, Graphs, Images and Measurements

| Measurement | Status |
| --- | --- |
| Detector and reader accuracy on dataset test splits | Measured (Section 4.4) |
| Plate accuracy on live Pi-camera photographs | Not yet measured systematically |
| RFID first read after boot | About 1 to 2 seconds, observed |
| Boot time, power draw, battery runtime | Not yet measured |

## 5. Discussion

### 5.1 Interpretation of Results

On the dataset test splits the pipeline reads about 93 to 94% of plates exactly. These numbers come from dataset images, not from the Pi camera. A real outdoor test reportedly performed worse than the dataset figures, and the likely cause is domain shift: glare, angle, distance, focus and exposure differ from the training images. This is the largest accuracy unknown in the project, and it is reported here as such.

### 5.2 System Performance Analysis

Three features limit the cost of a misread. A confidence threshold of 0.85 sends uncertain reads to the gateman. Fuzzy matching accepts a one-character difference at exit, which covers the dropped and swapped characters that dominate the reader's errors. A logged override lets the gateman decide a result, and every override and edit is recorded, so the decision can be audited. The reader's look-alike confusions (B and 8) suggest that the one-character tolerance is well matched to its failure mode, though a tolerance this loose also raises the chance of accepting a wrong vehicle, and that trade-off has not been measured.

### 5.3 Comparison with Previous Studies

Yaacob et al. report 80% plate recognition accuracy at a campus gate [1], and Mohandes et al. report 94% ALPR recognition on untagged vehicles [4]. SVIAMS's 91.7% reader exact match and 93 to 94% end-to-end figures are in the same range, but the datasets differ and SVIAMS's figures come from a held-out split of its own data, so they should not be read as a like-for-like win.

### 5.4 Strengths of the Developed System

- Two independent identifiers, a plate and a tag, are checked at exit.
- It is handheld and battery powered by design, with a live-preview touchscreen interface.
- The plate model is lightweight and runs on the Pi's CPU, and is trained on locally collected Nigerian plates.
- A guard override and manual correction keep a person in control, and are logged.
- The bill of materials is ₦285,338, well under the earlier proposal.

### 5.5 Challenges and Limitations

- Accuracy is validated on dataset splits, not yet on live camera conditions.
- The battery system is not yet reliable.
- The resistive touchscreen needs firm presses.
- The system logs and verifies but does not enforce access.
- Only standard Nigerian plates are supported.

## 6. Conclusion and Future Work

### 6.1 Conclusion

SVIAMS is a handheld unit that verifies that the vehicle leaving is the vehicle that entered, using its plate and a reusable RFID tag. The kiosk application, admin website and plate pipeline run on a Raspberry Pi 4B. On dataset test splits the YOLOv8n and LPRNet pipeline reaches about 93 to 94% exact match. The system keeps a person in control through a confidence threshold, fuzzy matching and a logged override. Two objectives remain open: accuracy on live Pi-camera images has not been measured systematically, and the battery supply does not yet power the Pi reliably.

### 6.2 Recommendations

- Collect Pi-camera plate photographs in realistic conditions (distance, angle, glare, night), report the true accuracy, and retrain if needed.
- Diagnose the battery brownout. If it cannot be resolved, adopt direct 5 V power and keep the battery as documented future work.
- Add safe shutdown or low-battery handling so that power loss does not corrupt the SD card, and keep a backup image of it.
- Change and secure the admin password, and keep the admin site on the local network.

### 6.3 Future Work

- Finish enclosure printing and assembly, with ventilation for the charger and buck converter.
- Mount the unit on a purpose-built trolley with a control button on the handle.
- Record boot time, RFID read time, power draw and battery runtime.

## End matter

### Acknowledgment

The authors thank the project supervisor, Dr. Mrs. Durodola, the Head of Department for guiding the direction of the project, and the annotators who compiled the plate dataset.

### References

[1] N. L. Yaacob, A. A. Alkahtani, F. M. Noman, A. W. M. Zuhdi, and D. Habeeb, "License plate recognition for campus auto-gate system," *Indonesian J. Elect. Eng. Comput. Sci.*, vol. 21, no. 1, pp. 128-136, 2021. [Online](https://irepository.uniten.edu.my/entities/publication/ba55b54f-ae69-4dad-b18b-6c4a3420571a/full)

[2] C. Liew, "Moving camera automatic number plate recognition using neural network in Android platform," M.S. thesis, Faculty of Computing and Informatics, Universiti Malaysia Sabah, 2019. [Online](https://eprints.ums.edu.my/25121/)

[3] N. Mufti and S. A. A. Shah, "Automatic number plate recognition: A detailed survey of relevant algorithms," *Sensors*, vol. 21, no. 9, p. 3028, 2021, doi: 10.3390/s21093028. [Online](https://pmc.ncbi.nlm.nih.gov/articles/PMC8123416)

[4] M. Mohandes, M. Deriche, H. Ahmadi, M. Kousa, and A. Balghonaim, "An intelligent system for vehicle access control using RFID and ALPR technologies," *Arab. J. Sci. Eng.*, vol. 41, no. 9, pp. 3521-3530, 2016, doi: 10.1007/s13369-016-2136-0. [Online](https://pure.kfupm.edu.sa/en/publications/an-intelligent-system-for-vehicle-access-control-using-rfid-and-a/)

[5] C. F. Chisowa, "Development of a two-factor authentication for vehicle parking space control based on automatic number plate recognition and radio frequency identification," thesis, The University of Zambia, 2019. [Online](https://dspace.unza.zm/items/3afd3934-8ccf-4906-819c-278bf4e6aaba)

[6] E. D. Widianto, H. M. Wijaya, and I. P. Windasari, "RFID based parking system and vehicle plate number image recognition," *Jurnal Teknologi dan Sistem Komputer*, Diponegoro University, 2017. [Online](https://libmast.utm.my/Record/doaj.art-ffbec0af528d4085b847eb74d08855fc)

### Appendices

**Appendix A: RC522 wiring (SPI1)**

| RC522 signal | Pi header pin |
| --- | --- |
| SDA | 12 |
| SCK | 40 |
| MOSI | 38 |
| MISO | 35 |
| RST | 29 |
| 3.3 V | 17 |
| GND | 14 |

Library call: MFRC522 with bus 1, device 0, pin_mode 10, pin_rst 29. Overlay: `spi1-1cs`. Display touch: `ads7846` overlay (cs=0, penirq=25, xohms=150).

**Appendix B: Component dimensions used for the enclosure (from datasheets)**

| Component | Dimensions (mm) |
| --- | --- |
| Raspberry Pi 4B | 85 x 56 |
| Camera | about 25 x 24 x 10 |
| Display | 56 x 85.5 |
| 18650 cell | 18 x 64.8 |
| 2S BMS | 41 x 16 x 3.5 |
| XL4015 converter | 51 x 26.3 x 14 |
| MFRC522 | 59.9 x 39.7 |
| Card | 85.5 x 54 |
| Key fob | 28 x 35.3 x 4 |

**Appendix C: Budget**

The agreed bill of materials totals ₦285,338, against ₦734,500 for the earlier proposal using a Raspberry Pi 5 and Camera Module 3. Enclosure printing through the department is budgeted at about ₦30,000.
