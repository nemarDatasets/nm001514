[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001514-blue)](https://doi.org/10.82901/nemar.nm001514)

# Left-handers activate more bilaterally than right-handers during a simple motor task: a cross-sectional fNIRS study

fNIRS motor cortex lateralization during simple and complex hand tasks in left- and right-handers (Bonnal et al. 2025).

[![Paper DOI](https://img.shields.io/badge/Paper%20DOI-10.1016%2Fj.neuroimage.2025.121578-blue)](https://doi.org/10.1016/j.neuroimage.2025.121578)

NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.

## Original description (repository metadata, shortened)

This repository contains all the data and code needed to reproduce the analyses and figures from the study on hemodynamic lateralization measured by fNIRS during hand motor tasks in left-handed and right-handed individuals. The repository contains raw .nirs files for the 25 right-handed and 25 [...]


## Citation and contact

Bonnal, Julien. "Left-handers activate more bilaterally than right-handers during a simple motor task: a cross-sectional fNIRS study". https://zenodo.org/doi/10.5281/zenodo.17308190. This deposit is a preserving BIDS structure BIDS conversion of that release.

## Source

- Repository: zenodo (zenodo:17308190)
- Dataset DOI: https://doi.org/10.5281/zenodo.17308191
- URL: https://zenodo.org/doi/10.5281/zenodo.17308190
- Authors (from the source dataset description; the repository account list differs): Bonnal, Julien
- Publication year: 2025
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)
- Associated paper: doi:10.1016/j.neuroimage.2025.121578 (Handedness and task demands modulate motor cortex lateralization: A cross-sectional fNIRS study) [dataset config (reviewed)]


## Licence and ethics status (2026-12-01)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: This study was approved by the Institutional Review Board CPP EST IV on 6th April 2022 (no. 2021-A03030–41).


## At a glance

- 49 participant(s); 49 SNIRF recording(s); task(s): motor; device (sidecar): Artinis Brite 24; sampling 50.0 Hz (conversion is preserving BIDS structure; details in Conversion below).
- 48 channels per recording (24 source-detector pairs x 2 wavelengths: 757 nm and 842 nm).

## Directory layout

```
.
├── README
├── CHANGES
├── LICENSE
├── dataset_description.json
├── participants.tsv              (49 rows: sub-D* = RH, sub-G* = LH)
├── participants.json
├── task-motor_events.json
├── sub-D01/ … sub-D30/           (25 right-handed participants; 5 IDs absent from this copy)
├── sub-G01/ … sub-G28/           (24 left-handed participants; 4 IDs absent from this copy)
│   └── nirs/
│       ├── sub-XX_task-motor_nirs.snirf
│       ├── sub-XX_task-motor_nirs.json
│       ├── sub-XX_task-motor_channels.tsv
│       ├── sub-XX_task-motor_events.tsv
│       ├── sub-XX_optodes.tsv
│       └── sub-XX_coordsystem.json
└── derivatives/
    └── neuralreport/             (automated QC summaries, see its README.md)
```

## Contents of this copy

- Recordings converted: 49 of 49 selected (nirs files in the release); subjects: 49; total duration: 19.674 h.
- fNIRS recording files found by the census, by format: {'nirs': 49}. Only the nirs files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'mat': 2, 'xlsx': 1}. They stay available from the source repository.
- Not converted: Homer2 group results 25_RH.mat / 25_LH.mat (preprocessed averages), the per-subject metrics spreadsheet data_lateralinirs.xlsx, and inside each .nirs the procResult (processed dOD/dc), tIncMan (manual motion exclusion), 13 aux channels and userdata. The MATLAB post-processing script named in the release description is not among the record files.
- Tasks (BIDS task labels): motor.
- Wavelengths (census, nm): 757; 842.
- Signal type (census): Hb concentration (Homer procResult/dc); raw CW intensity (Homer .nirs d).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 2352}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 49 converted subjects. Columns group come from the source participants.tsv or the recording file headers (49 subjects).
- The release spreadsheet data_lateralinirs.xlsx (not included) gives handedness, sex, age and Edinburgh handedness score per participant, with ids RH_nn / LH_nn matching sub-Dnn / sub-Gnn.

## Conversion

- Homer .nirs files (MATLAB) were written to SNIRF 1.1: raw intensity `d` -> dataTimeSeries (dataType 1), `t` -> time, SD.MeasList -> measurementList, SD.Lambda -> wavelengths, SD.SrcPos/DetPos -> probe positions when non-zero, `s` onsets -> stim groups (CondNames when present). Durations are not stored in Homer `s`, so events.tsv duration is n/a.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 49 of 49 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Notes from the readers: Homer .nirs MATLAB v5; aux channels in the source (.nirs aux) are not converted; procResult (processed output) in the source is not converted.

## Optode positions

- The source files store a flat 2-D probe layout (z = 0 or 2-D arrays only). optodes.tsv gives x, y of that layout with z n/a; these are layout coordinates, not anatomical positions.
- Census position class: (c) 2D layout only.

## Events

- 3113 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- trial_type is the source Homer CondNames label (D, G, L, R, W); the release text does not define the codes, see the associated paper.
- Condition labels found by the census: D; G; L; R; W.

