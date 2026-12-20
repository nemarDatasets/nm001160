[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001160-blue)](https://doi.org/10.82901/nemar.nm001160)

# Hyperbrain features of team mental models within a juggling paradigm: a proof of concept

## Dataset overview

Synchronized dual-EEG hyperscanning recordings (`DatasetType: "derivative"`, `256.0 Hz`, `29` retained scalp EEG channels converted from EEGLAB `.set/.fdt` to IEEE float32 BrainVision `.vhdr/.vmrk/.eeg`) from an expert right-handed juggling dyad (`sub-01` = J1 on `ANT Neuro eegosports`, `sub-02` = J2 on `ANT Neuro ASAlab`, `task-dyadicjuggling`) performing individual and cooperative 3-, 4-, 5-, and 6-ball juggling at Università degli Studi "G. d'Annunzio" di Chieti-Pescara:

- Upstream Zenodo release: Edson Filho et al., https://doi.org/10.5281/zenodo.61256 (`CC0-1.0`)
- Companion article: Filho et al. (2016), *PeerJ* 4:e2457, https://doi.org/10.7717/peerj.2457

Total duration across both recordings is `3.70 hours` (`3.70 h`) measured directly from the BrainVision headers.

## Task label key and preprocessing

- `task-dyadicjuggling`: Individual and cooperative multi-ball juggling paradigm (upstream filenames `juggler_01_raw.set` and `juggler_02_raw.set` carried the subject identifier `juggler_01/02` and are mapped here to `sub-01` and `sub-02` under `task-dyadicjuggling`; no discrete event markers were embedded in the `.set` files).
- EEG was acquired simultaneously at `1024 Hz` from two 32-electrode `ANT Neuro waveguard` caps (`AFz` ground, common average reference, impedance `<10 kΩ`). Upstream preprocessing removed `M1`, `M2`, and `Oz` (`29` channels retained), downsampled to `256.0 Hz` in `ASA`, and applied a `50 Hz` notch and `0.5–100.0 Hz` bandpass filter.

## Participant count and source files (`sourcedata/README`)

Participant count: Both expert right-handed jugglers (J1 = sub-01, J2 = sub-02) in Filho et al. (2016) and Zenodo 61256 are present. All `4/4` upstream `.set/.fdt` files are represented.

## Quality-control derivatives

- `derivatives/neuralreport/` contains the 4-file automated BIDS quality-control report (`summary.json`, `report.html`, `dataset_description.json`, and `README.md`) generated during NEMAR curation; it is not upstream data.

## Licence and ethics approvals

- Licence: `CC0-1.0` (matching Zenodo `10.5281/zenodo.61256`).
- Ethics approvals (from Filho et al., 2016, https://doi.org/10.7717/peerj.2457, recorded verbatim in `dataset_description.json` `EthicsApprovals`): "The study was conducted in accordance with the declaration of Helsinki and was approved by the local Ethics Committee (ref. n. 10-21/05/2015)." / "The following information was supplied relating to ethical approvals (i.e., approving body and any reference numbers): Comitato Etico per la Ricerca Biomedica, Università degli Studi “G. d’Annunzio” di Chieti-Pescara, Italy (ref. n. 10-21/05/2015)."
