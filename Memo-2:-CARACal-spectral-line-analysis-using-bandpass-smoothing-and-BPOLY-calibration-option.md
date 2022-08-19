# Discussion

MeerKAT has two narrow band zoom modes that can be used for spectral line observations.
The wider of the zoom modes has a total bandwidth of 107MHz, while the very narrow zoom mode has a total bandwidth of only 54MHz.
Data from both these modes are channelised to 32768 channels.
Given the small total bandpass of the zoom modes compared with the 856MHz total bandwidth of wide band observations, the modes can be focused around the frequencies of the spectral lines of interest and in general, very basic flagging is required unlike the extensive flagging required by wide band data.
The spectral line data used for the implementation of the BPOLY calibration in CARACal are 54MHz zoom mode observations of the 1665MHz and 1667MHz lines of strong OH masers.

When the target field has continuum emission of similar or greater strength to the bandpass calibrator, a noisy per/channel bandpass solution will transfer the noise into the continuum field.
General convention is that a solution-type of 'BPOLY' should be used or smoothing options investigated.

At the time of writing this memo, the implementation of the BPOLY calibration uses the new CASA table format and some applications are still in development.
This is a temporary limitation, but requires a more clunky workflow for the moment.
The biggest drawback is that calibration of the target requires the full data set, which is very large for the 32K MeerKAT data.
Running a single config tends to run into resource issues, initial investigation indicate a two step approach to be more successful.

If possible the easier solution is to select bandpass smoothing option

When required, a BPOLY calibration option is also available.
The order of the polynomials for amplitude and phase can be set separately.
This can be determined by inspection of the time-averaged visibility data on the bandpass calibrator, with an initial, through away phase calibration applied if there is significant phase drift.
A low order polynomial is expected to be sufficient.    
`Insert example bandpass plotms here`

# Bandpass

