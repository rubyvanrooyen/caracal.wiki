## CARACal quick installation

The easiest option to get the CARACal pipeline running is via the python virtual development environment.
Basic instructions are as follows:

Create a working environment
```
mkdir <workdir>
cd <workdir>
```

Set up and activate development environment
```
python3 -m venv venv
source venv/bin/activate
```

Check you are in the development environment
```
which pip
```
This path should point to the `venv/bin/pip` folder in your workdir

Install pipeline software
```
pip install -U pip setuptools wheel

# install newest master to correct the setjy model error
pip install --no-cache-dir caracal

# check installation
caracal -h

# clean up unneccessay installation files
pip cache purge
```


## Caracal data processing

Data processing takes a long time, if working on a remote server is it suggested that you use tmux or screen sessions

Create symbolic link to raw data files
```
ln -s <path/to/rawdata> ms-orig
```

Execute CARACal pipeline
<table>
<tr>
<td>CARACal</td>
<td>CASA</td>
</tr>

<tr>
<td>Run selected workers from CARACal pipeline configuration file</td>
<td>Execute CASA instructions from CASA environment</td>
</tr>

<tr>
<td>
<pre>
caracal -c &lt;config file&gt;.yaml -sw &lt;start worker&gt; -ew &lt;end worker&gt;
</pre>
<td>
<pre>
casa --log2term
<br>
CASA &lt;1&gt;: run &lt;script name&gt;.py
</pre>
</tr>

<tr>
<td>After development the CARACal pipeline configuration file can be executed in batch mode</td>
</tr>

<tr>
<td>
<pre>
caracal -c &lt;config file&gt;.yaml
</pre>
<td>
<pre>
</pre>
</tr>
</table>

```
caracal -c run-meerkat-32k.yml

# sw : start-worker
# ew : end-worker
caracal -c run-meerkat-32k.yml -sw general -ew transform__calibrators
```


## Building a CARACal config file

The biggest difference between CASA and CARACal is that CASA provides an IPython interface through which commands are executed directly, while CARACal requires a config describing the anticipated pipeline processing workflow and this config is used to invoke the data processing.

In practice CASA commands are summarised in a python script and the script is executed ("run") as a "pipeline" for standard processing of the data.
Which is the concept implemented by CARACal config files, with the CARACal config file containing the sequence of processing commands (called "workers") that defines the desired parameters per command.

<table>
<tr>
<td>CARACal</td>
<td>CASA</td>
</tr>

<tr>
<td style="text-align: left; vertical-align: middle;">
<pre>
general:
  ...
getdata:
  ...
obsconf:
  ...
<br>
definitions of processing workers in sequence

</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
from tasks import *
from taskinit import *
import casac
<br>
list of CASA commands in sequence

</pre>
</tr>

</table>


Thus, a config file describes the full processing recipe with each worker running in sequence to execute the command or set off commands assigned to that worker.
CARACal executes the CASA commands but instead of having to declare the entire command each time, CARACal’s Stimela pipeline software uses the config parameters to construct and run the full CASA command.
Because of Stimela's dockerised container approach, it is also easier to update and re-run selected workers from the config.

