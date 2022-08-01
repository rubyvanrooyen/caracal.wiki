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