Invoking shadems with the inspection worker
```
shadems:
    enable: true
    default_column: CORRECTED_DATA
    plots:
      - desc: "plots by field"
        field: "{all_fields}"
        cnum: 100  # up 100 colours
        iter_field: true
        plots:
          # phaseball plots
          - dir: "phaseballs-{msbase}"
            plots:
              - "-x real -y imag -c CORR --corr IQUV --hline 0: --vline 0:"
              - "-x real -y imag -c SCAN_NUMBER"
              - "-x real -y imag -c ANTENNA1"
          - dir: "phaseballs-bycorr-{msbase}"
            iter_corr:
            plots:
              - "-x real -y imag -c SCAN_NUMBER"
              - "-x real -y imag -c ANTENNA1"
          # normalized phaseballs
          - dir: "normballs-{msbase}"
            col: "CORRECTED_DATA/MODEL_DATA"
            corr: "XX,YY"
            iter_corr:
            plots:
              - "-x real -y imag -c SCAN_NUMBER"
              - "-x real -y imag -c ANTENNA1"
          # block and triangle plots
          - dir: "blockplots-{msbase}"
            plots:
              - "-x BASELINE_M -y FREQ -c amp"
              - "-x ANTENNA1 -y ANTENNA2 -c SCAN_NUMBER --aaxis phase --ared std"
              - "-x ANTENNA1 -y ANTENNA2 -c SCAN_NUMBER --aaxis amp --ared mean"
          # amp/phase versus uv-distance, and uv-coverage coloured by amp/phase
          - dir: "uvdist-{msbase}"
            plots:
              - "-x UV -y amp    -c SCAN_NUMBER"
              - "-x UV -y amp    -c ANTENNA1"
              - "-x UV -y phase  -c ANTENNA1 --corr XX,YY"
              - "-x U  -y V      -c amp"
              - "-x U  -y V      -c phase --cmin -5 --cmax 5"
          # spectral plots
          - dir: "spectra-{msbase}"
            plots:
              - "-x FREQ  -y amp  -c SCAN_NUMBER"
              - "-x FREQ  -y amp  -c ANTENNA1"
              - "-x FREQ  -y real -c CORR --corr IQUV --hline 0:"
      # per-antenna plots
      - iter_ant:
        desc: "plots by antenna"
        cmap: pride
        corr: XX,YY
        plots:
          - '-x FREQ -y amp:I -c SCAN_NUMBER --cnum 100 --cmin 0 --cmax 30 --field {bpcal} --dir bpcal-iamp-byant-{msbase}'
          - '-x FREQ -y SCAN_NUMBER -a amp --ared std --dir stdamp-byant-{msbase}'
          - '-x FREQ -y SCAN_NUMBER -a phase --ared std --dir stdphase-byant-{msbase}'
      # per-scan plots
      - iter_scan:
        desc: "plots by scan"
        cmap: pride
        ared: std
        corr: XX,YY
        plots:
          - '-x ANTENNA1 -y ANTENNA2 -a amp --dir stdamp-byscan-{msbase}'
          - '-x ANTENNA1 -y ANTENNA2 -a phase --dir stdphase-byscan-{msbase}'
          - '-x BASELINE_M -y FREQ -a imag --amin 0 --amax 2 --dir stdimag-byscan-{msbase}'

```

Inspect calibrators for phase/amplitude outliers
```
plotms(vis=msfile, xaxis='freq', yaxis='phase', correlation='XX,YY', ydatacolumn='data', field=fieldname, avgtime=avgtime, averagedata=True, avgscan=True, avgbaseline=True, coloraxis='corr', plotrange=[-1, -1, -180, 180])

plotms(vis=msfile, xaxis='freq', yaxis='amp', correlation='XX,YY', ydatacolumn='data', field=fieldname, avgtime=avgtime, averagedata=True, avgscan=True, avgbaseline=True, coloraxis='corr')

plotms(vis=msfile, xaxis='time', yaxis='amp', correlation='XX,YY', ydatacolumn='data', field=fieldname, avgchannel=avgchannel, averagedata=True, avgscan=True, avgbaseline=True, coloraxis='corr', iteraxis='scan')

plotms(vis=msfile, xaxis='time', yaxis='phase', correlation='XX,YY', ydatacolumn='data', field=fieldname, avgchannel=avgchannel, averagedata=True, avgscan=True, avgbaseline=True, coloraxis='corr', iteraxis='scan')

avgbaseline=False for RFI flagged data, data will not average well, baseline based flagging isn't well supported in casa plotms
```