This memo summarises the relation between CASA processing commands and CARACal config workers as guidelines to construct processing pipelines for both wide band and narrowband data.
The reader is referred to the recommended CARACal workflows that can be found as part of the [CARACal documentation](https://caracal.readthedocs.io/en/latest/), with the suggested workflows forming part of the data reduction discussions.

The CARACal examples in this memo is structured to follow a typical line processing recipe: calibration, imaging, self-calibration and spectral line cube analysis.
The command definition is listed in tabular structure to show the mapping of CASA commands to Caracal pipeline workers.
The CARACal column (left) shows examples of the CARACal "worker" definitions to achieve the corresponding CASA command (on the right).


## Setup and headers
Standard required input workers (always include in all yaml configs)

<table>
<tr>
<td>CARACal</td>
<td>CASA</td>
</tr>

<tr>
<td style="text-align: left; vertical-align: middle;">
<pre>
schema_version: 1.0.4
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
</pre>
</tr>

<tr>
<td>
Generate MS for calibration<br>
Compulsory worker to set up data/input/output directories.
</td>
</tr>
<tr>
<td>
<pre>
general:
  # The prefix used for the output data products (e.g., diagnostic plots, images, etc.).
  prefix: pipelinename
  # Location where CARACal will write and expect to find .MS files
  msdir: msdir
  # This directory and the input .MS files within it can be read-only
  rawdatadir: ms-orig
  # Location where CARACal writes output products
  output: output-dir-name
</pre>
</tr>

<tr>
<td>Compulsory worker to specify the input .MS files.</td>
</tr>
<tr>
<td>
<pre>
getdata:
  dataid: msfilename
  extension: ms
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
msfile='msfilename.ms'
</pre>
</tr>

<tr>
<td>Compulsory worker to set up target/calibrators names.</td>
</tr>
<tr>
<td>
<pre>
obsconf:
  refant: auto
  obsinfo:
    enable: True
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
refant=''
listobs(msfile)
</pre>
</tr>

</table>


## Flagging and calibration
The general steps for calibration:
* "Transformation" of data by extracting calibrator targets in a separate measurement set
* "Prepping" the split calibrator data set such as `fixvis` and `clearcal` functions
* Flagging the data    
This step can be a set of Stimela workers or a single worker grouping associated or all flagging tasks.
Typically include standard shadowing and known RFI channel flagging, removing per antenna auto-correlations, as well as additional bad data channels and time ranges identified for flagging by manual inspection of calibrator data.
* Finally antenna based or cross calibration

One useful feature of `fixvis` is that it can change the phase center of a MeasurementSet
```
fixvis(vis='ngc3256.ms',outpuvis='ngc3256-fixed.ms',field='NGC3256', phasecenter='J2000 10h27m51.6s -43d54m18s')
```
`fixvis` as follows will instead re-calculate the (u,v,w) values using the existing phase center in the FIELD table of the MS

### Extract calibrator data
Processing calibrators using calibrators-only .MS file

<table>
<tr>
<td>CARACal</td>
<td>CASA</td>
</tr>

<tr>
<td>
<pre>
transform__calibrators:
  enable: true
  label_out: cal
  field: calibrators
  split_field:
    enable: true
    col: data
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
cal_msfile='msfilename-cal.ms'
split(vis=msfile, outputvis=cal_msfile, field='0,2', datacolumn='data')
</pre>
</tr>

<tr>
<td>
<pre>
prep__calibrators:
  enable: true
  label_in: cal
  field: calibrators
  fixuvw:
    enable: true
  clearcal: true
  specweights:
    enable: true
    mode: uniform
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
fixvis(vis=cal_msfile)
clearcal(cal_msfile)
</pre>
</tr>
</table>

To apply the transform using CARACal and create the prepped output MS file `msfilename-cal.ms`
```
caracal -sw transform__calibrators -ew prep__calibrators -c run-caracal-config.yml
```

While CASA instructions will be executed within the CASA environment
```
run extract_and_prep_calibrators.py
```


### Flagging calibrator data
Flag the calibrators-only .MS file.

<table>
<tr>
<td>CARACal</td>
<td>CASA</td>
</tr>

<tr>
<td>
<pre>
flag__calibrators:
  enable: true
  label_in: cal
  field: calibrators
  flag_autocorr:
    enable: true
  flag_shadow:
    enable: true
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
flagdata(vis=cal_msfile, mode='manual', antenna='*&&&', action='apply')
flagdata(vis=cal_msfile, mode='shadow')
</pre>
</tr>

<tr>
<td>Band edge, RFI sections and general flagging for MeerKAT wideband data.</td>
</tr>
<tr>
<td>
<pre>
flag__wb_calibrators:
  enable: true
  label_in: cal
  field: calibrators
  flag_spw:
    enable: true
    # flagging out RFI channels from TM
    chans: '*:856~940MHz, *:1180~1300MHz,*:1658~1800MHz,*:1420.0~1421.3MHz'
    ensure_valid: false
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
flagdata(vis=cal_msfile, mode='manual', spw='*:856~940MHz,*:1180~1300MHz,*:1658~1800MHz,*:1420.0~1421.3MHz', action='apply')
</pre>
</tr>

<tr>
<td>Band edge, RFI sections and general flagging for MeerKAT 54M zoom mode data.</td>
</tr>
<tr>
<td>
<pre>
flag__nb_calibrators:
  enable: true
  label_in: cal
  field: calibrators
  flag_spw:
    enable: true
    chans: '*:1630MHz~1655MHz,*:1675MHz~1700MHz'
    ensure_valid: false
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
flagdata(vis=cal_msfile, mode='manual', spw='*:1630MHz~1655MHz,*:1675MHz~1700MHz', action='apply')
</pre>
</tr>

<tr>
<td>Flag RFI using AOFlagger, Tricolour, or CASA FLAGDATA with tfcrop.</td>
</tr>
<tr>
<td>
<pre>
flag__cal_rfi:
  enable: true
  label_in: cal
  field: calibrators
  flag_mask:
    enable: true
    mask: meerkat.rfimask.npy
    uvrange: '0~500'
  flag_rfi:
    enable: true
    flagger: aoflagger
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
</pre>
</tr>

<tr>
<td>Or achieve standard RFI flagging using tricolour.</td>
</tr>
<tr>
<td>
<pre>
flag__cal_rfi:
  enable: true
  label_in: cal
  field: calibrators
  flag_rfi:
    enable: true
    flagger: tricolour
    tricolour:
      strategy: khruschev.yaml
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
# GPS
flagdata(vis=msfile, mode='manual', spw='*:1565MHZ~1585MHZ;1217MHZ~1237MHZ;1375MHZ~1387MHZ;1166MHZ~1186MHZ', flagbackup=False)
# GLONASS
flagdata(vis=msfile, mode='manual', spw='*:1592MHZ~1610MHZ;1242MHZ~1249MHZ, flagbackup=False)
# Galileo
flagdata(vis=msfile, mode='manual', spw='*:1191MHZ~1217MHZ;1260MHZ~1300MHZ, flagbackup=False)
# Afristar
flagdata(vis=msfile, mode='manual', spw='*:1453MHZ~1490MHZ', flagbackup=False)
# IRIDIUM
flagdata(vis=msfile, mode='manual', spw='*:1616MHZ~1626MHZ', flagbackup=False)
# Inmarsat
flagdata(vis=msfile, mode='manual', spw='*:1526MHZ~1554MHZ', flagbackup=False)
</pre>
</tr>

<tr>
<td>Flag MS specific bad data manually.</td>
</tr>
<tr>
<td>
<pre>
flag__cal_manual:
  enable: true
  label_in: cal
  field: calibrators
  flag_spw:
    enable: true
    chans: '*:1166MHz~1186MHz,*:1217MHz~1237MHz,*:1375MHz~1387MHz,*:1565MHz~1585MHz'
    ensure_valid: false
  flag_time:
    enable: true
    timerange: '2021/07/05/16:17:30~2021/07/05/16:18:51'
    ensure_valid: false
  flag_antennas:
    enable: true
    antennas: 'm054'
    ensure_valid: false
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
flagdata(vis=cal_msfile, mode='manual', spw='*:1166MHz~1186MHz,*:1217MHz~1237MHz,*:1375MHz~1387MHz,*:1565MHz~1585MHz', action='apply')
flagdata(vis=cal_msfile, mode='manual', timerange='16:17:30~16:18:51', action='apply')
flagdata(vis=cal_msfile, mode='manual', antenna='m054', action='apply')
</pre>
</tr>

</table>

To flag the calibrators in the `msfilename-cal.ms` calibrator dataset 
```
caracal -sw flag__calibrators -ew flag__cal_manual -c run-caracal-config.yml
```

While CASA instructions will be executed within the CASA environment
```
run flagging_calibrators.py
```


### Cross calibration
Derive the cross-calibration tables and apply them to the calibrators.
Carry out Cross calibration of the data (delay, bandpass and gain calibration).

<table>
<tr>
<td>CARACal</td>
<td>CASA</td>
</tr>

<tr>
<td>
<pre>
crosscal:
  enable: true
  label_in: cal
  label_cal: 1gc
  uvrange: '>150'
  set_model:
    enable: true
    meerkat_skymodel: false
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
flux_cal='J1939-6342'
setjy(vis=cal_msfile, field=flux_cal, fluxdensity=-1, standard='Perley-Butler 2010',reffreq='1.400000GHz')
</pre>
</tr>

<tr>
<td>
<pre>
  primary:
    reuse_existing_gains: true
    order: KGBAKGB
    combine: ["scan,field", "", "scan,field", null, "", "", ""]
    solint: [inf, inf, inf, null, int, int, inf]
    calmode: [ap, ap, ap, null, ap, ap, ap]
    b_fillgaps: 70
    b_smoothwindow: 32
    plotgains: true
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
gaincal(vis=cal_msfile, caltable=ktable, field=flux_cal, refant='m022,m023,m024', gaintype='K', solint='inf', combine='scan,field', minsnr=3.0)
gaincal(vis=cal_msfile, caltable=gtable0, field=bp_cal, refant='m022,m023,m024', gaintype='G', spw='', calmode='p', solint='inf', minsnr=3.0, solnorm=True, gaintable=[ktable], interp='nearest')
bandpass(vis=cal_msfile, caltable=btable, field=bp_cal, refant='m022,m023,m024', bandtype='B', solint='inf', combine='scan, field', minsnr=3, solnorm=True, gaintable=[gtable0,ktable], interp=['nearest', 'nearest'])
gaincal(vis=cal_msfile, caltable=gtable, field=bp_cal, refant='m022,m023,m024', gaintype='G', calmode='ap', solint='inf', combine='spw', append=False, minsnr=3, solnorm=False, gaintable=[btable,ktable], interp=['nearest', 'nearest'])
</pre>
</tr>

<tr>
<td>
<pre>
  secondary:
    reuse_existing_gains: true
    order: KGAKF
    apply: B
    combine: ["scan,field", "", null, "", ""]
    solint: [inf, inf, null, int, int]
    calmode: [ap, ap, null, ap, ap]
    plotgains: true
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
gaincal(vis=cal_msfile, caltable=gtable, field=gain_cal, refant="m022,m023,m024", gaintype='G', calmode='ap', solint='inf', combine='spw', append=True, minsnr=3, solnorm=False, gaintable=[btable,ktable], interp=['nearest', 'nearest'])
fluxscale(vis=cal_msfile, caltable=gtable, fluxtable=ftable, reference=flux_cal, transfer=gain_cal)
</pre>
</tr>

<tr>
<td>
<pre>
  apply_cal:
    applyto:
      - fcal
      - bpcal
      - gcal
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
applycal(vis=msfile, field=flux_cal, gaintable=[gtable,btable,ktable], gainfield=[flux_cal,flux_cal,flux_cal], interp=['nearest', 'nearest', 'nearest'], calwt=False, applymode='calflag')
applycal(vis=msfile, field=gain_cal, gaintable=[ftable,btable,ktable], gainfield=[gain_cal,flux_cal,flux_cal], interp=['nearest', 'nearest', 'nearest'], calwt=False, applymode='calflag')
</pre>
</tr>

</table>

To calculate the calibration solutions from the `msfilename-cal.ms` calibrator dataset 
```
caracal -sw crosscal -ew crosscal -c run-caracal-config.yml
```

While CASA instructions will be executed within the CASA environment
```
run compute_calibration_solutions.py
```


### Apply calibration to target.
Apply calibration and split off the target data from the dataset.
Use `shadeMS` or `plotms` with baseline averaging to check for any additional flagging that may be needed before imaging.
At this stage you should also see the line in your averaged spectrum.

<table>
<tr>
<td>CARACal</td>
<td>CASA</td>
</tr>

<tr>
<td>Imaging target using target-only .MS file.</td>
</tr>
<tr>
<td>
<pre>
transform__target:
  enable: true
  label_out: corr
  field: target
  split_field:
    enable: true
    # cross-calibration on the fly.
    otfcal:
      enable: true
      label_cal: '1gc1'
      interpolation:
        delay_cal: nearest
        bp_cal: nearest
        gain_cal: nearest
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
ktable='prefix-dataid-1gc_secondary.K1'
gtable='prefix-dataid-1gc_primary_append-0.G1'
btable='prefix-dataid-1gc_primary.B1'
ftable='prefix-dataid-1gc_secondary.F0'
applycal(vis=msfile, field=target, gaintable=[ftable,btable,ktable], gainfield=[fcal,bcal,gcal], interp=['linear', 'nearest', 'nearest'], calwt=False, applymode='calflag')
split(vis=msfile, outputvis=target+'-corr.ms', field=target, datacolumn='corrected')
</pre>
</tr>

<tr>
<td>
<pre>
prep__target:
  enable: true
  label_in: corr
  field: target
  fixuvw:
    enable: true
  clearcal: true
  specweights:
    enable: true
    mode: uniform
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
fixvis(vis=tgt_msfile)
clearcal(tgt_msfile)
</pre>
</tr>

<tr>
<td>
<pre>
flag__target:
  enable: true
  label_in: corr
  field: target
  flag_autocorr:
    enable: true
  flag_shadow:
    enable: true
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
flagdata(vis=tgt_msfile, mode='manual', antenna='*&&&', action='apply')
flagdata(vis=tgt_msfile, mode='shadow')
</pre>
</tr>
<tr>
<td>Band edge, RFI sections and general flagging for MeerKAT wideband data.</td>
</tr>
<tr>
<td>
<pre>
flag__wb_target:
  enable: true
  label_in: corr
  field: target
  flag_spw:
    enable: true
    # flagging out RFI channels from TM memo
    chans: '*:856~940MHz, *:1180~1300MHz,*:1658~1800MHz,*:1420.0~1421.3MHz'
    ensure_valid: false
  flag_mask:
    enable: true
    mask: meerkat.rfimask.npy
    uvrange: '0~500'
  flag_rfi:
    enable: true
    flagger: aoflagger
  inspect:
    enable: false
    field: target
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
flagdata(vis=tgt_msfile, mode='manual', spw='*:856~940MHz,*:1180~1300MHz,*:1658~1800MHz,*:1420.0~1421.3MHz', action='apply')
</pre>
</tr>

<tr>
<td>Band edge, RFI sections and general flagging for MeerKAT 54M zoom mode data.</td>
</tr>
<tr>
<td>
<pre>
flag__nb_target:
  enable: true
  label_in: corr
  field: target
  flag_spw:
    enable: true
    chans: '*:1630MHz~1655MHz,*:1675MHz~1700MHz'
    ensure_valid: false
  inspect:
    enable: false
    field: target
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
flagdata(vis=tgt_msfile, mode='manual', spw='*:1630MHz~1655MHz,*:1675MHz~1700MHz', action='apply')
</pre>
</tr>
</table>

To apply the calibration and extract the calibrated target visibilities to  `msfilename-target-corr.ms`
```
caracal -sw transform__target -ew transform__target -c run-caracal-config.yml
```

While CASA instructions will be executed within the CASA environment
```
run apply_calibration.py
```

Apply calibration and split off the target data from the dataset.
Use `plotms` with baseline averaging to check for any additional flagging that may be needed before imaging.
At this stage you should also see the line in your averaged spectrum.


## Imaging
Inspect and flag target data before analysis.
Run run through different perspectives and make sure there aren't any crazy outliers or low-level RFI now showing up in the data.
You will kick yourself if some RFI messes up your continuum subtraction.

MeerKAT imaging parameters
```
imsize=8192
cellsize='1.5arcsec'
```
The `selfcal` worker performs continuum imaging and standard (i.e., direction-independent) self-calibration.
Make a continuum image of each target, self-calibrate, and transfer both gains
and continuum model to the full-frequency-resolution target-only .MS files.
Iteratively image the radio continuum emission and self-calibrate the visibilities.
The resulting gain tables and continuum model can also be transferred to another .MS file create initial model, create calibration table, inspect solutions, determine best solution interval, applycal, split, next round.
Important parameters to control memory usage of large data sets:
`ncpu, cal_timeslots_chunk, chan_chunk, dist_max_chunks` 

<table>
<tr>
<td>CARACal</td>
<td>CASA</td>
</tr>

<tr>
<td>
This worker creates an a-priori clean mask based on NVSS or SUMSS, to be used during the continuum imaging/self-calibration loop.
</td>
</tr>
<tr>
<td>
<pre>
mask:
  enable: false
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre></pre>
</tr>

<tr>
<td>
Imaging with `wsclean` and applying self-calibration on target
</td>
</tr>
<tr>
<td>
<pre>
selfcal:
  enable: true
  label_in: corr
  img_npix: 10000
  img_cell: 0.8
  img_nchans: 8
  img_multiscale: false
  img_niter: 100000
  img_specfit_nrcoeff: 4
  cal_timeslots_chunk: 12
  image:
    enable: true
  calibrate:
    enable: true
    gsols_timeslots: [4]
    gsols_chan: [256]
    gain_matrix_type: [GainDiagPhase, GainDiagPhase]
  cal_cubical:
    dist_max_chunks: 12
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
clean(vis=target+'-corr.ms',
      imagename=target+'.clean',
      mode='mfs',
      multiscale=mscale,
      negcomponent=1,
      imsize=8192,
      cell='1.5arcsec',
      stokes='I',
      mode='mfs',
      threshold='0.0Jy',
      niter=100000,
      gain=0.8,
      psfmode='hogbom',
      interactive=False,
      weighting='briggs',
      robust=0.)
</pre>
</tr>

<tr>
<td>
To apply self-calibration results to the target .MS
</td>
<tr>
<td>
<pre>
selfcal:
  ...
  transfer_apply_gains:
    enable: true
    transfer_to_label: corr
  transfer_model:
    enable: true
    transfer_to_label: corr
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
</pre>
</tr>

<tr>
<td>
To include direction-dependent calibration, do not transfer the calibration results to the target .MS
</td>
<tr>
<td>
<pre>
selfcal:
  ...
  transfer_model:
    enable: false
ddcal:
  enable: false
  label_in: corr
  use_pb: true
  calibrate_dd:
    enable: True
    de_sources_mode: manual
  copy_data:
    enable: true
  image_wsclean:
    enable: true
  transfer_model_dd:
    enable: true
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
</pre>
</tr>
</table>


## Spectral line analysis
[Optional] If you asked for cont as well as contsub output, you can image the continuum emission and compare it to the clean image (or as a replacement for the clean image)
You can use this image to inspect the line regions (overlay region file to see where line sources are expected)

Prior to imaging, calibrated visibilities are averaged in frequency and to 8 second integration time.
For continuum imaging, flag out the line frequencies, only retain diffuse emission

<table>
<tr>
<td>CARACal</td>
<td>CASA</td>
</tr>

<tr>
<td>
<pre>
transform__conttarget:
  enable: true
  label_in: corr
  label_out: cont
  field: target
  # average down channels for cont imaging
  split_field:
    enable: true
    # corr spectral line output has 32768 channels
    # avg = 8: 4096 channels
    # avg = 32: 1024 channels
    chan_avg: 8
    otfcal:
      enable: false
mask:
  enable: false
flag__conttarget:
  enable: true
  label_in: cont
  field: target
  flag_rfi:
    enable: true
    flagger: aoflagger
  # for continuum imaging
  # flag out the line frequencies, only retain diffuse emission
  flag_spw:
    enable: true
    chans: '*:1417.2~1421.0MHz'
    ensure_valid: false
selfcal:
  enable: true
  label_in: cont
  img_npix: 10000
  img_cell: 0.8
  img_nchans: 8
  img_multiscale: false
  img_niter: 100000
  img_specfit_nrcoeff: 4
  cal_timeslots_chunk: 12
  image:
    enable: true
  calibrate:
    enable: true
    gsols_timeslots: [4]
    gsols_chan: [256]
    gain_matrix_type: [GainDiagPhase, GainDiagPhase]
  cal_cubical:
    dist_max_chunks: 12
  transfer_apply_gains:
    enable: true
    transfer_to_label: corr
  transfer_model:
    enable: true
    transfer_to_label: corr
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
split(vis=target+'-corr.ms',
      outputvis=target+'-cont.ms',
      field=target,
      spw='*:1417.2~1421.0MHz',
      width=8,
      datacolumn='data')
clean(vis=target+'-cont.ms',
      imagename=target+'.clean',
      mode='mfs',
      multiscale=mscale,
      negcomponent=1,
      imsize=8192,
      cell='1.5arcsec',
      stokes='I',
      mode='mfs',
      threshold='0.0Jy',
      niter=10000,
      gain=0.85,
      psfmode='hogbom',
      interactive=False,
      weighting='briggs',
      robust=0.)
</pre>
</tr>
</table>

Determine the  noise in an emission-free channel for each source.
Make a dirty cube of the selected line free channels and measure the RMS noise threshold for clean.
Note the theoretical RMS noise of this observation for the continuum assuming Tsys/Eta=20K, total integration time and bandwidth.The threshold is set to three times the RMS noise in an emission free channel.
You can also use the MeerKAT calculators to get a theoretical value

The transition lines are split into a separate MS for processing.
Leave enough passband around each line to allow for good continuum subtraction.

<table>
<tr>
<td>CARACal</td>
<td>CASA</td>
</tr>

<tr>
<td>
<pre>
transform__linetarget:
  enable: true
  label_in: corr
  label_out: 'l'
  field: target
  split_field:
    enable: true
    otfcal:
      enable: false

</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
split(vis=target'-corr.ms',
      outputvis=target+'-'+label+'-corr.ms',
      field=target',
      datacolumn='corrected')

</pre>
</tr>
</table>

Note: For CASA, if Doppler correction is done, the appropriate rest frequency for each transition needs to be applied.
```
tb.open(target+'-'+label+'-corr.ms/SPECTRAL_WINDOW')
print(tb.getcol('REF_FREQUENCY'))
tb.close()

tb.open(target+'-'+label+'-corr.ms/SPECTRAL_WINDOW', nomodify=False)
tb.putcell('REF_FREQUENCY', 0, '1.420405752GHz')
tb.close()

tb.open(target+'-'+label+'-corr.ms/SPECTRAL_WINDOW')
print(tb.getcol('REF_FREQUENCY'))
tb.close()

```

Spectral analysis recipe
This script does the following:
* Do doppler-tracking correction and [optional] split out a specified velocity range for each source
* Do continuum subtraction
* Determine the rms noise in an emission-free channel for each source.
* Make a clean data cube for each source using non-interactive clean down to 3 times the measured rms noise

`cvel` is to shift a single spectral window into an output frame. This is done with `mode=’channel’` or `mode='velocity'`.
```
cvel(vis='test_w3oh_nohann.ms',
     outputvis ='test_w3oh_nohann_chanbary.ms',
     mode='channel',nchan=-1,start=0,width=1,
     interpolation='linear',
     phasecenter='',
     spw='',
     outframe='BARY')
```

Subtraction in the uv-plane is desirable if continuum emission dominates the source, since deconvolution of the line emission will be more robust if it is not subject to the deconvolution errors of the brighter continuum. There is also a performance benefit since the continuum is nearly the same in each channel of the observation, and it is desirable to avoid repeating its deconvolution in each channel.

<table>
<tr>
<td>CARACal</td>
<td>CASA</td>
</tr>

<tr>
<td>
<pre>
line:
  enable: true
  label_in: 'l'
  restfreq: '1.420405752GHz'
  subtractmodelcol:
    enable: true
  make_cube:
    enable: true
    npix: [1800]
    cell: 3
    taper: 10
    robust: 0
  mstransform: 
    enable: true
    doppler:
      enable: true
      telescope: meerkat
      mode: frequency
      frame: lsrk
    uvlin:
      enable: true
      fitorder: 1
      fitspw: '*:1300~1417.2MHz,*:1421.0~1600MHz'
  pb_cube:
    enable: true
  freq_to_vel:
    enable: true
  remove_stokes_axis:
    enable: true
  sofia:
    enable: true
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
cvel(vis=split_outputvis,
     outputvis=cvel_outputvis,
     mode='velocity',
     interpolation='linear',
     outframe='LSRK',
     restfreq= ‘1.420405752GHz’)
uvcontsub(vis=cvel_outputvis,
          fitspw='*:1300~1417.2MHz,*:1421.0~1600MHz',
          fitorder=1,
          want_cont=False)
clean(vis=contsub_vis,
      imagename=target+'-'+label+'.cube',
      mode='channel',
      start=1,
      outframe='LSRK',
      restfreq= ‘1.420405752GHz’,
      imsize=imsize,
      cell=cellsize,
      stokes='I',
      threshold=threshold,
      mask = cube_mask,
      niter=20000,
      psfmode='clark',
      interactive=False,
      usescratch=True,
      weighting='briggs')
</pre>
</tr>
</table>

Extract moments using CASA
```
immoments(imagename=cube_image,
          outfile=cube_image+'.mom0',
          excludepix=[-100, -rms],
          moments=[0])
```
