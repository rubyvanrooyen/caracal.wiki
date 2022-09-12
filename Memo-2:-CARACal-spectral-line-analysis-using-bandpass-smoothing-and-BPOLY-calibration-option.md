MeerKAT has two narrow band zoom modes that can be used for spectral line observations.
The wider of the zoom modes has a total bandwidth of 107MHz, while the very narrow zoom mode has a total bandwidth of only 54MHz.
Data from both these modes are channelised to 32768 channels.
Given the small total bandpass of the zoom modes compared with the 856MHz total bandwidth of wide band observations, the modes can be focused around the frequencies of the spectral lines of interest and in general, very basic flagging is required unlike the extensive flagging required by wide band data.
The spectral line data used in this memo to illustrate the implementation of the BPOLY calibration in CARACal are 54MHz zoom mode observations of the 1665MHz and 1667MHz lines of strong OH masers, centred at 1666MHz.

When the target field has continuum emission of similar or greater strength to the bandpass calibrator, a noisy per/channel bandpass solution will transfer the noise into the continuum field.
General convention is that a solution-type of 'BPOLY' should be used or smoothing options investigated.

At the time of writing this memo, the implementation of the BPOLY calibration uses the new CASA table format and some applications are still in development.
This is a temporary limitation, but requires a more clunky workflow for the moment.
The biggest drawback is that applying calibration solutions to the target when using the BPOLY calibration tables, needs to be done manually.
Although the full dataset can be used and the target calibration applied as a last step in the `crosscal` worker, the 23K MeerKAT datasets are very large and processing the full MS tends to run into resource issues.
It us currently suggested that the calibration solutions be calculated, the target data extracted and the solutions applied to the target using CASA `applycal`.

If possible the easier solution is to select bandpass smoothing option


# Bandpass correction
A rule of thumb is to start with an initial phase only solution for `bpcal` to take out major phase variations over time.

A regular 'B' type solution can work well if you have lots of S/N on your bandpass calibrator.
Alternatively, the 'BPOLY' polynomial solution is more sensitive than simply fitting a polynomial to the channel based solutions 'B' after the fact.
The BPOLY calibration order of the polynomials for amplitude and phase can be set separately.
This can be determined by inspection of the time-averaged visibility data on the bandpass calibrator, with the initial, through away phase calibration applied if there is significant phase drift.
A low order polynomial is expected to be sufficient.    

Note here the `combine='scan'` is selected to average together the `bpcal` scans.
To avoid decorrelation of the amplitude, the phase solutions fed to the amplitude calibration step should be at the shortest solint your S/N can support, typically the integration time. This is an easy way to "manually" interpolate.

Both BPOLY and bandpass smoothing options can be invoked through the CARACal `crosscal` worker with minor differences shown in Table 1.    
**Table 1: CARACal config definition in crosscal worker**
<table>
<tr class="header">
<th align="left">BP smoothing</th>
<th align="left">CASA BPOLY</th>
</tr>

<tr>
<td>
Refer to the <a href="https://caracal.readthedocs.io/en/latest/">CARACal documentation</a>
as well as the <a href="https://github.com/rubyvanrooyen/caracal/wiki/Memo-1:-CARACal-cookbook-for-a-CASA-user">CARACal cookbook</a>
for the implementation of a CARACal pipeline using bandpass smoothing during cross-calibration.
Basic definition requires setting the size of the smoothing window.    
</td>
<td>
The passband plots below show that for the narrow 54MHz zoom mode the passband is relative flat and a linear or quadratic polynomial fit works well.    
You may especially need to play with 'degamp' and 'degphase'.
To distinguish the BPOLY calibration parameter option from the standard 'B' calibration, a 'P' calibrator term is used.    
</td>
</tr>

<td>
Calibration tables found in output folder: <code><stimelamount>/caltables/<tablename>.B?
</td>
<td>
Calibration tables found in output folder: <code><stimelamount>/caltables/<tablename>.P?
</td>
</tr>

<tr>
<td>
<pre>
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
</pre>
</td>
<td>
<pre>
crosscal:
  …
  primary:
    reuse_existing_gains: true
    order: KGPAKGP
    combine: ["scan", "spw", "scan,spw", null, "", "", "scan,spw"]
    solint: [inf, inf, inf, null, int, int, inf]
    calmode: [ap, ap, ap, null, ap, ap, ap]
    b_fillgaps: 70
    degamp: 3
    degphase: 3
    visnorm: false
