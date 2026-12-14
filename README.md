[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001411-blue)](https://doi.org/10.82901/nemar.nm001411)

# EEG-fMRI Dataset for A Whole-Brain EEG-Informed fMRI Analysis Across Multiple Motor Conditions

Only MR-artifact-corrected BrainVision scalp EEG is included; no fMRI data.

## Overview
This BIDS `derivative` electroencephalography (`EEG`) dataset contains all **51** MR-artifact-corrected continuous BrainVision (`.eeg`/`.vhdr`/`.vmrk`) scalp EEG recordings (**13.15 hours** header-measured duration; sampling rate: 250 Hz; channel counts: 64; **109021** event markers across `run-01`..`run-03` of `task-motorexecutionimagery`) from all **17** simultaneous EEG-fMRI participants (`sub-01`..`sub-17`) deposited in Carnegie Mellon University KiltHub record `29264621` (`10.1184/R1/29264621.v1`).

EEG was acquired at 5,000 Hz and the deposited preprocessed recordings are at 250 Hz.

During simultaneous 3T Siemens Magnetom Prisma fMRI and BrainAmp MR plus / BrainCap MR EEG acquisition, participants performed alternating 22-second motor task blocks (2-second text instruction cue followed by four 3-second trials interleaved with 2-second inter-trial intervals across right-hand, left-hand, and right-foot motor execution and motor imagery) and 16-second resting-state blocks. Upstream preprocessing in BrainVision Analyzer 2.3 removed MR gradient artifacts (GA) and ballistocardiogram (BCG) artifacts, applied 0.1-70 Hz bandpass and 60 Hz notch filtering, and resampled the continuous waveforms to 250 Hz.

## Participant Count Reconciliation
As documented in Bondi et al. (2025, https://doi.org/10.1016/j.neuroimage.2025.121311) and upstream `README.txt`, 37 healthy adults initially enrolled in pre-scan 1D BCI cursor-control screening (2 withdrew due to scheduling conflicts and 16 did not reach the 70% screening threshold), 19 progressed to the simultaneous EEG-fMRI session, and 2 were excluded before dataset release due to excessive head motion or incomplete protocol execution. All **17** participants included in the upstream KiltHub deposit (`Subject01`..`Subject17`, 3 runs each = 51 BrainVision recordings) are present 1:1 as `sub-01`..`sub-17`.

## Upstream Source Citation & Rights
- **Upstream title**: EEG-fMRI Dataset for A Whole-Brain EEG-Informed fMRI Analysis Across Multiple Motor Conditions
- **Upstream creators**: Elena Bondi, Yidan Ding, Bin He
- **Pinned dataset release**: DOI `10.1184/R1/29264621.v1`, Version `1` (https://kilthub.cmu.edu/articles/dataset/EEG-fMRI_Dataset_for_A_Whole-Brain_EEG-Informed_fMRI_Analysis_Across_Multiple_Motor_Conditions/29264621/1)
- **Primary publication**: Bondi, E., Ding, Y., Zhang, Y., Maggioni, E., & He, B. (2025). *Investigating the Neurovascular Coupling Across Multiple Motor Execution and Imagery Conditions: A Whole-Brain EEG-Informed fMRI Analysis*. NeuroImage, 121311. https://doi.org/10.1016/j.neuroimage.2025.121311
- **License**: Creative Commons Attribution-NonCommercial 4.0 International (`CC-BY-NC-4.0`)

## What Was Converted vs. Omitted
- **Converted**: All **51** BrainVision EEG recordings (`preprocessed_eeg.zip`, `sub-01`..`sub-17`, 3 runs per participant, `13.15 h`) with anonymized `.vhdr` comments and `.vmrk` acquisition segment timestamps (`19000101000000000000`), full BIDS `*_channels.tsv`, `*_eeg.json`, `*_events.tsv` (`109021` stimulus, scanner-trigger `R128`, BCG `R`-peak, and `Bad Interval` annotations) + `task-motorexecutionimagery_events.json`, `participants.tsv`, and 4-file regular-Git `derivatives/neuralreport/` QC summary.
- **Omitted**: Preprocessed 4D NIfTI fMRI volumes and motion-parameter text files (`preprocessed_fmri.zip`, 24.12 GB), AAL3 sensorimotor ROI masks (`atlas.zip`, 7 KB), and outer `.zip` containers (out of NEMAR electrophysiology scope; available at `10.1184/R1/29264621.v1`).

## Ethics Approval
Verbatim from Bondi, Ding, Zhang, Maggioni, & He (2025, https://doi.org/10.1016/j.neuroimage.2025.121311):
> "Thirty-seven healthy, able-bodied participants were recruited for this study, each providing written informed consent under a protocol approved by the Institutional Review Board of Carnegie Mellon University (protocol number: STUDY2017_00000548)."
