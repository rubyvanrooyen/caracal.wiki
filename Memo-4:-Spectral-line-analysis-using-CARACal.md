## Continuum subtraction
Continuum subtraction might be necessary before imaging the spectral line of interest.

This can be achieved using two standard methods, which can be run sequentially within a single config `line` worker:

i) subtraction of the continuum model visibilities from the field visibilities (`subtractmodelcol`); and    
ii) fitting and subtracting polynomials from the individual real and imaginary visibility spectra (parameter `uvlin` in `mstransform`).

The first method consists of subtracting the MODEL_DATA column from the CORRECTED_DATA column of the .MS files and writes the resulting visibilities in the CORRECTED_DATA column itself.
Thus, the MODEL_DATA column contains the continuum model to be subtracted. The MODEL_DATA column should have been filled in with the `continuum model resulting from the continuum imaging and self-calibration done by the `selfcal` worker.    
**Users should therefore be aware that the CORRECTED_DATA column gets overwritten.**

The second continuum subtraction method uses the CASA task MSTRANSFORM. Users can select the order of the fit, the channels that should be included in the fit, and the column that should be considered.
This method writes a new file with an ‘mst’ suffix appended to the file name. Subsequent steps of this worker can be instructed to run on the file written by MSTANSFORM.    
Note: if the second step follows `subtractmodelcol` option, the column to use will be the CORRECTED_DATA column, specifying the DATA column will fit and subtract polynomials from the standard calibrated visibilities.


