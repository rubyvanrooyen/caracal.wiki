When the target field has continuum emission of similar or greater strength to the bandpass calibrator, a noisy per/channel bandpass solution will transfer the noise into the continuum field.
Thus a solution-type of 'BPOLY' should be used or smoothing options investigated.    
The order of the polynomials for amplitude and phase can be set separately.
This can be determined by inspection of the time-averaged visibility data on the bandpass calibrator, with an initial, through away phase calibration applied if there is significant phase drift.
A low order polynomial is expected to be sufficient.

Large data sets from the 32K mode are time consuming to process with CASA.
The CARACal pipeline can be used to efficiently calibrate and process the data, especially for the narrow band data sets where the passbands is focused on a narrow frequency range.
Reasonable calibration results can be achieved with basic calibration on standard calibrators

To initiate a CASA bandpass calibration run using the BPOLY calibration option, 





Since the BPOLY caltable structure is not yet available in `mstransform`, the whole MS has to be used during calibration so that the `crosscal` worker can be used to run `applycal` on the calibrators as well as the target before target extraction

An example workflow will look something as follows
```
# setup work directory structure
caracal -c <caracal_config>.yml -ew obsconf

# copy full ms
cp -r ms-orig/<filename>.ms/ msdir-bpoly/
chmod -R +w <filename>.ms

# calibrate using BPOLY
caracal -c <caracal_config>.yml -sw prep__calibrators -ew crosscal

# extract and prep target and do line processing
caracal -c <caracal_config>.yml -sw transform__target -ew flag__target

# extract continuum data for cont sub
caracal -c <caracal_config>.yml -sw transform__cont_target -ew 
```