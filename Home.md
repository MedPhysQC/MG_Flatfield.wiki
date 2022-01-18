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

Specific for Hologic Selenia Dimensions systems:   
these machines produce 4 series:
- Flat Field Tomo, Filter ALUMINUM, zoom 1,37x
- Flat Field Tomo, Filter ALUMINUM, zoom 0,14x
- Flat Field Conv, Filter RHODIUM, zoom 0,14x
- Flat Field Conv, Filter SILVER, zoom 0,14x   

This module currently ignores the (large) tomo series; so no need to send them to the WAD-QC server. These series can be filtered out at the modality as follows:
   * log in as "service"
   * System Tools > AWS > Connectivity > List installed devices
   * Select WAD-QC dicom node and go to "Advanced Dicom Storage" (FIXME: needs checking)
   * In the output mode settings make sure "selected support dicom types" is reduced to either (depending on software version):
      * Raw Conventional, Processed Conventional, Raw Projection, Processed Projection
      * 2D (For Processing), 2D (For Presentation), Generated 2D Raw (SCO)

## Selector

### input data
The analysis module expects a dicom_series.

### config
Several config.json files for analysis at dicom_series level are provided. Most configs are for Hologic machines. Generally each combination of tube and detector and tube filter has its own config and its own selector.

The config describes 3 different actions for the module:

* **acqdatetime** Extracts the correct data/time for the analysed dicom file. Does not take any parameters.
* **header_series** Extracts several tags from the analysed dicom file, that can be used to validate if the correct acquisition protocol has been used. The parameter "info" can be adjusted if more header information is needed.
* **qc_series** The actual image analysis. The parameter "art_borderpx_lrtb" can be used to exclude lines of pixels from the artifact analysis. The parameter "dc_offset" is used for Hologic systems where the detector values have a certain offset.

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
