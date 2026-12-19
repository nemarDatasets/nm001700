[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001700-blue)](https://doi.org/10.82901/nemar.nm001700)

# EmoKey Moments Muse EEG Dataset (EKM-ED): A Comprehensive Collection of Muse S EEG Data and Key Emotional Moments

Raw (not preprocessed) 4-channel dry-electrode Muse S EEG (TP9, AF7, AF8, TP10) from 47 participants watching four emotion-eliciting film clips (anger, fear, happiness, sadness); 180 continuous recordings, 14.23 h in total (measured from the data: samples / 256 Hz).

## Source
BIDS conversion of Zenodo record https://doi.org/10.5281/zenodo.8431451 (version-specific DOI, record version 1.0) by Francisco M. Garcia-Moreno and Marta Badenes-Sastre (Universidad de Granada). Licence: CC-BY-4.0 (as stated on the Zenodo record); the LICENSE file holds the CC-BY-4.0 legal code.

## What was converted
- Converted: the `muse_wearable_data/raw` recordings, i.e. the `RAW_TP9`, `RAW_AF7`, `RAW_AF8`, `RAW_TP10` columns of the Mind Monitor CSV files (rows of the 256 Hz raw stream; upstream states the device recorded at 256 Hz), written as BrainVision float32. 47 participants x 4 clips = 188 upstream recordings; 180 are included.
- Omitted for non-finite sample values (NaN/Inf) in the raw columns, left out rather than altered: participant 12 sadness, participant 25 fear, participant 25 happiness, participant 159 fear, participant 159 happiness, participant 159 sadness, participant 160 fear, participant 160 sadness.
- Not converted: the upstream `preprocessed` folders (clean and unclean signals downsampled to 128 Hz), the Mind Monitor band-power, accelerometer, gyroscope, headband-contact, battery columns, the questionnaires (Spanish, include participant demographics and free text) and the key-moment timestamp files. They remain available at the Zenodo record.
- The 'order.txt' of each participant is kept as `video_order` in participants.tsv.

## Labels
Participant `sub-NNN` is the upstream numeric participant ID (folder name) zero-padded to three digits. Task labels come from the upstream file names: anger, fear, happiness, sadness (films American History X, Scream, Alive, Cry Freedom per the Zenodo description; each recording is one clip).

## Channels, units, events
- Channels: TP9, AF7, AF8, TP10 (EEG). Units are `n/a` because the source does not document the physical unit of the RAW columns. Reference, filters and line frequency are `n/a` (not documented upstream).
- Events (`*_events.tsv`) come from the `Elements` column of the Mind Monitor file, with onset relative to the first sample of the recording: `blink` and `jaw_clench` are Mind Monitor/Muse detected elements; `marker_1` and `marker_2` are Mind Monitor marker buttons. The meaning of the markers is not documented upstream. Absolute acquisition dates and times were not retained.

## Ethics
The Zenodo record states: "This endeavor has received the green light from the Ethics Committee at the University of Granada, documented under the reference: 2100/CEIH/2021." "The ethical consent for this dataset was provided by La Comisión de Ética en Investigación de la Universidad de Granada, as documented in the approval titled: 'DETECCIÓN AUTOMÁTICA DE LAS EMOCIONES BÁSICAS Y SU INFLUENCIA EN LA TOMA DE DECISIONES MEDIANTE WEARABLES Y MACHINE LEARNING' registered under 2100/CEIH/2021." (the two sentences, joined with a space, are in `EthicsApprovals`).
