[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001447-blue)](https://doi.org/10.82901/nemar.nm001447)

# Electroencephalography Dataset From A Visual-Scene And Auditory-Linguistic N400 Study

## Overview
This BIDS `raw` electroencephalography (`EEG`) dataset contains all **80** unprocessed continuous BrainVision (`.eeg`/`.vhdr`/`.vmrk`) scalp EEG recordings (**37.40 hours** header-measured duration; sampling rates: 1000 Hz; channel counts: 62 (60 EEG + 2 EOG) and 64 (62 EEG + 2 EOG); **54673** marker events across `task-sentence` (40 runs), `task-visualscene` (40 runs)) from all **40** participants in the visual-scene and auditory-linguistic N300/N400 semantic consistency study by Draschkow, Heikel, Võ, Fiebach, and Sassenhagen (2018).

## Upstream Source Citation & Rights
- **Upstream title**: Electroencephalography dataset from a visual-scene and auditory-linguistic N400 study
- **Upstream creators**: Draschkow, Dejan, Heikel, Edvard, Võ, Melissa L.-H., Fiebach, Christian J., Sassenhagen, Jona
- **Pinned dataset release**: DOI `10.5281/zenodo.1421347`, Version `1` (https://zenodo.org/records/1421347)
- **Primary publication**: Draschkow, D., Heikel, E., Võ, M. L.-H., Fiebach, C. J., & Sassenhagen, J. (2018). *No evidence from MVPA for different processes underlying the N300 and N400*. Neuropsychologia, 120, 9-17. https://doi.org/10.1016/j.neuropsychologia.2018.09.016
- **License**: Creative Commons Attribution 4.0 International (`CC-BY-4.0`)

## What Was Converted vs. Omitted
- **Converted**: All **80** raw BrainVision recordings (`n3n4/unprocessed/*`, `37.40 h`) across all **40** participants (anonymized sequentially to `sub-01` through `sub-40` with no crosswalk table retained, `.vhdr` comments and `.vmrk` `New Segment` timestamps anonymized to `19000101000000000000`), BIDS `*_channels.tsv`, `*_eeg.json`, `*_events.tsv` (`54673` markers), `participants.tsv`, and 4-file regular-Git `derivatives/neuralreport/` QC summary.
- **Omitted**: Precomputed epoched/ICA MNE `.fif` derivative objects (n3n4/ar (40 precomputed epoched/ICA/auxiliary files), n3n4/csv (1 precomputed epoched/ICA/auxiliary files), n3n4/epo (80 precomputed epoched/ICA/auxiliary files), n3n4/eve (80 precomputed epoched/ICA/auxiliary files), n3n4/ica (81 precomputed epoched/ICA/auxiliary files), n3n4/misc (1 precomputed epoched/ICA/auxiliary files), n3n4/raw (80 precomputed epoched/ICA/auxiliary files)) and the outer `n400Data.zip` archive container, which remain available at `10.5281/zenodo.1421347` (https://zenodo.org/records/1421347).

## Directory layout
```
.
├── dataset_description.json
├── README.md
├── CHANGES
├── LICENSE
├── participants.tsv
├── task-sentence_events.json
├── task-visualscene_events.json
├── sub-01/ … sub-40/
│   └── eeg/
│       ├── sub-XX_task-sentence_eeg.{vhdr,vmrk,eeg,json}
│       ├── sub-XX_task-sentence_channels.tsv
│       ├── sub-XX_task-sentence_events.tsv
│       ├── sub-XX_task-visualscene_eeg.{vhdr,vmrk,eeg,json}
│       ├── sub-XX_task-visualscene_channels.tsv
│       └── sub-XX_task-visualscene_events.tsv
└── derivatives/
    └── neuralreport/
        ├── README.md
        ├── dataset_description.json
        ├── report.html
        └── summary.json
```
The `.eeg` and `.vhdr` files are git-annex content links.

## Ethics Approval
All participants were volunteers receiving course credit or financial compensation and had given informed consent according to protocols approved by the local ethics committee (Draschkow et al., 2018, *Neuropsychologia*, https://doi.org/10.1016/j.neuropsychologia.2018.09.016; PsyArXiv preprint https://doi.org/10.31234/osf.io/gjtda).