## Paper and verification

- Paper: Julien Bonnal (first author) (2025). Handedness and task demands modulate motor cortex lateralization: A cross-sectional fNIRS study. NeuroImage. https://doi.org/10.1016/j.neuroimage.2025.121578
- Association with this dataset: confirmed (data statement: raw and processed data openly available on Zenodo 10.5281/zenodo.17308191 / deposit ReferencesAndLinks doi:10.5281/zenodo.17308191 and doi:10.10 [...]; N: 50 analysed (25 right-handed, 25 left-handed); 9 more recruited and excluded for signal quality / deposit 49 sub-* folders (RH 25, LH 24); README: one left-h [...]; task: hand motor tasks (distal open/close at 0.5 Hz and nine-hole-peg manipulation), each hand, block design / deposit TaskName motor, 49 recordings; device: Artinis Brite 24, 760/850 nm, 10 Hz, 10 sources x 8 detectors, 24 channels at 3 cm / deposit 10 src, 8 det, 24 pairs, 757/842 nominal, 50 Hz; authors: Bonnal J. et al. (NeuroImage 2025) / deposit Authors: Bonnal, Julien).
- No copy of the paper in this deposit: the licence of the available copy (tdm-only) does not allow redistribution; citation and short quotes only.
- Agrees (4): placement.n_sources (10); placement.n_detectors (8); placement.n_channels (24); placement.digitized (yes).
- Filled in from the paper (3): Manufacturer = Artinis in *_nirs.json (49 files) (doi:10.1016/j.neuroimage.2025.121578, fNIRS data acquisition, paragraph 40); ManufacturersModelName = Brite 24 in *_nirs.json (49 files) (doi:10.1016/j.neuroimage.2025.121578, fNIRS data acquisition, paragraph 40); EthicsApprovals = This study was approved by the Institutional Review Board CPP EST IV on 6th April 2022 (no. 2021-A03030–41) in dataset_description.json (doi:10.1016/j.neuroimage.2025.121578, Participants and ethical statement, paragraph 37).
- Stated by the paper, not in the BIDS metadata of this deposit (not written into data or participant files) (8): placement.sd_distance_mm (30); placement.holder (fNIRS cap (medium and large sizes, chosen by head circumference)); placement.regions (sensorimotor cortex (bilateral), premotor cortex (bilateral)); placement.digitizer (Polhemus FASTRAK); participants.age_mean (right_handed: 21.9; left_handed: 23.6); participants.age_sd (right_handed: 1.5; left_handed: 5.3); participants.age_unit (years); participants.population (adults (healthy young right- and left-handers)).
- Disagrees (3): device.wavelengths_nm: deposit 757, 842, paper 760, 850; device.sampling_rate_hz: deposit 50, paper 10; participants.n: deposit 49, paper 50. The data were kept; see Known issues.
- Ethics (paper): "This study was approved by the Institutional Review Board CPP EST IV on 6th April 2022 (no. 2021-A03030–41)" (doi:10.1016/j.neuroimage.2025.121578, Participants and ethical statement, paragraph 37); consent: "Full written consent was obtained from all participants in accordance with the Declaration of Helsinki.".

## Known issues

- Paper/report check, device.wavelengths_nm: the paper states 760, 850 (doi:10.1016/j.neuroimage.2025.121578, fNIRS data acquisition, paragraph 40); the deposited data show 757, 842 (match note: the DPF sentence names 760 and 840 nm). The data were kept as released (raw data are the reference).
- Paper/report check, device.sampling_rate_hz: the paper states 10 (doi:10.1016/j.neuroimage.2025.121578, fNIRS data acquisition, paragraph 40); the deposited data show 50 (match note: the deposited files are sampled at 50 Hz). The data were kept as released (raw data are the reference).
- Paper/report check, participants.n: the paper states 50 (doi:10.5281/zenodo.17308191, record > description (Abstract) ; Participants and ethical statement, paragraph 6); the deposited data show 49 (match note: 50 included (25 right-handed, 25 left-handed); 59 recruited, 9 excluded for poor signal; the deposit holds 49 (one left-hander's raw file missing in the source)). The data were kept as released (raw data are the reference).
- Signal scale (OmniNIRS deposit check, 2026-11-12): converted to haemoglobin with the stored source-detector distance (30 mm; MNE-Python 1.13: optical_density, then beer_lambert_law with ppf 6; 0.01 Hz high-pass), the median per-channel HbO SD is 14.8 µM over 40 of 49 recordings (12.5-16.9 µM, 10th-90th percentile), larger than in most fNIRS datasets of this collection (0.05-5 µM). The data type (raw CW light intensity), the distances and their unit are those of the converted source files, so no unit was changed; the values are kept as released.

## Source files not included in this release

Analysis scripts, processed outputs, and non-fNIRS auxiliary files from the upstream Zenodo release (https://zenodo.org/records/17308191, DOI 10.5281/zenodo.17308191) are not bundled in this BIDS-NIRS deposit; only the 49 raw continuous-wave fNIRS recordings, BIDS metadata/events, and automated QC summaries under `derivatives/neuralreport/` are included.