</pre>
</td>
</tr>
</table>

For the narrow 54MHz zoom mode the passband is relative flat and the bandpass calibration solutions are similarly clean.
Bandpass solutions using smoothing window and BPOLY solutions give similar calibration results.
The tables below show the uncalibrated data of the flux calibrator J0408-6545, as well as the calculated solutions.
Images show the data averaged over all scans and spws.

**Table 2: Calibration solutions phase over passband**
<table>
<tr>
<td colspan="2" align="center">
<a href="url"><img src="https://github.com/rubyvanrooyen/caracal/blob/master/docs/wiki/Uncalibrated_bandpass.png" alt="Uncalibrated spectrum" width = 279px></a>
</td>
</tr>
<tr>
<td colspan="2" align="center">Figure 1a: Uncalibrated data of the flux calibrator J0408-6545</td>
</tr>
<tr>
<td align="center">
<a href="url"><img src="https://github.com/rubyvanrooyen/caracal/blob/master/docs/wiki/Bandpass_smooth_solution_image.png" alt="Bandpass solution using bandpass smoothing" width = 279px></a>
</td>
<td align="center">
<a href="url"><img src="https://github.com/rubyvanrooyen/caracal/blob/master/docs/wiki/Bandpass_bpoly_solution_image.png" alt="Bandpass solution usingBPOLY" width = 279px></a>
</td>
</tr>
<tr>
<td align="center">Figure 1b: Bandpass solution with smoothing window</td>
<td align="center">Figure 1c: Bandpass solution with BPOLY interpolation</td>
</tr>
</table>

**Table 3: Calibration solutions amplitude over passband**
<table>
<tr>
<td colspan="2" align="center">
<a href="url"><img src="https://github.com/rubyvanrooyen/caracal/blob/master/docs/wiki/Uncalibrated_amp_bandpass.png" alt="Uncalibrated spectrum" width = 279px></a>
</td>
</tr>
<tr>
<td colspan="2" align="center">Figure 2a: Uncalibrated data of the flux calibrator J0408-6545</td>
</tr>
<tr>
<td align="center">
<a href="url"><img src="https://github.com/rubyvanrooyen/caracal/blob/master/docs/wiki/Bandpass_smoothamp_solution_image.png" alt="Bandpass solution using bandpass smoothing" width = 279px></a>
</td>
<td align="center">
<a href="url"><img src="https://github.com/rubyvanrooyen/caracal/blob/master/docs/wiki/Bandpass_bpolyamp_solution_image.png" alt="Bandpass solution usingBPOLY" width = 279px></a>
</td>
</tr>
<tr>
<td align="center">Figure 2b: Bandpass solution with smoothing window</td>
<td align="center">Figure 2c: Bandpass solution with BPOLY interpolation</td>
</tr>
</table>


**Table 4: Corrected bandpass results for both primary calibrator J0408-6545 and gain calibrator J0108+0134**
<table>
<tr>
<td>
<a href="url"><img src="https://github.com/rubyvanrooyen/caracal/blob/master/docs/wiki/Calibrator_model_phase.png" alt="Model spectrum" width = 279px></a>
</td>
<td>
<a href="url"><img src="https://github.com/rubyvanrooyen/caracal/blob/master/docs/wiki/Calibrated_smooth_bandpass_primary.png" alt="Corrected spectrum smooth" width = 279px></a>
</td>
<td>
<a href="url"><img src="https://github.com/rubyvanrooyen/caracal/blob/master/docs/wiki/Calibrated_bpoly_bandpass_primary.png" alt="Corrected spectrum BPOLY" width = 279px></a>
</td>
</tr>

<tr>
<td>
<a href="url"><img src="https://github.com/rubyvanrooyen/caracal/blob/master/docs/wiki/Calibrator_model_amp.png" alt="Model spectrum" width = 279px></a>
</td>
<td>
<a href="url"><img src="https://github.com/rubyvanrooyen/caracal/blob/master/docs/wiki/Calibrated_smoothamp_bandpass_primary.png" alt="Corrected spectrum smooth" width = 279px></a>
</td>
<td>
<a href="url"><img src="https://github.com/rubyvanrooyen/caracal/blob/master/docs/wiki/Calibrated_bpolyamp_bandpass_primary.png" alt="Corrected spectrum BPOLY" width = 279px></a>
</td>
</tr>