## Bandpass calibration using a smoothing window
Refer to the [CARACal documentation](https://caracal.readthedocs.io/en/latest/) as well as the CARACal cookbook (`add link here`) for the implementation of a CARACal pipeline using bandpass smoothing during cross-calibration.
Basic definition requires setting the size of the smoothing window:
```
crosscal:
  …
  primary:
    reuse_existing_gains: true
    order: KGBAKGB
    combine: ["scan", "spw", "scan,spw", null, "", "", "scan,spw"]
    solint: [inf, inf, inf, null, int, int, inf]
    calmode: [ap, ap, ap, null, ap, ap, ap]
    b_fillgaps: 70
    b_smoothwindow: 32
```


<table>
<tr>
  <td>
  <a href="url"><img src="https://github.com/rubyvanrooyen/caracal/blob/master/docs/wiki/Uncalibrated_bandpass.png" align="left" alt="Bandpass solution using bandpass smoothing" width = 279px></a>
  </td>

  <td>
  <a href="url"><img src="https://github.com/rubyvanrooyen/caracal/blob/master/docs/wiki/Bandpass_smooth_solution_image.png" alt="Bandpass solution using bandpass smoothing" width = 279px></a>
  </td>

  <td>
  <a href="url"><img src="https://github.com/rubyvanrooyen/caracal/blob/master/docs/wiki/Calibrated_bandpass.png" align="left" alt="Bandpass solution using bandpass smoothing" width = 279px></a>
  </td>
</tr>
<tr>
<td colspan="3">Figure 1: Bandpass solutions with smoothing window. Left shows the uncalibrated data of the flux calibrator J0408-6545, and right is the corrected bandpass after applying the calibration solution (middle) was applied.</td>
</tr>
</table>


<table>
<tr>
  <td colspan="2" align="center">
  <a href="url"><img src="https://github.com/rubyvanrooyen/caracal/blob/master/docs/wiki/Bandpass_smooth_solution_image.png" alt="Bandpass solution using bandpass smoothing" width = 279px></a>
  </td>
</tr>
<tr>
<td colspan="2">Figure 1: Bandpass solution with smoothing window</td>
</tr>

<tr>
  <td>
  <a href="url"><img src="https://github.com/rubyvanrooyen/caracal/blob/master/docs/wiki/Bandpass_smooth_solution_image.png" align="left" alt="Bandpass solution using bandpass smoothing" width = 279px></a>
  </td>
</tr>
<tr>
<td>Figure 1: Bandpass solution with smoothing window</td>
<td>Figure 1: Bandpass solution with smoothing window</td>
</tr>
</table>


To inspect the bandpass calibration results average the data over all scans and spws
```
plotms(vis=msfile, xaxis='freq', yaxis='phase', correlation='XX,YY', ydatacolumn='data', field='J0408-6545', avgtime='13405', averagedata=True, avgbaseline=True, avgscan=True, coloraxis='corr')
plotms(vis=msfile, xaxis='freq', yaxis='phase', correlation='XX,YY', ydatacolumn='corrected', field='J0408-6545', avgtime='13405', averagedata=True, avgbaseline=True, avgscan=True, coloraxis='corr')
```


```
plotms(vis=msfile, xaxis='freq', yaxis='amp', correlation='XX,YY', ydatacolumn='data', field='J0408-6545', avgtime='13405', averagedata=True, avgbaseline=True, avgscan=True, coloraxis='corr')
plotms(vis=msfile, xaxis='freq', yaxis='amp', correlation='XX,YY', ydatacolumn='corrected', field='J0408-6545', avgtime='13405', averagedata=True, avgbaseline=True, avgscan=True, coloraxis='corr')

```

```
plotms(vis=msfile, xaxis='time', yaxis='phase', correlation='XX,YY', ydatacolumn='data', field='J0408-6545', avgchannel='4096', averagedata=True, avgbaseline=True, coloraxis='corr', iteraxis='scan')

plotms(vis=msfile, xaxis='time', yaxis='phase', correlation='XX,YY', ydatacolumn='data', field='J0408-6545', avgchannel='4096', averagedata=True, avgbaseline=True, coloraxis='corr')
plotms(vis=msfile, xaxis='time', yaxis='phase', correlation='XX,YY', ydatacolumn='corrected', field='J0408-6545', avgchannel='4096', averagedata=True, avgbaseline=True, coloraxis='corr')

plotms(vis=msfile, xaxis='time', yaxis='amp', correlation='XX,YY', ydatacolumn='data', field='J0408-6545', avgchannel='4096', averagedata=True, avgbaseline=True, coloraxis='corr')
```



```
plotms(vis=msfile, xaxis='freq', yaxis='amp', correlation='XX,YY', ydatacolumn='data', field='J0408-6545', avgtime='13405', averagedata=True, avgbaseline=True, avgscan=True, coloraxis='corr')
plotms(vis=msfile, xaxis='freq', yaxis='amp', correlation='XX,YY', ydatacolumn='corrected', field='J0408-6545', avgtime='13405', averagedata=True, avgbaseline=True, avgscan=True, coloraxis='corr')

plotms(vis=msfile, xaxis='time', yaxis='amp', correlation='XX,YY', ydatacolumn='data', field='J0408-6545', avgchannel='4096', averagedata=True, avgscan=True, avgbaseline=True, coloraxis='corr', iteraxis='scan')
plotms(vis=msfile, xaxis='time', yaxis='amp', correlation='XX,YY', ydatacolumn='corrected', field='J0408-6545', avgchannel='4096', averagedata=True, avgscan=True, avgbaseline=True, coloraxis='corr', iteraxis='scan')


plotms(vis=msfile, xaxis='time', yaxis='phase', correlation='XX,YY', ydatacolumn='data', field='J0408-6545', avgchannel='4096', averagedata=True, avgbaseline=True, coloraxis='corr', iteraxis='scan')

```

```
plotms(vis=msfile, xaxis='freq', yaxis='phase', correlation='XX,YY', ydatacolumn='data', field='J0108+0134', avgtime='13405', averagedata=True, avgscan=True, avgbaseline=True, coloraxis='corr', plotrange=[-1, -1, -180, 180])
plotms(vis=msfile, xaxis='freq', yaxis='phase', correlation='XX,YY', ydatacolumn='corrected', field='J0108+0134', avgtime='13405', averagedata=True, avgscan=True, avgbaseline=True, coloraxis='corr', plotrange=[-1, -1, -180, 180])

plotms(vis=msfile, xaxis='freq', yaxis='amp', correlation='XX,YY', ydatacolumn='data', field='J0108+0134', avgtime='13405', averagedata=True, avgscan=True, avgbaseline=True, coloraxis='corr')
plotms(vis=msfile, xaxis='freq', yaxis='amp', correlation='XX,YY', ydatacolumn='corrected', field='J0108+0134', avgtime='13405', averagedata=True, avgscan=True, avgbaseline=True, coloraxis='corr')

plotms(vis=msfile, xaxis='time', yaxis='amp', correlation='XX,YY', ydatacolumn='data', field='J0108+0134', avgchannel='4096', averagedata=True, avgscan=True, avgbaseline=True, coloraxis='corr', iteraxis='scan')
plotms(vis=msfile, xaxis='time', yaxis='amp', correlation='XX,YY', ydatacolumn='corrected', field='J0108+0134', avgchannel='4096', averagedata=True, avgscan=True, avgbaseline=True, coloraxis='corr', iteraxis='scan')

plotms(vis=msfile, xaxis='time', yaxis='phase', correlation='XX,YY', ydatacolumn='data', field='J0108+0134', avgchannel='4096', averagedata=True, avgscan=True, avgbaseline=True, coloraxis='corr', iteraxis='scan')
plotms(vis=msfile, xaxis='time', yaxis='phase', correlation='XX,YY', ydatacolumn='corrected', field='J0108+0134', avgchannel='4096', averagedata=True, avgscan=True, avgbaseline=True, coloraxis='corr', iteraxis='scan')

```



## Bandpass calibration using BPOLY
Start with an initial phase only solution for `bpcal` to take out major phase variations over time.
A regular 'B' type solution can work well if you have lots of S/N on your bandpass calibrator.
Alternatively, the 'BPOLY' polynomial solution is more sensitive than simply fitting a polynomial to the channel based solutions 'B' after the fact.
You may especially need to play with `degamp` and `degphase`.
While the `combine='scan'` is needed to average together the `bpcal` scans.
To avoid decorrelation of the amplitude, the phase solutions fed to the amplitude calibration step should be at the shortest solint your S/N can support, typically the integration time. This is an easy way to "manually" interpolate.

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

Large data sets from the 32K mode are time consuming to process with CASA.
The CARACal pipeline can be used to efficiently calibrate and process the data, especially for the narrow band data sets where the passbands is focused on a narrow frequency range.
Reasonable calibration results can be achieved with basic calibration on standard calibrators
Since the BPOLY caltable structure is not yet available in `mstransform`, the whole MS has to be used during calibration so that the `crosscal` worker can be used to run `applycal` on the calibrators as well as the target before target extraction
```
# Calibration solutions and inspection
caracal -c run-3c39-32k-calib.yml

# copy full ms
cp -r ms-orig/<filename>.ms/ msdir/
chmod -R +w <filename>.ms
```

Manually apply calibration using CASA       
```
applycal(vis="1627186165_sdp_l0.ms",field="J0408-6545",gaintable=['3C39_comet-1627186165_sdp_l0-1gc_primary.K1', '3C39_comet-1627186165_sdp_l0-1gc_primary.P1', '3C39_comet-1627186165_sdp_l0-1gc_primary.G1'],gainfield=['nearest', 'nearest', 'nearest'],interp=['linear', 'linear', 'linear'])
   
applycal(vis="1627186165_sdp_l0.ms",field="J0108+0134",gaintable=['3C39_comet-1627186165_sdp_l0-1gc_primary.P1', '3C39_comet-1627186165_sdp_l0-1gc_secondary.K1', '3C39_comet-1627186165_sdp_l0-1gc_secondary.G0'],gainfield=['J0408-6545', 'J0108+0134', 'J0108+0134'],interp=['linear', 'linear', 'linear'])
 
applycal(vis="1627186165_sdp_l0.ms", field="3c39", gaintable=['3C39_comet-1627186165_sdp_l0-1gc_secondary.K1', '3C39_comet-1627186165_sdp_l0-1gc_primary.P1', '3C39_comet_OH-1627186165_sdp_l0-1gc_secondary.F0'], gainfield=['J0108+0134','J0408-6545','J0108+0134'], interp=['nearest', 'nearest', 'linear'])
```


# Target extraction and data analysis    
`caracal -c run-3c39-32k-target.yml`

Since the BPOLY caltable structure is not yet available in `mstransform`, the whole MS has to be used during calibration so that the `crosscal` worker can be used to run `applycal` on the calibrators as well as the target before target extraction
```
# setup work directory structure
caracal -c <caracal_config>.yml -ew obsconf

# extract and prep target and do line processing
caracal -c <caracal_config>.yml -sw transform__target -ew flag__target

# extract continuum data for cont sub
caracal -c <caracal_config>.yml -sw transform__cont_target -ew 
```




# Workflow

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