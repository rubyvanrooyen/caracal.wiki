## Continuum subtraction
Continuum subtraction might be necessary before imaging the spectral line of interest.

This can be achieved using two standard methods, which can be run sequentially within a single config `line` worker:

i) subtraction of the continuum model visibilities from the field visibilities (`subtractmodelcol`); and    
ii) fitting and subtracting polynomials from the individual real and imaginary visibility spectra (parameter `uvlin` in `mstransform`).

The first method consists of subtracting the MODEL_DATA column from the CORRECTED_DATA column of the .MS files and writes the resulting visibilities in the CORRECTED_DATA column itself.
Thus, the MODEL_DATA column contains the continuum model to be subtracted.
The MODEL_DATA column should have been filled in with the continuum model resulting from the continuum imaging and self-calibration done by the `selfcal` worker.    
**Users should therefore be aware that the CORRECTED_DATA column gets overwritten.**

The second continuum subtraction method uses the CASA task MSTRANSFORM. Users can select the order of the fit, the channels that should be included in the fit, and the column that should be considered.
This method writes a new file with an ‘mst’ suffix appended to the file name. Subsequent steps of this worker can be instructed to run on the file written by MSTANSFORM.    
Note: if the second step follows `subtractmodelcol` option, the column to use will be the CORRECTED_DATA column, specifying the DATA column will fit and subtract polynomials from the standard calibrated visibilities.

## Doppler correction
Doppler correction is performed using the CASA task MSTRANSFORM.   
Users can select the telescope (“meerkat”), as well the regridding mode (currently only frequency), velocity type and output frame.

## Imaging
Spectral line imaging is done with WSCLEAN.    
This software produces a set of individual .FITS images per channel (i.e., dirty image, psf, clean model, restored image), and when that is done stacks them all together in .FITS image cubes.
Cleaning is done iteratively by making a first cube using WSClean algorithms for a blind clean, then making a clean mask with SoFiA and running WSClean again with that clean mask, and so on.
Users can let the worker continue iterating until the noise in the residual cube converges (up to a maximum number of iterations) or perform a fixed number of iterations ignoring noise convergence.

Several additional steps are available and can be run once the .FITS image cubes are ready.
This includes removing the trivial Stokes axis from the cubes, convert the frequency axis from frequency to velocity, and create a primary beam cube on the same WCS grid of the image cube.
At the moment the primary beam cube is calculated assuming a Gaussian primary beam with FWHM = 1.02 * lightspeed / frequency / dishdiameter.

As a final step, the worker can run SoFiA in order to make a line detection mask and the corresponding moment images.

## Example: `line` worker
```
# Process visibilities for spectral line work and create line cubes and images
line:
  # Execute the line worker
  enable: true
  # Label defining the name of the .MS files to be processed
  label_in: 'l'
  # Spectral line rest frequency
  restfreq: '1.420405752GHz'
  # Replace the CORRECTED_DATA column of the .MS file(s) with the difference CORRECTED_DATA - MODEL_DATA
  # Notes: Selfcal to obtain MODEL and CORRECTED data
  #        This will overwrite the CORRECTED_DATA column
  subtractmodelcol:
    enable: False
  # Perform Doppler-tracking corrections and/or UVLIN continuum subtraction with CASA mstransform
  mstransform:
    enable: true
    # Which column of the .MS file(s) to process
    col: data
    doppler:
      enable: true
      telescope: meerkat
      # Currently, only frequency mode is supported
      mode: frequency
      # Output reference frame (default = bary)
      frame: lsrk
    uvlin:
      enable: true
      # Polynomial order of the continuum fit
      fitorder: 3
      # Selection of line-free channels using CASA syntax
      fitspw: '*:1300~1417.2MHz,*:1421.0~1600MHz'
  # Make a line cube using WSClean + SoFiA (optional for clean masks) 
  make_cube:
    enable: true
    npix: [1800]
    cell: 3
    taper: 10
    robust: 0
  # Make a primary-beam cube
  pb_cube:
    enable: true
    # Whether or not to apply the primary-beam correction to the image cube
    apply_pb: true
  # Convert the spectral axis’ header keys of the line cube from frequency to velocity
  freq_to_vel:
    enable: true
  remove_stokes_axis:
    enable: true
  # Run SoFiA source-finder on the final HI cubes to produce a detection mask, moment images and catalogues
  sofia:
    enable: true
```