<tr>
<td colspan="3">Figure 3: Bandpass solutions using smoothing window and BPOLY solutions give similar calibration results. Left shows the model data of the flux calibrator J0408-6545, followed by smoothing window calibration correction and BPOLY solution correction respectively.</td>
</tr>

<tr>
<td>
<a href="url"><img src="https://github.com/rubyvanrooyen/caracal/blob/master/docs/wiki/Uncalibrated_bandpass_gain.png" alt="Uncalibrated spectrum smooth" width = 279px></a>
</td>
<td>
<a href="url"><img src="https://github.com/rubyvanrooyen/caracal/blob/master/docs/wiki/Calibrated_smooth_bandpass_gain.png" alt="Corrected spectrum smooth" width = 279px></a>
</td>
<td>
<a href="url"><img src="https://github.com/rubyvanrooyen/caracal/blob/master/docs/wiki/Calibrated_bpoly_bandpass_gain.png" alt="Corrected spectrum BPOLY" width = 279px></a>
</td>
</tr>

<tr>
<td>
<a href="url"><img src="https://github.com/rubyvanrooyen/caracal/blob/master/docs/wiki/Uncalibrated_amp_bandpass_gain.png" alt="Uncalibrated spectrum smooth" width = 279px></a>
</td>
<td>
<a href="url"><img src="https://github.com/rubyvanrooyen/caracal/blob/master/docs/wiki/Calibrated_smoothamp_bandpass_gain.png" alt="Corrected spectrum smooth" width = 279px></a>
</td>
<td>
<a href="url"><img src="https://github.com/rubyvanrooyen/caracal/blob/master/docs/wiki/Calibrated_bpolyamp_bandpass_gain.png" alt="Corrected spectrum BPOLY" width = 279px></a>
</td>
</tr>

<tr>
<td colspan="3">Figure 4: Bandpass solutions using smoothing window and BPOLY solutions give similar calibration results. Left shows the uncalibrated data of the gain calibrator J0108+0134, followed by smoothing window calibration correction and BPOLY solution correction respectively.</td>
</tr>
</table>

CARACal configuration files showing example implementation of both methods are
[run-3c39-32k-bpoly.yml](https://github.com/rubyvanrooyen/caracal/blob/master/docs/wiki/run-3c39-32k-bpoly.yml)
compared to
[run-3c39-32k-smooth.yml](https://github.com/rubyvanrooyen/caracal/blob/master/docs/wiki/run-3c39-32k-smooth.yml)


# CARACal configuration files and workflow
Large data sets from the 32K mode are time consuming to process with CASA.
The CARACal pipeline can be used to efficiently calibrate and process the data, especially for the narrow band data sets where the passbands is focused on a narrow frequency range.
Reasonable calibration results can be achieved with basic calibration on standard calibrators.

To calculate the calibration results plus extract and flag the target data run only a portion of the CARACal pipeline file
```
caracal -c run-3c39-32k.yml -ew flag__target
```

Since the BPOLY `caltable` structure is not yet available in `mstransform`, the CARACal pipeline is first used to extract the target data from the full dataset, as well as apply standard flags.
This is followed by applying the calibration solutions to the extracted target data using CASA `applycal`.
```
applycal(vis="1627186165_sdp_l0-corr.ms", field=target, gaintable=["1627186165_sdp_l0-1gc_secondary.F0", "1627186165_sdp_l0-1gc_primary.P1", "1627186165_sdp_l0-1gc_secondary.K1"], gainfield=['J0108+0134','J0408-6545','J0108+0134'], interp=['nearest', 'nearest', 'linear'], calwt=False, applymode='calflag')
applycal(vis="1627186165_sdp_l0-3c39-corr.ms", field='3c39', gaintable=["3C39-1627186165_sdp_l0-1gc_secondary.F0", "3C39-1627186165_sdp_l0-1gc_primary.P1", "3C39-1627186165_sdp_l0-1gc_secondary.K1"], gainfield=['J0108+0134','J0408-6545','J0108+0134'], interp=['nearest', 'nearest', 'linear'], calwt=False, applymode='calflag')
```

After which the pipeline can be used to take care of the rest of the line processing
```
caracal -c run-3c39-32k.yml -sw transform__cont_target
```
