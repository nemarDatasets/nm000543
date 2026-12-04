[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000543-blue)](https://doi.org/10.82901/nemar.nm000543)

# TKRM-Fatigue: Multimodal Cognitive Fatigue Dataset

## What this dataset is

BIDS (raw) fNIRS, EEG dataset: TKRM-Fatigue: Multimodal Cognitive Fatigue Dataset. This deposit contains 22 participant(s); 22 SNIRF recording(s), 22 EEG recording(s); task(s): fatigue, pvtb, tloaddback. Source record: https://www.kaggle.com/datasets/jemmaknig/tkrm-fatigue-multimodal-cognitive-fatigue-dataset.
This dataset contains wearable physiological recordings, questionnaires, and task performance from healthy adults who completed a cognitive fatigue-induction task (TloadDback). Each session has a 5-minute rest before the task and a 5-minute rest after it, so the same signals can be compared before and after fatigue was induced. The task's effect was checked with subjective fatigue and sleepiness ratings and a brief vigilance test.

The dataset follows the Brain Imaging Data Structure (BIDS, version 1.11), with one documented departure (see [Departures from BIDS](#departures-from-bids)).

| | |
|---|---|
| **Participants** | Healthy adults: 19 with all sensors, and 3 with limitations |
| **Sessions** | One session per participant, in a laboratory |
| **Fatigue induction** | TloadDback, individually calibrated, about 16 minutes of task |
| **Recorded signals** | EEG, fNIRS (optical channels), optical pulse, skin conductance (EDA), surface EMG, movement (IMU) |
| **Questionnaires** | VAS-F (fatigue and energy), Stanford Sleepiness Scale, NASA-TLX |
| **Performance** | Brief Psychomotor Vigilance Task (PVT-B), before and after; TloadDback performance |
| **Labels** | Protocol phase (pre-task rest, task, post-task rest), in each participant's events file |
| **Quality** | Every recording in every phase is rated good, usable, or poor in the accompanying thesis |
| **Licence** | Creative Commons Attribution 4.0 International (CC BY 4.0) |
| **Version** | Kaggle Version 6 (Update 2026-11-05; upstream BIDS 1.0.0; see `CHANGES`) |

## Contents

- [Study protocol](#study-protocol)
- [Devices and signals](#devices-and-signals)
- [Folder structure](#folder-structure)
- [Files in each participant folder](#files-in-each-participant-folder)
- [Time, events and labels](#time-events-and-labels)
- [Questionnaires and performance](#questionnaires-and-performance)
- [Data quality](#data-quality)
- [Departures from BIDS](#departures-from-bids)
- [Getting started](#getting-started)
- [Citation, licence and contact](#citation-licence-and-contact)

## Study protocol

Each session followed the same order.

| Phase | What happened | Approximate duration |
|---|---|---|
| Setup | Consent confirmed, caffeine abstinence checked, sensors fitted | about 20 min |
| `rest_pre` | Rest, sitting still with eyes closed and hands on knees | 5 min |
| `vasf_pre`, `sss_pre` | VAS-F and Stanford Sleepiness Scale | a few minutes |
| `pvtb_pre` | PVT-B | 3 min |
| Training and pretest | TloadDback practice and calibration of each participant's stimulus time (not labelled as a phase) | about 15 min |
| `tloaddback` | TloadDback fatigue-induction task | 16 min of task, plus any breaks between blocks |
| `rest_post` | Rest, as before | 5 min |
| `vasf_post`, `sss_post`, `nasatlx` | VAS-F, Stanford Sleepiness Scale, NASA-TLX | a few minutes |
| `pvtb_post` | PVT-B | 3 min |

**Participants** were healthy adults aged 20 to 50 who confirmed, on a form before booking, that they met the inclusion and exclusion criteria and would not have caffeine for 12 hours before the session. Caffeine abstinence was checked again at the start of the session. Prior sleep and nicotine use were not recorded. Participants took part as unpaid volunteers. The 22 included participants were 15 men and 7 women, aged 20 to 42 years (mean 27.4, SD 6.5). `participants.tsv` gives each participant's age in years (`age`) and gender (`gender`: man or woman), as entered on the study application's start form, which offered two options, "Men" and "Women". `participants.json` defines every column and its categories.

**TloadDback** presents two interleaved streams: digits (press 2 for even, 3 for odd) and letters (press space when a letter matches the one before it). Each participant's stimulus display time was set in a pretest, starting at 1.3 s and shortening by 0.1 s after each success, so that the task was demanding for everyone. Participants could take a break between blocks, so the time from the start to the end of the task differs between participants.

**Session time of day:** 13 sessions were held in the morning and 9 in the afternoon, according to whether the pre-task rest started before or after 12:00. This is given per participant in `participants.tsv` (`session_time`).

## Devices and signals

| Modality | Device | Site | Folder | Format | Rate (nominal) |
|---|---|---|---|---|---|
| EEG, 4 channels (TP9, AF7, AF8, TP10) | Muse S Athena headband, recorded with Mind Monitor | Forehead and behind the ears | `eeg/` | BrainVision | 256 Hz |
| fNIRS optical channels (730 nm, 850 nm, red, ambient) | Muse S Athena headband | Forehead | `nirs/` | SNIRF | about 21 Hz |
| Head movement | Muse S Athena headband | Head | `motion/` | BIDS motion | about 17 Hz |
| Skin conductance (EDA) | Shimmer3 GSR+ Unit | Right foot | `eda/` | BIDS physio (`.tsv.gz`) | 512 Hz |
| Surface EMG | Shimmer3 EMG Unit | Right shoulder | `emg/` | BDF | 512 Hz |
| Movement (accelerometer, gyroscope, magnetometer) | Shimmer3 IMU Unit | Left ankle | `motion/` | BIDS motion | 512 Hz |
| Movement | Shimmer units' built-in sensors | Foot and shoulder | `motion/` | BIDS motion | 512 Hz |

The rates above are nominal. The rate each file actually delivered is given in its JSON sidecar. EEG and fNIRS samples are kept unchanged and in their original order, at the rate measured for that recording, so they are not interpolated. A dropout of more than 0.1 s is filled with missing values, which realigns the samples after it, and fNIRS samples that exactly repeat one of the previous 500 were removed, because the export can replay a stretch of samples. Their timing follows the phone timestamps to within about 0.8 s over a session, which suits comparisons between protocol phases but not precise event timing. Across the dataset, the Shimmer files delivered about 95 to 99% of 512 Hz, because of occasional dropped samples.

## Folder structure

```
tkrm-fatigue-multimodal-cognitive-fatigue-dataset/
|-- README.md, CHANGES, LICENSE
|-- dataset_description.json
|-- participants.tsv, participants.json
|-- task-fatigue_events.json      phase names used in every events file
|-- .bidsignore                   lists eda/
|
|-- phenotype/                    questionnaires, one row per participant
|   |-- vasf.tsv, vasf.json
|   |-- sss.tsv, sss.json
|   `-- nasatlx.tsv, nasatlx.json
|
|-- sub-P01/
|   |-- sub-P01_scans.tsv
|   |-- sub-P01_task-fatigue_events.tsv
|   |-- eeg/      headband EEG
|   |-- nirs/     headband optical channels (fNIRS)
|   |-- emg/      shoulder EMG
|   |-- eda/      foot skin conductance        (not a BIDS folder)
|   |-- motion/   ankle, head, foot and shoulder movement
|   `-- beh/      PVT-B and TloadDback
`-- sub-P02/ ..
```

## Files in each participant folder

File names below omit the `sub-P01_task-fatigue_` prefix.

| Folder | Files | Content |
|---|---|---|
| `eeg/` | `_eeg.vhdr`, `.vmrk`, `.eeg`, `_eeg.json`, `_channels.tsv` | Four EEG channels and the auxiliary channels. The `.vmrk` file marks dropouts (`BAD_gap`) and the headband's blink and jaw-clench detections |
| `nirs/` | `_nirs.snirf`, `_nirs.json`, `_channels.tsv`, `_optodes.tsv`, `_coordsystem.json` | Sixteen optical channels at four detector positions: 730 nm and 850 nm as fNIRS channels, red and ambient light as additional channels |
| `emg/` | `_emg.bdf`, `_emg.json`, `_channels.tsv` | Surface EMG |
| `eda/` | `_recording-eda_physio.tsv.gz`, `.json` | Skin conductance |
| `motion/` | `_tracksys-ankle_motion.tsv`, `_motion.json`, `_channels.tsv`; likewise `head`, `foot`, `shoulder` | Accelerometer, gyroscope, and magnetometer where recorded, one table per sensor location |
| `beh/` | `task-pvtb_acq-pre_beh.tsv`, `task-pvtb_acq-post_beh.tsv` | PVT-B, one row per stimulus |
| `beh/` | `task-tloaddback_acq-blocks_beh.tsv`, `task-tloaddback_acq-trials_beh.tsv` | TloadDback performance per block and per trial |

Every data file has a JSON sidecar giving the device, sampling rate, channels, units, and placement. In BIDS, `beh` is the short name for behavioural data: these files hold what participants did, not signals recorded from the body.

## Time, events and labels

- **Session time.** Every time in the dataset is in seconds from the start of the pre-task rest (t = 0). Absolute dates and clock times are removed.
- **Trimming.** Every continuous recording is trimmed to run from the start of the pre-task rest to the end of the post-task rest, so all of a participant's recordings cover the same interval. The offset of each recording's first sample from t = 0 is given in `sub-XX_scans.tsv` and in its JSON sidecar.
- **Events.** `sub-XX_task-fatigue_events.tsv` gives the onset and duration of each protocol phase: `rest_pre`, `vasf_pre`, `sss_pre`, `pvtb_pre`, `tloaddback`, `rest_post`, `vasf_post`, `sss_post`, `nasatlx`, `pvtb_post`. The post-task questionnaires and PVT-B come after the post-task rest, so their events fall after the end of the continuous recordings.
- **Blinks and jaw clenches.** The same events file lists every blink and jaw clench detected by the headband during the recording, as `blink` and `jaw_clench` with a duration of 0. These are the headband's own detections, as exported by Mind Monitor, and were not checked against the EEG. Each is placed on the EEG sample written just before it in the export, and the same markers are in the EEG `.vmrk` file, so they load with the EEG in tools such as MNE.
- **Labels.** The dataset is labelled by protocol phase: the pre-task rest is the pre-induction state, the task is the induction period, and the post-task rest is the post-induction state. The labels are the phase names in the events file. They are not stored as a column in the recordings.
- **Rest markers.** Rest boundaries come from markers saved by the study application. Two pre-task rests were corrected, and the corrected times are the ones in this dataset. P21's first 30 s were removed, because the marker was started before the rest began.

## Questionnaires and performance

- **`phenotype/`** holds one table per questionnaire (`vasf.tsv`, `sss.tsv`, `nasatlx.tsv`). Each has one row per participant and separate columns for the pre-task and post-task administrations. The JSON file next to each table describes every column and how the summary scores are calculated. The VAS-F gives a fatigue and an energy subscale.
- **`beh/`** holds the PVT-B trial files and the TloadDback block and trial files.

The PVT-B counts a response as a lapse when it is slower than 355 ms, the threshold for the brief version.

## Data quality

Every recording in every phase was rated good, usable, or poor. The rules and the ratings are reported in the thesis that describes this dataset, and are not part of the dataset.

Good and usable both mean the phase meets the criterion for analysis. For EEG, fNIRS and the cardiac signal, the criteria come from published sources. Where no published level existed, the level used is this study's own, and it is marked as such.

## Departures from BIDS

- **`eda/` folder.** BIDS has no folder for electrodermal activity and would store it as a physiological recording inside `beh/`. Because skin conductance is one of the main signals here, it has its own `eda/` folder. The file inside uses the BIDS name and format for a physiological recording unchanged, so it can be moved into `beh/` without changes. `eda/` is listed in `.bidsignore`, so BIDS tools skip it.
- **Acquisition labels.** Within BIDS, but worth knowing: `acq-pre` and `acq-post` mark the before and after administrations of the same test in one session.

## Getting started

In Python, the recordings can be read with [MNE-Python](https://mne.tools) and the tables with pandas:

```python
import mne
import pandas as pd

raw = mne.io.read_raw_brainvision("sub-P01/eeg/sub-P01_task-fatigue_eeg.vhdr", preload=True)
events = pd.read_csv("sub-P01/sub-P01_task-fatigue_events.tsv", sep="	")

rest = events[events["trial_type"] == "rest_pre"].iloc[0]
pre_task_rest = raw.copy.crop(rest["onset"], rest["onset"] + rest["duration"])
```

Use `mne.io.read_raw_snirf` for `nirs/` and `mne.io.read_raw_bdf` for `emg/`. The motion and skin conductance tables have no header row, so their columns are listed in the JSON file beside them.

Two things to check before an analysis:

- `participants.tsv` lists the data folders for each participant, because not every participant has every sensor.
- A recording's first sample falls just after t = 0, and the exact offset is given in the participant's `_scans.tsv` file.

## Citation, licence and contact

**How to cite:** if you use this dataset, please cite both the dataset and the thesis that describes it, and give the version you used.

> Manchester, R. (2026). *TKRM-Fatigue: Multimodal Cognitive Fatigue Dataset* (Version 1.0.0 [Kaggle Version 6, Update 2026-11-05]) [Data set]. Kaggle. https://www.kaggle.com/datasets/jemmaknig/tkrm-fatigue-multimodal-cognitive-fatigue-dataset (DOI: https://doi.org/10.34740/kaggle/ds/12882200)

> Manchester, R. (2026). *Measuring Cognitive Fatigue with Multimodal Wearables* [Master's thesis, University of Waikato].

**Source attribution and mirrored revision:** The upstream Kaggle dataset page's suggested citation (above) and MSc thesis credit Ryan Manchester (`creatorName` on Kaggle), while the Kaggle host account is Jemma König (`jemmaknig`) and the registered DataCite DOI `10.34740/kaggle/ds/12882200` lists four creators: Jemma König, Ryan Manchester, Mitchell Head, and Mahonri Owen. Both credits are preserved here. This deposit mirrors **Kaggle Version 6** (`Update 2026-11-05`, `lastUpdated: 2026-11-05T10:07:01Z`; retrieved `2026-11-27T17:51:46Z`, 5,226,690,497 bytes compressed, unpacked upstream directory `tkrm-fatigue-dataset_2026-11-02`, whose upstream `dataset_description.json` carried internal BIDS `Version: 1.0.0`).

**Licence:** Creative Commons Attribution 4.0 International (CC BY 4.0). You may share and adapt the data for any purpose, provided you give appropriate credit, as set out in the `LICENSE` file.

**No re-identification:** do not attempt to identify any participant, alone or by linking this dataset with other information. This was a condition set out in the ethics application for the study.

**Ethics:** the study was reviewed by the Human Research Ethics Committee of the University of Waikato (application HREC_#103). Participants gave informed consent, and the data are anonymised.

**Versions:** changes after release are published as new versions of this Kaggle dataset and listed in `CHANGES`. Please cite the version you used.

**Contact:** Ryan Manchester

**Task software:** the study application that ran the questionnaires, the PVT-B, the rests and TloadDback is at https://github.com/RyanJManchester/tkrm-study-application. Its TloadDback task is built on [tloaddback](https://github.com/turtleeverywhere/tloaddback) by turtleeverywhere, which is based on the original implementation by Borragán, Slama and Peigneux (2013).

## Citation and contact

Ryan Manchester (suggested citation) / Jemma König, Ryan Manchester, Mitchell Head, Mahonri Owen (DataCite DOI 10.34740/kaggle/ds/12882200). "TKRM-Fatigue: Multimodal Cognitive Fatigue Dataset" (Kaggle Version 6, Update 2026-11-05; https://www.kaggle.com/datasets/jemmaknig/tkrm-fatigue-multimodal-cognitive-fatigue-dataset). This deposit is a signal-identical BIDS conversion of that release with the documented header/scan sanitization.

## Licence and ethics status (2026-12-02)

- Licence recorded for this deposit: CC-BY-4.0. (verified open license matching the upstream source record).
- Ethics approvals recorded in dataset_description.json: The study was reviewed by the Human Research Ethics Committee of the University of Waikato (application HREC_#103). Participants gave informed consent, and the data are anonymised. (README.md).

## At a glance

- 22 participant(s); 22 SNIRF recording(s); task(s): fatigue, pvtb, tloaddback; device (sidecar): InteraXon Muse S Athena; sampling 21.453691 Hz (signal-identical BIDS conversion).

## Conversion

Converted to SNIRF (`.snirf`), BIDS EEG (`DatasetType`: `raw`) using dataset_build without altering the underlying signal values. Sidecar sampling frequency: 21.453691 Hz.
