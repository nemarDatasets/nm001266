[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001266-blue)](https://doi.org/10.82901/nemar.nm001266)

# EEG files - Mu Suppression experiment

## Overview
This BIDS dataset contains raw continuous scalp EEG, EOG, and EMG recordings from 65 human adult participants (38.51 hours total, 65 recordings) collected for the Registered Report by Hobson & Bishop (2016), *Mu suppression - A good measure of the human mirror neuron system?* (*Cortex*, 82, 290-310, https://doi.org/10.1016/j.cortex.2016.03.019).

## Source and Scope
- **Upstream record:** Harvard Dataverse `doi:10.7910/DVN/HMPGYN` (Version 3.0, https://doi.org/10.7910/DVN/HMPGYN), deposited by Hannah Hobson under CC0-1.0.
- **Scope:** All 65 raw Neuroscan `.cnt` files in Version 3.0 of the Dataverse record were converted to lossless float32 BrainVision format (`.vhdr`/`.vmrk`/`.eeg`). As documented by the author on Dataverse, these 65 files include the 61 participants retained in the published Cortex analyses plus 4 participants who did not retain over 16 trials per condition. Original `.cnt` files are omitted from this release tree and remain linked via the upstream DOI. Analysis scripts and video stimuli are hosted separately by the authors on OSF.

## Experimental Design and Recording
- **Task (`task-musuppression`):** Participants viewed videos of hand movements (hand manipulating a pencil, hand performing the same movements without an object) and non-biological kaleidoscope control videos, plus resting and own hand movement conditions.
- **Hardware and Channels:** Recorded continuously at 1000 Hz using a Compumedics Neuroscan NuAmps system with no online filters applied at the recording stage (per Hobson & Bishop, 2016, Section 2.4). Each recording contains 40 channels: 32 EEG channels (10-20 scalp sites plus `A1`/`A2` mastoids), 4 EOG channels (`HEOL`, `HEOR`, `VEOU`, `VEOL`), and 4 forearm EMG channels (`EMG UL`, `EMG LL`, `EMG UR`, `EMG LR`).
- **Events:** Trigger markers were extracted directly from each Neuroscan `.cnt` event table (61 distinct numeric codes across the dataset) and stored in `*_events.tsv` with `trial_type` formatted as `trigger_<code>`. The Dataverse deposit does not include a trigger-code lookup table; raw numeric codes are preserved unchanged without invented condition labels.

## Conversion and Privacy
- Converted from Neuroscan Version 3.0 32-bit `.cnt` files to BIDS 1.10.0 BrainVision float32 format without filtering, downsampling, or re-referencing, applying exact per-channel Neuroscan calibration (`(raw - baseline) * sensitivity * calib / 204.8` in microvolts, converted to Volts).
- Recording dates and times were cleared (`meas_date` omitted, BrainVision `New Segment` timestamps cleared) for privacy compliance.

## Ethics
The study received approval from the ethics committee at the University of Oxford (Medical Sciences Interdisciplinary Research Ethics Committee Code: C1-2013-190).

## License
CC0-1.0 (Public Domain Dedication), matching Harvard Dataverse `doi:10.7910/DVN/HMPGYN` Version 3.0.
