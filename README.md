[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001037-blue)](https://doi.org/10.82901/nemar.nm001037)

# Linking Electrical Stimulation of Human Primary Visual Cortex, Size of Affected Cortical Area, Neuronal Responses, and Subjective Experience

## What this dataset is

Electrocorticography from visual-cortex electrodes of four patients during visual field (pRF) mapping, released with Winawer & Parvizi, Neuron 2016. One channel per stimulated/recorded site. This is derived data: the source provides common-average re-referenced, epoched signals (`prfDataEpoched_site*.mat`), and each file here stores the epochs of one run back to back (`RecordingType` is `epoched`).

## Source and license

- Source record: https://osf.io/pz42u/ (doi:10.17605/osf.io/pz42u)
- License on the source record: CC-BY 4.0 (OSF API)
- Paper: https://doi.org/10.1016/j.neuron.2016.11.008

## Conversion for NEMAR

The epochs in the source matrices were written to BrainVision in their stored order; nothing was filtered or resampled. Electrode positions are taken from the source `ele_xyz.mat` files.

## Known limitations

- Not continuous data: consecutive epochs are not contiguous in time and epoch boundaries are discontinuities.
- The conversion read no amplitude unit from the source files; values are written as stored and labelled uV.
- No participant demographics are provided by the source.

## Ethics

> Patients signed informed consent for participation in our study, which was approved by the Stanford University Institutional Review Board.

Source of this statement: Winawer & Parvizi 2016, doi:10.1016/j.neuron.2016.11.008 (PMC5182175), checked verbatim on 2026-11-28.

## How to cite

Cite the OSF record (doi:10.17605/osf.io/pz42u) and Winawer & Parvizi, Neuron 2016, doi:10.1016/j.neuron.2016.11.008.
