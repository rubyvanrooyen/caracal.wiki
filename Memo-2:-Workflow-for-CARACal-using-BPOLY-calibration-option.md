When the target field has continuum emission of similar or greater strength to the bandpass calibrator, a noisy per/channel bandpass solution will transfer the noise into the continuum field.
Thus a solution-type of 'BPOLY' should be used or smoothing options investigated.    
The order of the polynomials for amplitude and phase can be set separately.
This can be determined by inspection of the time-averaged visibility data on the bandpass calibrator, with an initial, through away phase calibration applied if there is significant phase drift.
A low order polynomial is expected to be sufficient.

Start with an initial phase only solution for `bpcal` to take out major phase variations over time.
A regular 'B' type solution can work well if you have lots of S/N on your bandpass calibrator.
Alternatively, the 'BPOLY' polynomial solution is more sensitive than simply fitting a polynomial to the channel based solutions 'B' after the fact.
You may especially need to play with `degamp` and `degphase`.
While the `combine='scan'` is needed to average together the `bpcal` scans.
To avoid decorrelation of the amplitude, the phase solutions fed to the amplitude calibration step should be at the shortest solint your S/N can support, typically the integration time. This is an easy way to "manually" interpolate.

Large data sets from the 32K mode are time consuming to process with CASA.
The CARACal pipeline can be used to efficiently calibrate and process the data, especially for the narrow band data sets where the passbands is focused on a narrow frequency range.
Reasonable calibration results can be achieved with basic calibration on standard calibrators

To distinguish the new calibration parameter option from the standard 'B' calibration, a 'P' calibrator term is added.
Calibration tables found in output folder: `<stimelamount>/caltables/<tablename>.P?`

```
crosscal:
  …
  primary:
    reuse_existing_gains: true
    order: KGPAKGP
    combine: ["scan", "spw", "scan,spw", null, "", "", "scan,spw"]
    solint: [inf, inf, inf, null, int, int, inf]
    calmode: [ap, ap, ap, null, ap, ap, ap]
    b_fillgaps: 70
    degamp: 9
    degphase: 3
    visnorm: false
```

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