Check calibration table results
```
calibrator = 'J0408-6545'
ktable='3C39_comet_OH-1627186165_sdp_l0-1gc_primary.K1'
plotms(vis=ktable, xaxis='ant1', yaxis='delay', field=calibrator, coloraxis='baseline')
# Delays after calibration should be no more than a few nanoseconds and spread around/close to zero.
plotcal(caltable=ktable, xaxis='antenna', yaxis='delay', figfile='delay_solutions.png')


btable='3C39_comet_OH-1627186165_sdp_l0-1gc_primary.B1'
plotms(vis=btable, xaxis='freq', yaxis='phase', field=calibrator, coloraxis='baseline', plotrange=[1.656, 1.674, 0, 0])
plotms(vis=btable, xaxis='freq', yaxis='amp', field=calibrator, coloraxis='baseline', plotrange=[1.656, 1.674, 0, 0])
plotbandpass(caltable=btable, yaxis='amp', poln='xx', subplot=11, overlay='time,antenna')
plotbandpass(caltable=btable, yaxis='phase', poln='xx', subplot=11, overlay='time,antenna')

gtable='3C39_comet_OH-1627186165_sdp_l0-1gc_primary_append-0.G1'
plotms(vis=gtable, xaxis='time', yaxis='phase', field=calibrator, coloraxis='baseline')
plotms(vis=gtable, xaxis='time', yaxis='amp', field=calibrator, coloraxis='baseline')
# Phase solutions should be around plotcal(caltable=btable, xaxis='chan', yaxis='phase', 
figfile='bandpass_phase_solutions.png')
# Passband amp around 1. and consistent with bandpass shape.
plotcal(caltable=btable, xaxis='chan', yaxis='amp', 
figfile='bandpass_amp_solutions.png')


calibrator = 'J0108+0134'
ktable='3C39_comet_OH-1627186165_sdp_l0-1gc_secondary.K1'
plotms(vis=ktable, xaxis='ant1', yaxis='delay', field=calibrator, coloraxis='baseline')

gtable='3C39_comet_OH-1627186165_sdp_l0-1gc_primary_append-0.G1'
plotms(vis=gtable, xaxis='time', yaxis='phase', field=calibrator, coloraxis='baseline')
plotms(vis=gtable, xaxis='time', yaxis='amp', field=calibrator, coloraxis='baseline')
# Phase solutions should be in a straight line
plotcal(caltable=gtable,
xaxis='time', yaxis='phase',
field=calibrator,
plotrange=[-1, -1, -180, 180],
figfile='gain_phase_solutions.png')
# Flux density for the flux calibrator, if corrected, should lie close to or around 1
# Fluxes for secondary calibrators have not been corrected yet and are offset")
plotcal(caltable=gtable, xaxis='time', yaxis='amp', field=calibrator,                    figfile='gain_amp_solutions.png')

```

Inspect calibration solutions
```
plotms(vis='g330_calibrators.ms', xaxis='real', yaxis='imag', correlation='XX,YY', xdatacolumn='corrected', ydatacolumn='corrected', field='J1939-6342', avgscan=False, coloraxis='scan', spw='*:2000~3000')
plotms(vis=msfile, xaxis='phase', yaxis='amp', correlation='XX,YY', xdatacolumn='corrected', ydatacolumn='corrected', field='J1939-6342', avgscan=False, coloraxis='corr', spw='*:2000~3000')
plotms(vis=msfile, xaxis='uvdist', yaxis='amp', correlation='XX,YY', xdatacolumn='corrected', ydatacolumn='corrected', field='J1939-6342', avgscan=False, coloraxis='corr', spw='*:2000~3000')
plotms(vis=msfile, xaxis='uvdist', yaxis='phase', correlation='XX,YY', xdatacolumn='corrected', ydatacolumn='corrected', field='J1939-6342', avgscan=False, coloraxis='corr', spw='*:2000~3000')

```

Check calibration results on calibrators
```
plotms(vis=msfile, xaxis='freq', yaxis='phase', correlation='XX,YY', ydatacolumn='corrected', field=calibrator, avgtime=avgtime, averagedata=True, avgscan=True, avgbaseline=True, coloraxis='corr', antenna='m005&m001')
plotms(vis=msfile, xaxis='freq', yaxis='amp', correlation='XX,YY', field='J1939-6342', ydatacolumn='model', avgtime='5200', averagedata=True, avgbaseline=True, coloraxis='scan')
plotms(vis=msfile, xaxis='freq', yaxis='amp', correlation='XX,YY', ydatacolumn='corrected', field=calibrator, avgtime=avgtime, averagedata=True, avgscan=True, avgbaseline=True, coloraxis='corr', antenna='m005&m001')
plotms(vis=msfile, xaxis='time', yaxis='phase', correlation='XX,YY', ydatacolumn='corrected', field=calibrator, avgchannel=avgchannel, averagedata=True, avgscan=True, avgbaseline=True, coloraxis='corr', antenna='m005&m001')
plotms(vis=msfile, xaxis='time', yaxis='amp', correlation='XX,YY', ydatacolumn='corrected', field=calibrator, avgchannel=avgchannel, averagedata=True, avgscan=True, avgbaseline=True, coloraxis='corr', antenna='m005&m001')
```

plots such as amplitude vs. time, phase vs. channel/time, amplitude vs. UVwave

first glance at where the spectral line might be -- plot the our MS while averaging over all baselines and scans.

