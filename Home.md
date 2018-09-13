# QC MG Flatfield Module

## Summary
This module analyses MG images of the 4.5 cm thick calibration phantom. Analysis comprises uniformity using 5 different ROIs, artifacts, and the SNR as defined for Hologic machines.

## Status
Released.

## Dependencies
### Packages (apt/yum)

None

### Packages (pip)

* pillow
* numpy
* pydicom
* scipy
* matplotlib

## Acquisition protocol
Use the standard (weekly) calibration protocol.

## Selector

### input data
The analysis module expects a dicom_series.

### config
Several config.json files for analysis at dicom_series level are provided. Most configs are for Hologic machines. Generally each combination of tube and detector and tube filter has its own config and its own selector.

The config describes 3 different actions for the module:

* **acqdatetime** Extracts the correct data/time for the analysed dicom file. Does not take any parameters.
* **header_series** Extracts several tags from the analysed dicom file, that can be used to validate if the correct acquisition protocol has been used. The parameter "info" can be adjusted if more header information is needed.
* **qc_series** The actual image analysis. The parameter "art_borderpx_lrtb" can be used to exclude lines of pixels from the artifact analysis.

### meta

* The number of clusters should be 0.
* the non-uniformity should be less than 10%

### rules
Modality, RemoteAET, FilterMaterial, ProtocolName

## Analysis
### Artifacts
Different image filters are applied to find clusters of spots and lines with suspect intensities.

### Uniformity
5 ROIs are compared for differences in average pixel value.

### SNR
An ROI close to the chest wall is used to calculate the average pixel value over the standard deviation.

### Contrast
The Philips mammography system uses a phantom with a number of different inserts, which can be analysed.

### Dose Ratio
A empirical model to predict the entrance dose from distances an tube settings read from the dicom header. If done correctly, the returned ratio of predicted over reported entrance dose is close to 1.

## Results
<FIXME!>
