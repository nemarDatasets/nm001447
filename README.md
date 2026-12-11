# Visual-Scene and Auditory-Linguistic N400 Study: Raw BrainVision Scalp EEG Recordings

## Overview
This BIDS `raw` electroencephalography (`EEG`) dataset contains all **80** unprocessed continuous BrainVision (`.eeg`/`.vhdr`/`.vmrk`) scalp EEG recordings (**37.40 hours** header-measured duration; sampling rates: 1000 Hz; channel counts: 62, 64; **54673** marker events across `task-sentence` (40 runs), `task-visualscene` (40 runs)) from all **40** participants in the visual-scene and auditory-linguistic N300/N400 semantic consistency study by Draschkow, Heikel, Võ, Fiebach, and Sassenhagen (2018).

## Upstream Source Citation & Rights
- **Upstream title**: Electroencephalography dataset from a visual-scene and auditory-linguistic N400 study
- **Upstream creators**: Draschkow, Dejan, Heikel, Edvard, Võ, Melissa L.-H., Fiebach, Christian J., Sassenhagen, Jona
- **Pinned dataset release**: DOI `10.5281/zenodo.1421347`, Version `1` (https://zenodo.org/records/1421347)
- **Primary publication**: Draschkow, D., Heikel, E., Võ, M. L.-H., Fiebach, C. J., & Sassenhagen, J. (2018). *No evidence from MVPA for different processes underlying the N300 and N400*. Neuropsychologia, 120, 9-17. https://doi.org/10.1016/j.neuropsychologia.2018.09.016
- **License**: Creative Commons Attribution 4.0 International (`CC-BY-4.0`)

## What Was Converted vs. Omitted
- **Converted**: All **80** raw BrainVision recordings (`n3n4/unprocessed/*`, `37.40 h`) across all **40** participants (anonymized sequentially to `sub-01` through `sub-40` with no crosswalk table retained, `.vhdr` comments and `.vmrk` `New Segment` timestamps anonymized to `19000101000000000000`), BIDS `*_channels.tsv`, `*_eeg.json`, `*_events.tsv` (`54673` markers), `participants.tsv`, and 4-file regular-Git `derivatives/neuralreport/` QC summary.
- **Omitted**: Precomputed epoched/ICA MNE `.fif` derivative objects (n3n4/ar (40 precomputed epoched/ICA/auxiliary files), n3n4/csv (1 precomputed epoched/ICA/auxiliary files), n3n4/epo (80 precomputed epoched/ICA/auxiliary files), n3n4/eve (80 precomputed epoched/ICA/auxiliary files), n3n4/ica (81 precomputed epoched/ICA/auxiliary files), n3n4/misc (1 precomputed epoched/ICA/auxiliary files), n3n4/raw (80 precomputed epoched/ICA/auxiliary files)) and the outer `n400Data.zip` archive container, which remain available at `10.5281/zenodo.1421347` (https://zenodo.org/records/1421347).

## Ethics Approval
Consult the primary study publication (https://doi.org/10.1016/j.neuropsychologia.2018.09.016) for institutional ethics details.
